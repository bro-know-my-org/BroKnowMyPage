---
author: 假发
title: 在 T3 Code 里用 DeepSeek Flash 复刻 quick_explorer
description: 把委派规则写进 AGENTS.md，让 Codex 通过 T3 的 delegate_task 找 ACP DSH 跑只读调查，再用一个例子检查分工有没有生效。
date: 2026-12-17
updated: 2026-12-17
tags:
  - T3 Code
  - Codex
  - AI
  - 配置
---

# 在 T3 Code 里用 DeepSeek Flash 复刻 quick_explorer

之前[给 Codex 配了个小模型跑腿](/blog/tools/codex-quick-explorer)，查文件、数数量这些活都交给 Luna。换到 T3 Code 里，我想让接在 ACP DSH 上的 DeepSeek Flash 干同样的活。

[上一篇](/blog/tools/t3-code-delegate)讲了怎么用 `delegate_task` 叫子任务。能叫来之后，我又偷了个懒，把什么时候叫、叫谁、查完回什么都写进了 `AGENTS.md`。平时直接问问题就行。

刚接触 T3 Code 的可以先看[系列总览](/blog/tools/t3-code)。

## 先确认模型能用

我这里用 Codex 当主线程，跑腿的是 ACP DSH 里的 DeepSeek V4.1 Flash 1214，推理强度开到 `max`。

先在 T3 Code 里让 Codex 查一下自己的配置。

> 用 orchestrator_capabilities 列出能接收跨 Provider 子任务的模型。等我选好后，给我 delegate_task 要填的 target，包含 providerInstanceId、model 和该模型支持的推理选项。

下面这份是我机器上的值。尤其注意 `model`，我这里拿到的是一个字符串，里面还有一层带引号的数组。复制时保留反斜杠。你那边返回的值要是不同，就用你自己的。

自定义 Provider 或自己加的模型，有时会缺少模型元数据（model meta）。要是模型能用，但上下文长度、支持的推理选项之类的信息没显示全，直接让 AI 自己上网查模型和服务商的官方文档，对照当前配置把缺的部分补上。查不到的别让它猜。

## 把分工写进 AGENTS.md

在已有的 `~/.codex/AGENTS.md` 后面追加这段。

```markdown
## 子任务委派

- 主线程默认用 T3 的 delegate_task 委派，不用原生 spawn_agent。
- 子任务自行完成工作，未经主线程明确授权不得递归委派。

### 轻量只读调查（Quick Explorer）

- 搜索文件、盘点、计数、核对配置、机械比较和事实核验，即使只有一项也默认委派。
- 同一目标下的简单检查合成一个任务。无需调查或明显自己做更快的小事由主线程处理。
- 固定使用以下参数，每次调用另填 task。

<!-- 下方 target 只是我的示例。使用前请换成你选的 Provider 和模型对应的 target。如果模型不支持推理强度，就删掉示例里的 options，并去掉 model 行末的逗号。 -->
~~~json
{
  "role": "research",
  "isolation": "shared",
  "target": {
    "providerInstanceId": "acpRegistry_dsh",
    "model": "[\"hello-happy\",\"deepseek/deepseek-v4.1-flash-1214\"]",
    "options": { "reasoning_effort": "max" }
  }
}
~~~

- task 写清目标和范围，要求只读、禁止改文件。遇到歧义或设计判断交回主线程。
- 只回传结论、关键证据、文件路径和行号，注明没查清的地方。省略命令记录和完整清单。
- 指定提供方或模型不可用时告知用户，未经同意不得换模型或改用原生 quick_explorer。
- 独立实现、复杂研究、审查和测试另开 T3 子任务，默认继承主线程模型和推理设置。
```

这里的 `Quick Explorer` 只是个小标题。T3 实际收到的是一个 `research` 子任务，模型由 `target` 指定。照这套配，不用再建 `quick_explorer.toml`。

还有个区别要留意。以前那份 TOML 里有 `sandbox_mode = "read-only"`。这里的 `shared` 表示和主线程共用工作区，**只读靠任务里的指令约束**，没有那层沙箱保证。

## 试试它会不会自己叫人

保存后在 T3 Code 里新开一个 Codex 会话。拿本站仓库举例，我会直接问这么一句。

> 查一下根目录 package.json 里指定的 pnpm 版本，再看看 engines 对 pnpm 的要求。两处都给我行号。

特意没提委派，也没点名 DeepSeek。看主线程的工具调用就能验收。

1. 有没有调用 `delegate_task`，把两处配置合在一次调查里查。
2. `target` 里选的是不是你指定的 Provider、模型和推理选项。
3. `task` 里有没有说清查哪个文件、查哪两个字段、禁止改文件。

按我写这篇时的仓库内容，子任务回这么多就够了。

> `package.json:6` 的 `packageManager` 指定了 `pnpm@11.13.1`，第 9 行的 `engines.pnpm` 要求 `>=10`。指定版本满足要求。

只看最后答对了没有，分不出是主模型自己查的，还是 Flash 查的。所以第一次配完，我会点开工具调用看一眼。

## 哪些活留给主线程

上面这个例子再多问一句「那要不要把最低版本也提到 11」，事情就不一样了。

Flash 可以接着查 CI 装的哪个版本、贡献指南里写的哪个版本。至于要不要让还在用 pnpm 10 的人跟着升级，就交回主线程判断。

T3 子任务看不到主线程前面的对话。真要接着查，主线程得把已知结果和新问题一起写进 `task`。比如这样。

> 根目录 package.json 指定 pnpm 11.13.1，最低要求是 10。只读检查 .github/workflows 和贡献指南，找出显式指定 pnpm 版本的位置。禁止改文件。只回版本、路径和行号，找不到就说明查过哪些地方。

这样主线程拿到手的是几处能回去核对的证据。真有疑问，顺着路径和行号再看就行，没必要把整份 CI 日志和搜索结果都搬回来。

查文件交给谁定好了，碰到一个需求里有好几件事能同时做，怎么让主线程自己看着拆？[下一篇再加几行自动并行的提示词](/blog/tools/t3-code-parallel)。
