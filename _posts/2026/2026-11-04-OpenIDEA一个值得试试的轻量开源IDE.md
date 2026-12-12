---
layout: post
lang: zh-CN
translation_key: openidea-lightweight-open-source-ide
title: "OpenIDEA：一个值得试试的轻量开源 IDE"
category: 学习笔记
keywords: "OpenIDEA,IntelliJ IDEA,Rust,Tauri,开源IDE,开发工具"
description: "分享 OpenIDEA 的代码导航、Java 开发、Git、数据库、HTTP 和 Agent 工作流，结合 Windows 使用与个人定制，聊聊这个快速迭代的开源 IDE，以及仓库中 AI 参与维护的线索。"
tags: [开发工具,开源,Rust,工程实践]
---

最近在用一个开源 IDE：[OpenIDEA](https://github.com/l0ng-ai/openidea)。它沿用了不少 IntelliJ IDEA 的操作习惯，比如快捷键、文件搜索和工具窗口，用起来比较容易上手。

我在 Windows 上运行的版本，主程序加上 WebView2 子进程，合计占用约 600 多 MB 内存。这段时间已经暂时从 Zed 切了过来，也做了一些适合自己的定制。这里记录下使用感受和我比较关注的几个地方。
<!--break-->

{% include JB/setup %}

<img src="/assets/images/2026/openidea-lightweight-workspace.png" alt="代码编辑器、项目树与终端组成的轻量开发工作台主题插画" style="display:block;max-width:100%;height:auto;" />

*AI 生成的主题插画，非 OpenIDEA 真实界面截图。*

## 为什么暂时从 Zed 切换过来

之前我用的是 Zed，也为它做过一些定制。这次换工具，主要还是使用习惯和 Java 代码导航的问题。

IDEA 的文件搜索和 Git 管理，我一直用得很顺手。OpenIDEA 的搜索入口、快捷键和 diff 查看方式都比较熟悉，找文件、看改动，不需要重新适应一套操作。

另外，在我之前的 Zed 环境里，代码跟进和跳转还不够满足需求。补上 Java 语言服务（LSP）等工具后，编辑器连同相关进程，内存占用到了约 2 GB。原来比较看重的低内存优势，就没有那么明显了。

这些占用是我当时的项目和配置下看到的，换个项目不一定一样。目前我先用 OpenIDEA 做日常代码阅读和修改，看看 Java 项目用下来怎么样。

## 看着像 IDEA，底下用的是 Rust 和 Tauri

OpenIDEA 用 Rust 构建核心，桌面端采用 Tauri，界面和操作习惯则参考了 IntelliJ IDEA。比如 Search Everywhere、快捷键和工具窗口的位置，IDEA 用户应该都比较熟悉。

按[官方项目说明](https://github.com/l0ng-ai/openidea)，它支持 60 多种语言，提供 Windows、macOS 和 Linux 构建，采用 Apache 2.0 协议，与 JetBrains 没有隶属关系。

我觉得用“轻量版 IDEA”来介绍它的方向，比较容易理解。但是具体够不够用，还得看自己的项目。日常找文件、跟代码、看 diff，和复杂框架分析、重构，对工具的要求还是有差别的，不能因为操作像 IDEA，就认为功能也完全一样。

除了编辑和导航，常用的开发工具也放进来了：

- **Java 开发**：Maven/Gradle 依赖同步、运行配置和断点调试，还在补充 [Tomcat 运行](https://github.com/l0ng-ai/openidea/pull/392)、[类文件反编译](https://github.com/l0ng-ai/openidea/pull/657)等功能。
- **Git**：差异、提交历史、当前行 blame，以及 [GitHub PR 工具窗口](https://github.com/l0ng-ai/openidea/pull/477)，可以直接查看改动和评审反馈。
- **其他工具**：数据库、HTTP 客户端和终端，查询数据、调接口、执行命令都能在项目里操作。

## Agent 也能放在编辑器旁边

OpenIDEA 还有一个 Agents 工作区。源码里有 Claude Code、Codex 的原生协议适配，也提供 ACP 接入路径，具体可以看[这部分实现](https://github.com/l0ng-ai/openidea/tree/main/crates/ide-agent/src)。会话还能[停靠到 Agents 工具窗口](https://github.com/l0ng-ai/openidea/pull/588)，按需要调整和编辑器的摆放方式。

这样的布局比较方便：让 Agent 修改代码，旁边就能打开相关文件和 diff。如果发现理解有偏差，可以对着具体代码补充说明，不用来回切窗口找上下文。

不过，Agent 的安装、登录和模型费用，还是按接入的工具和服务来。IDE 开源，不代表模型调用也免费。

## 更新得很快，可能也有 AI 在持续帮忙

上周留意这个项目时，Star 还只有 800 左右。到 2026 年 11 月 4 日，已经涨到 5800 左右了。

代码更新也很勤快。前两天检查上游，比我本地的基线多了 200 个提交。仅北京时间 11 月 4 日 0 点至 14 点，[主分支记录](https://api.github.com/repos/l0ng-ai/openidea/commits?per_page=100&since=2026-11-03T16%3A00%3A00Z&until=2026-11-04T06%3A00%3A00Z)就有 89 次提交，包含社区贡献和合并后的变更。

里面除了新功能，也有 Maven 依赖刷新、Windows Java 断点、Spring Boot 资源更新这些日常问题的修复。看着不断刷新的提交，我也有点好奇：作者是不是已经让 AI 日以继夜地帮忙维护了？

仓库里确实能看到一些线索。[AGENTS.md](https://github.com/l0ng-ai/openidea/blob/main/AGENTS.md)写了编码与检查规则；[`issue-fix`](https://github.com/l0ng-ai/openidea/blob/main/.agents/skills/issue-fix/SKILL.md)从问题复现一直管到修复、提交 PR；[`verify`](https://github.com/l0ng-ai/openidea/blob/main/.agents/skills/verify/SKILL.md)还要求启动实际应用、操作界面并保存验证证据。

我觉得很可能有 AI 在持续参与开发和验收。但是不是全天自动运行、人工审核占多少，仅凭这些记录还看不出来。一个集成 Agent 的 IDE，自己也在用面向 Agent 的流程维护，挺有意思。

## 我自己加了一个项目侧栏

个人定制版在这里：[enilu/openidea · feature/single-window-projects](https://github.com/enilu/openidea/tree/feature/single-window-projects)。

我在窗口里加了一个项目侧栏，用来保存常用项目，点击就能切换，也可以折叠成图标栏。一个窗口只激活一个项目，切换时先关闭前一个项目的服务，再恢复新项目的编辑会话。

我想要的其实比较简单：常用项目留在眼前，需要哪个就打开哪个，后台只运行当前项目。这部分是我个人分支加的功能。

上游后来也加入了[多项目 Workspace 和窗口组](https://github.com/l0ng-ai/openidea/blob/main/docs/workspaces-and-window-groups.md)。Workspace 可以让多个项目一起参与搜索、索引和运行；窗口组是在项目标签之间切换，保留各个项目的会话和服务。

这和我只激活一个项目的做法不太一样，后续同步时还得处理打开、关闭和恢复的差异。开源项目方便自己改，但是上游也改到同一块的时候，维护个人分支还是要花些功夫的。

项目地址：[l0ng-ai/openidea](https://github.com/l0ng-ai/openidea)，安装包在 [Releases](https://github.com/l0ng-ai/openidea/releases)。如果你也习惯 IDEA 的操作，又想换个轻一点的工具，可以拿自己的项目试试。
