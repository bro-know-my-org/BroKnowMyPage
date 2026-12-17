---
author: 假发
title: 在 T3 Code 里让 Codex 叫 DeepSeek Flash 跑腿
description: 手动跑一次跨 provider 委派，让 Codex 叫 ACP DSH 的 DeepSeek Flash 查博客侧边栏，看看模型怎么选、参数怎么填、结果怎么验收。
date: 2026-12-17
updated: 2026-12-17
tags:
  - T3 Code
  - Codex
  - AI
---

# 在 T3 Code 里让 Codex 叫 DeepSeek Flash 跑腿

接着[上一篇的配置](/blog/tools/t3-code-setup)，这次先不写自动委派规则，手动叫一次试试。想看整套玩法可以回[系列总览](/blog/tools/t3-code)。

以前我给 Codex 配了个 [quick_explorer](/blog/tools/codex-quick-explorer)，专门查文件。正好拿这篇文章出道题：它在这个博客的侧边栏里叫什么，在哪儿注册的？

我在 T3 Code 里用 Codex 打开博客仓库，让它把这道题交给 ACP DSH 的 DeepSeek V4.1 Flash 1214。答案在仓库里，搜一下就能核对。

## 先看 Codex 能叫到谁

如果你沿用上一篇的 DeepSeek 官方 API，直接让 Codex 列出你的 DSH 实例可用的模型。下面的 `hello-happy` 是我这边的服务名，无需另外安装。模型名、推理强度按你那边的结果填，不支持的选项就删掉。

在 Codex 对话框里发这段话：

> 调用 orchestrator_capabilities，搜索 deepseek-v4.1-flash-1214。列出 ACP DSH 的 providerInstanceId、能否跨 provider 启动子任务、模型 id 和支持的推理强度。先别委派。

`orchestrator_capabilities` 默认只列一部分模型。用上面的关键词查，工具参数就是：

```json
{
  "search": "deepseek-v4.1-flash-1214"
}
```

在返回的 `providers` 里找到 ACP DSH，核对三处：

- 看 `canRunChildTask` 和 `canRunCrossProviderChildTask` 是否都为 `true`。如果不可用，先看 `constraints` 里写了什么。
- 抄下 `providerInstanceId`，再从 `models` 里抄目标模型的 `id`。界面上好认的名字是 `label`。
- 看模型的 `options`，确认 `reasoning_effort` 的 `values` 里有 `max`。

同一个线程首次调用 `delegate_task` 前查一次就行。换了 provider 或调用报错，再重新查。

## 让 Codex 发出委派

接着在同一个对话框里发：

> 请用 T3 的 delegate_task 按下面的参数委派一次。目标不可用就告诉我，别自行换模型。等子任务完成后，把实际执行的模型和调查结论一起告诉我。

把这段 JSON 贴在后面。这里用的是我本机的 ID，你那边如果不同，按上一步查到的填。

```json
{
  "role": "research",
  "isolation": "shared",
  "target": {
    "providerInstanceId": "acpRegistry_dsh",
    "model": "[\"hello-happy\",\"deepseek/deepseek-v4.1-flash-1214\"]",
    "options": {
      "reasoning_effort": "max"
    }
  },
  "task": "只读调查当前博客仓库，禁止修改文件，禁止继续委派。查找 codex-quick-explorer 这篇文章在 VitePress 侧边栏的注册位置。返回所在分组、显示文字、链接、配置文件路径和行号，附命中的配置行。遇到歧义交回主线程。"
}
```

最容易填错的是 `model`。我这边的 ID 看起来像个数组，实际是**一个字符串**。写进 JSON 时，里面的双引号要转义。推理强度填在 `target.options` 里。

`shared` 让子任务直接查当前工作区。`research` 表示这次做调查，这两个参数都不会把文件系统锁成只读。所以我在 `task` 里明确写了禁止改文件。

子任务只收到你交给它的任务说明，没有前面的聊天记录。光写一句“查一下刚才那篇文章”，它就得猜是哪篇。把文件名、要查的位置和交回来的内容写全，省得来回问。

## 怎么知道真是 Flash 查的

上面没填 `mode`，默认异步执行。Codex 拿到 `taskId`，说明任务已经提交。接下来按工具返回的 `next` 走，等完成通知，运行中不用反复调 `task_status`。

完成通知到了，如果还需要看详情，让 Codex 用刚才的 `taskId` 调 `task_status`。我会看这几项：

- `providerInstanceId` 对不对，`executedModel` 是不是选中的 Flash。只看到请求里的 `model`，还不能确认实际执行模型。
- `status` 是否为 `completed`，`workState` 是否为 `result_available`。
- `summary` 里有没有能打开核对的文件位置和配置原文。

## 对一下答案

下面是这个博客仓库里的配置，供你验收时对照。你也可以在仓库根目录自己搜：

```bash
rg -n -F '/blog/tools/codex-quick-explorer' docs/.vitepress/config.mts
```

写这篇时，注册位置在 `docs/.vitepress/config.mts` 第 73 行，往上看属于「AI 工具实践」分组：

```ts
{ text: 'Codex 小模型子代理', link: '/blog/tools/codex-quick-explorer' },
```

如果它只找到了 `docs/blog/tools/codex-quick-explorer.md`，那是文章正文。侧边栏显示的「Codex 小模型子代理」跟文章标题还真不一样，这就是我让它带上配置原文的原因。

每次查个文件都贴这么长一段 JSON，肯定麻烦。[下一篇把这套分工写进 AGENTS.md](/blog/tools/t3-code-rules)，以后直接问 Codex 就行。
