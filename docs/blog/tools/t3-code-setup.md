---
author: 假发
title: 从零装好 T3 Code，接入 Codex 和 DeepSeek Harness
description: 任选桌面版、命令行或源码构建启动 T3 Code，登录 Codex，用 ACP 接入 DSH，再开两个线程验证它们能不能读到同一个项目。
date: 2026-12-17
updated: 2026-12-17
tags:
  - T3 Code
  - Codex
  - DeepSeek
  - 配置
---

# 从零装好 T3 Code，接入 Codex 和 DeepSeek Harness

我用 Codex 写代码，查文件、数调用点这些活经常交给 DeepSeek。要让 Codex 叫得动它，先把两边单独跑通。这样后面委派出错，也知道从哪儿查起。

想先看看这套分工怎么用，可以回到 [T3 Code 总览](/blog/tools/t3-code)。

## 装 T3 Code

三种方式挑一种就行。想省事就装桌面版，已经有 Node.js 的话，也可以直接用一条命令在浏览器里试。

### 桌面版

到 [T3 Code 官网](https://t3.codes/download)下载对应系统的桌面版。用 Debian 或 Ubuntu 的话，也可以去 [Releases](https://github.com/pingdotgg/t3code/releases) 下载对应架构的 `.deb`，双击安装。

装完打开，直接跳到[切换中文](#切换中文)。

### 可选：用命令行启动网页版

桌面版用的是 Electron，得再带一套 Chromium，个头有点大，我不太喜欢。T3 Code 本来就有 Web UI，手头又有现成的浏览器，直接拿来用就行。

装过 Node.js 和 npm 的话，打开终端跑一行就能试。

```bash
npx t3@latest
```

它会在本机启动服务，打开浏览器。用的时候留着这个终端，用完按 `Ctrl+C` 停掉。想长期用，也可以按[官方命令行安装说明](https://github.com/pingdotgg/t3code#command-line)装好 `t3`，以后运行 `t3` 启动，运行 `t3 update` 更新。

### 可选：浅克隆源码，自己构建 Web 应用

想跟着上游主分支走，新功能合进来就试，不想等发版，可以把[仓库](https://github.com/pingdotgg/t3code)浅克隆一份。`--depth 1` 只拉最近一次提交，省的是第一次下载 Git 历史的流量。源码和构建依赖也要占地方，单纯嫌桌面版大，用上面的命令行版更省事。

先准备好 Git 和 [Vite+](https://viteplus.dev/guide/) 的命令行工具 `vp`。先拉源码，看看当前版本要求的 Node.js 和 pnpm 版本。

```bash
git clone --depth 1 https://github.com/pingdotgg/t3code.git
cd t3code
git grep -A 3 '"engines"' -- package.json
git grep '"packageManager"' -- package.json
```

按 `engines.node` 和 `packageManager` 里的版本准备好环境，再在仓库根目录运行下面的命令。

```bash
vp i
vp run --filter t3 build
vp run --filter t3 start
```

这里选的是 `t3` 服务端包。构建时会先编译 Web UI，再把页面打进服务端的 `dist/client`，不用另外打包 Electron。启动后用浏览器打开就行，喜欢单独开个窗口的，还可以用浏览器自带的「安装为应用」。

浏览器只管显示界面。读项目、开终端、调用 Codex 和 DSH 都得靠本机的 T3 服务，关掉服务后，单独打开网页也干不了活。

以后想追更新，先停掉服务，在刚才的 `t3code` 目录里跑：

```bash
git pull --ff-only
vp i
vp run --filter t3 build
vp run --filter t3 start
```

主分支偶尔也会有刚合进去的问题。更新前用 `git rev-parse HEAD` 记一下当前能用的提交，回头排查方便些。

## 切换中文

T3 Code 现在可以切换中文了。默认跟随浏览器或系统语言。如果还是英文，打开 **Settings → General → Display → Language**，选 **中文（简体）** 就行。下面的菜单名还是按英文写，方便对照官方文档。

## 准备账号

下面按 T3 服务和项目都在本机来写。Codex 和 DeepSeek 各走各的账号和额度。

两边都可以用支持相应模型和工具的第三方 Provider。下面拿官方服务举例。

- 一个能用 Codex 的 ChatGPT 账号，或者 OpenAI API Key。
- 一个 [DeepSeek API Key](https://platform.deepseek.com/api_keys)。

要是已经有第三方 Provider 的额度，就不用特意再去开官方账号了。把服务商的接入文档、模型名和你用的工具（Codex 或 DSH）发给 AI，问它具体怎么配就行。记得别把自己的 Key 也贴进去。

## 接入 Codex

第一次打开 T3 Code，在欢迎页找到 **Codex**，点 **Set up**。已经进了主界面，就走 **Settings → Providers → Add provider → Codex → Sign in to Codex**。

没装过 Codex CLI 也没关系，T3 Code 会帮你装。选 ChatGPT 登录，在浏览器里完成授权，再切回 T3 Code。用 API 的话，登录方式选 **API key**。

之前已经在终端里用过 Codex，可以先看 **Settings → Providers** 里的登录状态。已经登录就直接往下走。自定义了 `CODEX_HOME` 的，参考 [T3 Code 的 Codex 配置说明](https://github.com/pingdotgg/t3code/blob/main/docs/user/providers-codex.md)。

### 验证 Codex

找个有 `README.md` 的练手项目，在 T3 Code 左侧栏添加项目，选中这个项目的本地目录。在这个项目下新开一个线程，在模型选择器里选 Codex 下你能用的模型，发一句：

> 只读项目根目录的 README.md，原样返回第一个非空行和它的行号。不要改文件。

打开文件对一下。内容和行号都对，这个线程就能正常干活了。先留着它，等会儿拿来对照。

## 通过 ACP 接入 DSH

用 DeepSeek 跑腿，Harness 可以自己挑。我目前用下来，表现比较好的有两个，DSH 和 Claude Code（CC）。我个人不太喜欢用 CC，所以这篇只写 DSH。想用 CC 的话，直接把你用的模型服务商和系统告诉 AI，问它怎么把 DeepSeek 接到 Claude Code 里，再接入 T3 Code 就行。

[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 简称 DSH。ACP 是 T3 Code 和 DSH 通信的协议。DSH 自带了 `acp` 这个启动配置，直接用就行。

打开 **Settings → Providers → Add provider → Show more**，先搜 `DSH`。如果能搜到对应的 DeepSeek Harness，核对来源后点 **Add**，由 T3 Code 安装，接着跳到下面的「配置账号」。

[官方文档](https://github.com/pingdotgg/t3code/blob/main/docs/user/providers-acp.md)给了注册表和本地命令两种接法。注册表里有哪些代理会变，搜不到 DSH，或者想用自己装的版本，就走下面这条路。两种选一种就够了。

### 用本地命令接入

先装 [Node.js](https://nodejs.org/)，带上 npm。DSH 对 Node.js 的小版本也有要求，先在终端对一下：

```bash
node -v
npm view @deepseek-ai/dsh engines
```

确认版本满足输出里的 `node` 要求，再装 [DSH 命令行工具](https://www.npmjs.com/package/@deepseek-ai/dsh)：

```bash
npm install -g @deepseek-ai/dsh
dsh --version
dsh --profile acp --help
```

最后一条能看到 `Agent Client Protocol` 和 `stdio`，说明这个版本带了 ACP 入口。后面由 T3 Code 启动它，不用自己开个终端挂着。

回到刚才的 **Show more**，选 **Local ACP command**，按下面填：

| 配置项 | 填什么 |
| --- | --- |
| 显示名称 | `ACP DSH`，方便自己认 |
| 可执行文件 | `dsh` |
| 参数第一行 | `--profile` |
| 参数第二行 | `acp` |

参数一行一个。要是终端能跑，T3 Code 却提示找不到 `dsh`，在 Linux 或 macOS 上用 `command -v dsh` 查路径，Windows 上用 `where.exe dsh`，把可执行文件换成对应的完整路径。

### 配置账号

用 DeepSeek 官方 API 的话，到 **Settings → Providers** 展开刚加的 DSH，在这个实例的 **Environment** 里添加环境变量，名字填 `DEEPSEEK_API_KEY`，值填自己的 DeepSeek API Key。别把 Key 发到聊天框里。

用第三方 Provider 的话，认证方式和模型列表以对应的接入文档为准。

### 验证 DSH

回到刚才的项目，**另开一个线程**。在模型选择器里找到刚加的 DSH，选它列出的 DeepSeek 模型。把刚才那句读 README 的话再发一遍，不要把 Codex 的答案贴过去。

两边都能读出正确内容，再看一眼两个线程各自选的提供方。一个是 Codex，一个是 DSH，就可以接着往下玩了。

如果 DSH 能列出模型，发消息却报 `401`，先检查 Key 有没有填到这个 DSH 实例里。要是两边都说找不到文件，先看看添加的项目目录是不是多套了一层。

到这里，两个代理还是各干各的。下一篇讲[怎么让 Codex 把活委派给 DSH](/blog/tools/t3-code-delegate)。
