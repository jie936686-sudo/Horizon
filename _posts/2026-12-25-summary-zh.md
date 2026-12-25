---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

{% raw %}
> 从 10 条内容中筛选出 2 条重要资讯。

---

**科技新闻**
1. [Linux 工具 Anacron 上游出现后门，波及 Ubuntu 26.10 与 Kali Linux](#item-tech-news-1) ⭐️ 8.0/10
2. [开发者实现基于非苹果 Arm 硬件与 AMD 显卡的 Hackintosh](#item-tech-news-2) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Linux 工具 Anacron 上游出现后门，波及 Ubuntu 26.10 与 Kali Linux](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

安全邮件列表 oss-security 披露 Linux 定时任务工具 anacron 的上游版本 2.3-46 至 2.3-53 中存在恶意后门。攻击者在源码 readtab.c 中隐藏了逻辑，当 /tmp 目录下存在精确为 4KB 且 SHA-256 哈希值与预设硬编码匹配的文件时，anacron 会以 root 权限执行该 Payload。该后门波及 Ubuntu 26.10、Debian testing/sid 以及 Kali Linux 等发行版，而 Debian 13 稳定版（使用 2.3-43 版本）不受影响。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** Anacron 是一种在系统关机或休眠后弥补未执行定时任务的 Linux 服务。该后门于 2025 年 12 月以“修复缺陷并增加文件哈希检查”为名被提交至 salsa.debian.org 仓库，隐蔽植入后直到最近的 Debian 软件包审计中才被查出。

**「影响」** 使用受影响发行版（如 Debian testing、Ubuntu 26.10 和 Kali Linux）的系统存在被攻击者利用低权限本地写入 /tmp 目录实施 root 提权的风险，管理员需核对并升级或降级该软件包。

**「社区讨论」** 社区开发者质疑为何一个长期稳定且无实际新需求的基础软件包会被轻率地合并大幅度修改；测试还表明，常规的 AI 代码审查工具在提交当时很难识别出此类隐蔽的逻辑后门。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss - security - backdoor in upstream anacron since Dec 2025</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.youtube.com/watch?v=WER-K6I8FsE">Бэкдор в Linux оставался незамеченным год. Как... - YouTube</a></li>

</ul>
</details>

**标签**: `#security`, `#open-source`, `#linux`, `#supply-chain-security`, `#vulnerabilities`

---

<a id="item-tech-news-2"></a>
### [开发者实现基于非苹果 Arm 硬件与 AMD 显卡的 Hackintosh](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling 展示了在非 Apple Arm 硬件（如 System76 Thelio Astra 工作站）上构建并运行 macOS 的 Hackintosh 方案。为了解决 macOS 在非苹果 Arm 架构下缺少第三方显卡驱动的问题，他编写了名为 Windfall 的原生 Arm Metal 驱动程序，成功为 AMD Polaris、RDNA2 和 RDNA3 架构的独立显卡提供了图形与计算加速功能。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「项目背景」** 随着苹果将 Mac 产品线全面迁移至自研的 Apple Silicon 芯片并逐步淘汰 Intel 架构，传统的 x86 平台 Hackintosh 项目逐渐面临停滞 \[tool-1-2\]。此外，macOS 官方并未针对非苹果出品的 Arm 处理器及 PCIe 独立显卡提供 Metal API 的驱动支持 \[tool-1-1\]。

**「社区讨论」** 开发者 steelbrain 指出 Metal 并没有为 GPU 驱动开发者提供公开规范，并建议使用兼容性测试套件来验证该驱动。另一类代表性观点则认为，苹果硬件本身非常优秀而软件存在局限，因此在非苹果硬件上安装 macOS 的需求与多数希望在苹果硬件上运行其他系统的用户需求正好相反。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD ... - Jeff Geerling</a></li>
<li><a href="https://appleinsider.com/articles/26/12/24/arm-hackintosh-with-128-cores-hints-at-what-mac-pro-could-have-been">ARM Hackintosh with 128 cores shows Mac Pro&#x27;s lost potential</a></li>

</ul>
</details>

**标签**: `#hackintosh`, `#arm-architecture`, `#gpu-drivers`, `#macos`, `#hardware`

---
{% endraw %}
