---
author: 假发
title: 我是怎么用 T3 Code 让 Codex 和 DeepSeek 一起干活的
description: 从给 Codex 配个跑腿的小模型说起，聊聊 T3 Code 怎么把活交给另一个 Agent，以及从哪一步开始折腾。
date: 2026-12-17
updated: 2026-12-17
tags:
  - T3 Code
  - AI
  - Codex
  - DeepSeek
---

# 我是怎么用 T3 Code 让 Codex 和 DeepSeek 一起干活的

前段时间[给 Codex 配了个跑腿的小模型](/blog/tools/codex-quick-explorer)。Astra 负责写代码，Luna 查文件、数调用点。我这里高级模型调用量大约少了一半。

用着用着又惦记上了其他家的额度。手头明明还有个 DeepSeek，能不能让 Codex 有事也叫上它？

为这事我还写了两个 Rust 小工具，[通过 MCP 把只读调查交给 agy 和 dsh](/blog/tools/codex-readonly-delegation)。后来发现，在 T3 Code 里，把 Codex 和 DSH 都接进来，Codex 就能用 T3 提供的工具给 DSH 派活。

那我之前那两个工具白写了？

倒也没有。平时在终端里开 Codex，只想让它偶尔叫 DSH 查点东西，原来那套照样能用。换到 T3 Code 之后，我还能点进子任务看它查了什么，顺便让几个子任务同时写不同的文件。比如你现在看的这组文章。

## 挑一篇看

| 你现在想干什么 | 从这里开始 |
| --- | --- |
| 第一次听说 T3 Code | 接着往下看，先认一下谁在调用谁 |
| 从空白环境开始装 | [装好 T3 Code，分别跑通 Codex 和 DSH](/blog/tools/t3-code-setup) |
| 两边都能聊天了，想让它们一起干活 | [手动发出第一条跨 Provider 委派](/blog/tools/t3-code-delegate) |
| 想直接抄一份分工规则 | [用 DeepSeek Flash 复刻 quick_explorer](/blog/tools/t3-code-rules) |
| 想让主线程自己判断哪些活能同时做 | [把自动并行规则写进 AGENTS.md](/blog/tools/t3-code-parallel) |

## 一句「帮我查一下」经过了谁

拿这个博客举个例子。我想再加几篇文章，得先搞清楚一件事。

> 之前那篇给 Codex 配小模型的文章，在哪儿加的侧栏？文章列表也得手动加一遍吗？

要是我自己干，打开项目搜文章名，再顺着配置找文章列表的代码。换成 AI 来干，得有个程序能把搜索工具交给模型，执行搜索，再把搜出来的东西送回去，让模型决定下一步读哪个文件。

这里的 Astra、DeepSeek Flash 是**模型**。负责把模型、工具、权限和上下文组织起来的那套运行环境，常叫 **Harness**。平时说「开个 Agent 帮我查」，指的就是让模型在这样的环境里接下任务，一步步干到交回结果。Codex 和 DeepSeek Harness（DSH）都能干这个活。

我在 **T3 Code** 里打开这个博客的项目，选 Codex 开一个对话线程。配好分工之后，事情大致这么走。

1. Codex 收到我的问题，调用 T3 的 `delegate_task`，把文章文件名和两个问题一起递过去。
2. T3 按指定的 Provider 和模型开子任务，通过 **ACP** 跟 DSH 通信。DSH 用 DeepSeek Flash 在同一份项目里查文件。
3. 子任务交回文件路径、行号和结论。Codex 拿到结果，接着改侧栏。

这次查到的答案刚好是一半一半。侧栏在 `docs/.vitepress/config.mts` 里手写，文章列表在 `docs/.vitepress/data/articles.data.mts` 里用 `createContentLoader` 扫 Markdown。加文章只要登记一次侧栏。

## 怎么有两处都叫 Provider

看安装教程时你会在 T3 的 Providers 里添加 DSH。看 DSH 的配置时，可能又要选一次服务商。拿我这套配置来说，分两步看就清楚了。

- **T3 把任务交给谁？** 选我接入的 DSH 实例。换成 Codex，接活的程序也跟着换了。
- **DSH 去哪儿调用哪个模型？** 我这里走 `hello-happy` 下的 DeepSeek Flash。直接用 DeepSeek 官方 API 的话，这一步就跟我不同。

所以哪怕你也在用 Flash，照搬我的实例 ID 和模型 ID 也可能叫不到人。后面会让 Codex 先查自己能选什么。

## 上一篇还在讲 MCP，怎么又冒出来个 ACP

看两头各连着谁就好理解了。

之前我写的工具通过 **MCP** 给 Codex 提供一个能调用的调查工具。工具收到任务，再去启动对应的 CLI。现在通过 **ACP**（Agent Client Protocol）接入 DSH，T3 作为客户端，能直接跟这个 Agent 建立会话、发任务、接收执行过程和结果。

至于「让 Codex 决定什么时候叫 DSH」，还得靠 T3 提供委派工具，再给 Codex 写清楚分工。光把两个 Agent 装好，它俩各聊各的也挺自在。

## 先挑个能公开的项目试

子任务得把读到的内容交给它使用的模型处理。公司项目能发给哪家服务商，开干前先确认一下。写上「只读」也管不住代码往哪儿发。

另外，开头那个「少了一半」是以前 Astra 搭 Luna 的使用记录。这套组合要算账，得把两边的消耗、传话和返工一起算。先拿一件自己知道答案的小事试试，看它叫对了人没有，查出来的东西靠不靠谱。

[从安装开始 →](/blog/tools/t3-code-setup) · [已经装好了，直接派活 →](/blog/tools/t3-code-delegate)
