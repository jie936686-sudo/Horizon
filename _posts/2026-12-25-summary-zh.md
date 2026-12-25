---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

{% raw %}
> 从 10 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [Calif 披露基于 TLS 漏洞的 AirDrop 0-click 漏洞利用链](#item-tech-news-1) ⭐️ 8.0/10
2. [Arm 架构黑苹果实现 AMD 显卡 Metal 驱动支持](#item-tech-news-2) ⭐️ 8.0/10
3. [Linux Anacron 软件包上游被曝自 2025 年底起存在后门](#item-tech-news-3) ⭐️ 8.0/10
4. [Ruby 4.1 发布：重点关注内存效率与并发演进](#item-tech-news-4) ⭐️ 7.0/10
5. [荷兰法院判令 Meta 在当地停售智能眼镜](#item-tech-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Calif 披露基于 TLS 漏洞的 AirDrop 0-click 漏洞利用链](https://calif.io/research/airdrop) ⭐️ 8.0/10

安全研究机构 Calif 披露了一套针对苹果 AirDrop 的 5 阶段零点击（0-click）远程代码执行漏洞利用链。攻击者利用 TLS 证书验证漏洞伪造设备所有者或联系人身份，诱使 AirDrop 自动接收并打开恶意 PDF 文件，进而结合 PDF 查看器漏洞、沙箱逃逸及内核漏洞完全控制设备。测试显示，即便开启“锁定模式”（Lockdown Mode）虽然会弹出接收确认提示，但伪造的身份标识依然能够生效。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** AirDrop 依赖 TLS 协议对传输双方进行身份认证，在信任联系人之间默认支持免确认接收文件。研究人员发现的 TLS 校验缺陷打破了这一安全前提，使得无线近场攻击者能够无需配对即冒充受信任设备。

**「影响」** 该研究证实了结合近场身份伪造与文档解析漏洞可直接突破 iOS 边界控制，暴露出系统在面对无线近场复合漏洞链时的严重安全隐患。

**「社区讨论」** 社区讨论聚焦于 iOS 系统中 PDF 解析器频繁暴露漏洞的问题，质疑该组件为何缺乏更严格的沙箱隔离防护。同时，部分开发者也对研究团队掌握的其他未公开高级利用链的合规披露表达了关注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>
<li><a href="https://calif.io/research/airdrop">AirDrop Me If You Can | Calif</a></li>
<li><a href="https://news.ycombinator.com/item?id=51043148">A full 0-click AirDrop chain from a TLS bug | Hacker News</a></li>

</ul>
</details>

**标签**: `#security`, `#ios`, `#exploit-chain`, `#vulnerability-research`, `#airdrop`

---

<a id="item-tech-news-2"></a>
### [Arm 架构黑苹果实现 AMD 显卡 Metal 驱动支持](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling 在搭载 128 核 Ampere 处理器的 System76 Thelio Astra 工作站及树莓派 5 等 Arm 硬件上成功引导运行了 macOS，并通过开发自定义 Metal 驱动程序，实现了对 AMD RDNA3 等独立显卡以及树莓派 VideoCore VII GPU 的硬件加速支持。该项目突破了 macOS 对官方芯片架构的限制，在非 Apple 自研的 Arm 硬件上实现了 Xcode 运行和多显示器输出功能。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「项目背景」** 随着 Apple 逐步放弃 Intel 平台并全面转向 Apple Silicon 架构，基于 x86 硬件的传统黑苹果（Hackintosh）构建方式正逐渐走向终结。然而，开发者开始将目标转向在通用 Arm 工作站及单板计算机上引导运行 macOS，并通过重写内核与图形驱动来解决跨平台的硬件适配难题 \[tool-1-1, tool-1-2\]。

**「技术影响」** 该项目验证了在标准 Arm 硬件体系下为第三方 GPU 编写 macOS Metal 图形驱动的可行性，为非 Apple 硬件运行图形密集型 macOS 任务开拓了新的底层工程探索路径。

**「社区讨论」** 社区开发者提到 Metal 缺乏面向第三方 GPU 驱动编写者的公开技术规范，建议使用测试套件校验驱动的一致性；同时也有观点认为 Apple 的核心价值在于其硬件性能，在非 Apple 设备上安装 macOS 的尝试与多数用户的实际需求背道而驰。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs</a></li>
<li><a href="https://xenospectrum.com/en/arm-hackintosh-macos-27-amd-gpu/">macOS 27 Boots on Raspberry Pi 5 and Ampere-Based Thelio ...</a></li>

</ul>
</details>

**标签**: `#Hackintosh`, `#Arm`, `#GPU Drivers`, `#macOS`, `#Hardware`

---

<a id="item-tech-news-3"></a>
### [Linux Anacron 软件包上游被曝自 2025 年底起存在后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

安全研究人员披露，定时任务调度工具 anacron 在上游版本 2.3-46 至 2.3-53 中植入了恶意后门。该后门代码最早于 2025 年 12 月被引入，受影响的发行版包括 Ubuntu 26.10、Kali Linux 以及 Debian testing/sid 等较新的系统。Debian Stable 等使用更早版本的稳定发行版不受此次后门事件影响。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「项目背景」** Anacron 是 Linux 系统中用于在错失计划时间（例如关机期间）后补执行定时任务的调度工具。谷歌安全研究人员于 2026 年 12 月 23 日向 Debian 安全团队通报了这一潜伏了一年之久的隐蔽修改，并在次日将其公开于邮件列表。

**「潜在影响」** 攻击者如果能够传入与特定 SHA-256 哈希值匹配的 4KB 载荷，即可在受影响的系统上以 root 极高权限执行任意代码。

**「社区讨论」** 社区讨论指出，Debian 稳定版用户可确定免受影响，但 Ubuntu 26.10 和 Kali Linux 用户需注意防范。也有开发者质疑，为何这样一个长期处于稳定状态的基础软件包会直接合并缺乏实际价值且未经严格审查的大幅度代码变更。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cybersecuritynews.com/debian-anacron-backdoor/">Google Uncovers Year-Old Backdoor in Debian’s Anacron That ...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package ...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss-security - backdoor in upstream anacron since Dec 2025</a></li>

</ul>
</details>

**标签**: `#security`, `#open source`, `#linux`, `#supply chain security`

---

<a id="item-tech-news-4"></a>
### [Ruby 4.1 发布：重点关注内存效率与并发演进](https://nithinbekal.com/posts/ruby-4-1/) ⭐️ 7.0/10

Nithin Bekal 的文章汇总了 Ruby 4.1 版本的新特性与性能优化。根据社区反馈，该版本在内存占用效率上带来显著提升，并进一步拓展了 Ractor 并发模型在实际应用中的可行性。这一更新延续了 Ruby 官方每年圣诞节发布重大版本的传统。

hackernews · nithinbekal · 12月25日 02:58 · [社区讨论](https://news.ycombinator.com/item?id=51045612)

**「背景介绍」** Ruby 长期保持着在每年 12 月 25 日发布新版本的固定节奏。近期的版本迭代主要围绕提升执行性能、降低内存消耗以及利用 Ractor 等机制增强多核并行能力展开。

**「社区讨论」** 社区讨论呈现出对 Ruby 发展方向的不同思考：有开发者强调 Ruby 4.1 在内存效率上的优化以及 Ractor 并发特性的进步；另有观点探讨了在 AI 生成代码日益普及的背景下，Ruby 原本面向人类设计的语法易用性所面临的定位挑战。

**标签**: `#ruby`, `#programming-languages`, `#software-engineering`, `#open-source`

---

<a id="item-tech-news-5"></a>
### [荷兰法院判令 Meta 在当地停售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

荷兰法院判令 Meta 立即在该国停止销售搭载摄像头的智能眼镜。法院裁定，该设备隐蔽的录制功能以及微弱的指示灯可能导致大规模且结构性的隐私侵犯，并增加了旁观者判断自己是否正被偷拍的负担。Meta 对该判决结果表示坚决反对。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** Meta 与眼镜巨头依视路路逊梯卡合作推出的智能眼镜集成了微型摄像头，允许用户在日常生活中拍摄视频和音频 \[tool-2-2\]。而在荷兰法律中，在公共场所秘密拍摄陌生人或将摄像头对准公共区域本身属于违法行为。

**「影响」** Meta 必须立即暂停荷兰境内的智能眼镜销售，这一裁决也逼迫硬件厂商重新评估欧洲市场对可穿戴设备隐私提醒机制的合规要求。

**「社区讨论」** 部分网友支持判决，指出隐蔽摄像眼镜违背了当地禁止偷拍的法律，且旁观者难以分辨普通眼镜与拍摄设备；也有观点质疑，商店监控和手机口袋偷拍同样普遍存在，单独禁售智能眼镜缺乏统一的监管标准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://abcnews.com/International/wireStory/dutch-court-bans-sales-meta-glasses-netherlands-citing-139164747">Dutch court bans sales of Meta glasses in the Netherlands ...</a></li>

</ul>
</details>

**标签**: `#smart-glasses`, `#privacy`, `#tech-policy`, `#meta`, `#hardware`

---
{% endraw %}
