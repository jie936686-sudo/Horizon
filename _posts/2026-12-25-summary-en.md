---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

{% raw %}
> From 10 items, 2 important content pieces were selected

---

**Technology News**
1. [Backdoor Discovered in Upstream Anacron Versions 2.3-46 Through 2.3-53](#item-tech-news-1) ⭐️ 8.0/10
2. [Jeff Geerling Builds Arm Hackintosh with Custom AMD Metal GPU Driver](#item-tech-news-2) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Backdoor Discovered in Upstream Anacron Versions 2.3-46 Through 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

A disclosure on the oss-security mailing list revealed a supply-chain backdoor introduced into upstream anacron versions 2.3-46 through 2.3-53 in December 2025. The malicious code added hidden verification checks that execute a 4KB payload placed in /tmp as root if its SHA-256 hash matches a concealed target string. The backdoor affects distributions shipping these newer package builds, including Ubuntu 26.10, Kali Linux, and Debian testing/sid, whereas Debian stable releases remain unaffected.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**「Background」** Anacron is a Linux time-based job scheduler that executes periodic maintenance tasks on systems that are not powered on continuously. The backdoor originated from a December 2025 commit to the anacron repository on salsa.debian.org, which ostensibly added file hash checking support but secretly concealed execution logic inside readtab.c.

**「Impact」** Systems running affected packages face local root privilege escalation if an attacker or unprivileged local process writes a matching 4KB payload to the /tmp directory.

**「Community Discussion」** Commenters expressed alarm that a substantial code change adding little practical value to a mature package was merged without thorough review. Others noted that Debian stable users are safe because Debian 13 \(trixie\) ships version 2.3-43, while also discussing whether automated AI code review tools could have detected the backdoor.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss - security - backdoor in upstream anacron since Dec 2025</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>

</ul>
</details>

**Tags**: `#security`, `#open-source`, `#linux`, `#supply-chain-security`, `#vulnerabilities`

---

<a id="item-tech-news-2"></a>
### [Jeff Geerling Builds Arm Hackintosh with Custom AMD Metal GPU Driver](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Systems engineer and content creator Jeff Geerling created an Arm-based Hackintosh running on non-Apple Arm hardware, powered by a custom native Arm graphics driver named Windfall. The driver enables hardware-accelerated graphics compute under Apple's Metal API for discrete AMD Polaris, RDNA2, and RDNA3 GPUs on Arm workstations like the System76 Thelio Astra. This implementation demonstrates functional macOS Metal compute on non-Apple Arm processors paired with third-party PCIe graphics cards.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**「Background」** While macOS previously supported discrete AMD PCIe graphics cards on x86 Intel Macs, Apple did not include drivers for third-party PCIe GPUs when transitioning the operating system to Apple Silicon Arm architecture. Projects targeting non-Apple Arm hardware with standard PCIe slots require custom driver development to restore accelerated Metal rendering and compute capabilities for external graphics cards.

**「Community Discussion」** In the discussion, developer steelbrain suggested validating the driver against their open-source metal2vulkan test suite to check its Metal API compliance. Other participants shared experiences using early Hackintosh systems for iOS development before standard Mac hardware was affordable for them.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD ... - Jeff Geerling</a></li>
<li><a href="https://appleinsider.com/articles/26/12/24/arm-hackintosh-with-128-cores-hints-at-what-mac-pro-could-have-been">ARM Hackintosh with 128 cores shows Mac Pro&#x27;s lost potential</a></li>

</ul>
</details>

**Tags**: `#hackintosh`, `#arm-architecture`, `#gpu-drivers`, `#macos`, `#hardware`

---
{% endraw %}
