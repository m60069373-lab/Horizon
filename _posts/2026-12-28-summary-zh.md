---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 40 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [Anthropic 确认 Claude Desktop 内置加密二进制文件](#item-tech-news-1) ⭐️ 8.0/10
2. [M4 Max 运行 Linux 电池续航达 macOS 的 2.8 倍](#item-tech-news-2) ⭐️ 7.0/10
3. [Epoch AI：英伟达 AI 芯片占全球 EUV 产能升至 6-9%](#item-tech-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Anthropic 确认 Claude Desktop 内置加密二进制文件](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 8.0/10

Anthropic 工程师确认 Claude Desktop 曾内置一个 255 KB 的加密二进制文件（resources/umber-finch.bin），该文件不含本地解密密钥，需通过服务器端开关激活；激活后通过 /device\_check\_token 接口下发解密密钥，并回传一份加密报告，使用户即使查看网络流量也无法检查其内容。

hackernews · stefan\_ · 12月28日 02:32 · [社区讨论](https://news.ycombinator.com/item?id=51080837)

**「时间线」** 该模块最早于 2026 年 12 月 25 日由 LiteLoaderCC 项目的一篇中文技术报告披露，两天后 Anthropic 员工予以确认。12 月 28 日 03:13 UTC，Anthropic 发布 19.39161.8 和 20.3155.2 版本，在 Windows 和 macOS 上删除了该文件，未附变更日志说明。

**「安全影响」** 尚未更新到上述版本的机器上，该二进制文件仍保留在磁盘上。社区讨论进一步指出，任何连接第三方推理服务的桌面代理本质上拥有完整 shell 权限，推理服务方一旦被攻破即可向用户机器下发任意工具调用。

**「社区讨论」** 社区中一个核心争论是：有用户认为 Claude Code 及任何连接第三方推理服务的代理本质上就是远程访问工具（RAT），真正的

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.clawmessenger.com/blog/claude-desktop-umber-finch-audit">Claude Desktop umber-finch.bin: removed — Claw Messenger</a></li>
<li><a href="https://cryptobriefing.com/anthropic-disables-claude-umber-finch-module/">Anthropic shuts off Claude Desktop’s Umber Finch module after ...</a></li>

</ul>
</details>

**标签**: `#ai-security`, `#software-distribution`, `#trust-and-ethics`, `#desktop-applications`, `#anthropic`

---

<a id="item-tech-news-2"></a>
### [M4 Max 运行 Linux 电池续航达 macOS 的 2.8 倍](https://axxzywastaken.github.io/aurora-feed/) ⭐️ 7.0/10

开发者 AxxzyWasTaken 报告称，在 16 英寸 MacBook Pro M4 Max 上运行 Linux 时，空闲功耗仅为 2.56W，而 macOS 为 4.78W，空闲续航从约 21 小时提升至约 39 小时，最高达 2.8 倍。该结果源于 18 项功耗优化补丁及图形栈改进，静态桌面下 GPU 唤醒次数为零，后台任务全部调度至能效核心。作者注明测试条件为低亮度、12 秒采样，数据来自单一博客来源，尚未经独立复现。

hackernews · cwaffles · 12月28日 00:56 · [社区讨论](https://news.ycombinator.com/item?id=51080048)

**「背景」** 该报告是作者长期维护的 Aurora Apple Silicon Linux 项目的一部分，涵盖 Mesa 图形驱动和 Omarchy 系统层的持续优化。据 tproger 和 techtreesolution 的报道，这 18 项内核级功耗修复将 M4 Max 上的功耗降低了最高 64%，是该项目在 SMC 电源轨遥测和能效调度方面积累工作的集中体现。

**「实际影响」** 随着 Linux 7.5 内核已为 M4 Pro、M4 Max 和 M5 添加原生 Device Tree 支持，以及 Gravity Linux 于 2026 年 9 月在 M4 Mac mini 上实现 GPU 加速启动，Apple Silicon 上的 Linux 生态正快速成熟。对于追求长续航和可定制性的开发者而言，MacBook 搭配 Linux 的组合在硬件性能和软件自由度之间提供了此前不存在的平衡点，但当前仍依赖 Asahi Linux 等社区项目，官方支持尚未到位。

**「社区讨论」** 评论者 kbuck 认为若数据可靠，这将使 MacBook 加 Linux 成为"最佳开发者笔记本"，并指出 macOS 日常使用中需要安装大量后台工具来弥补设计缺陷。另一评论者 jcims 则从 30 年前笔记本支持经历出发，指出 Linux 在被动散热设备上的功耗优势并非新鲜事，暗示该结果在工程上并不意外。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tproger.ru/news/macbook-pro-m4-max-s-linux-stal-rabotat-ot-batarei-do-2-8-raza">Linux на MacBook Pro M 4 Max : до 2 , 8 раза дольше от батареи</a></li>
<li><a href="https://techtreesolution.com/en/blog/m4-max-linux-battery-efficiency-breakthrough">M4 Max on Linux: How Apple Silicon Achieves 2.8x Battery Life</a></li>
<li><a href="https://github.com/AxxzyWasTaken/aurora-feed">GitHub - AxxzyWasTaken/aurora-feed: Live RSS feed &amp; changelog ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Linux_on_Apple_devices">Linux on Apple devices - Wikipedia</a></li>
<li><a href="https://www.linuxjournal.com/content/linux-75-lays-groundwork-native-apple-m4-pro-m4-max-and-m5-mac-support">Linux 7.5 Lays the Groundwork for Native Apple M 4 Pro, M 4 Max , and...</a></li>
<li><a href="https://modelfit.io/blog/gravity-linux-m4-mac-mini-local-llm/">Linux With GPU Acceleration Now Boots on the M 4 Mac Mini: Can...</a></li>

</ul>
</details>

**标签**: `#apple-silicon`, `#linux`, `#power-management`, `#developer-hardware`, `#macos`

---

<a id="item-tech-news-3"></a>
### [Epoch AI：英伟达 AI 芯片占全球 EUV 产能升至 6-9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI 的数据分析显示，英伟达 AI 芯片目前消耗全球 EUV 光刻产能的 6%至 9%，而 2023 年这一比例仅为 1%。该数据量化了 AI 硬件对全球最先进半导体制造资源在约两年内的快速扩张需求。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** EUV（极紫外）光刻是制造 5nm 及以下先进制程芯片的关键技术，目前全球仅有 ASML 一家公司能够生产 EUV 光刻机。需要指出的是，EUV 产能并非仅服务于 AI 芯片——消费级 CPU、GPU、手机 SoC 及 SSD 控制器等大量产品同样使用 EUV 制程，因此 6-9%是相对于全部 EUV 产能的份额。

**「产能影响」** ASML 计划将 2027 年低 NA EUV 产能从 2026 年的约 65 台系统增加约 30%，并正在研究 2028 年再增 30%的方案，但其 2027 年产能据报已接近满负荷预订，表明 AI 驱动的需求仍在持续超出供给扩张速度。

**「社区讨论」** 社区用户 ksec 指出，许多人对英伟达仅占 6-9%感到意外，但实际上 EUV 产能被大量非 AI 产品共享——2026 年出货的三星、联发科、高通和苹果 SoC（约 5 亿至 7 亿颗）以及消费级 Intel 和 AMD 处理器均使用 EUV 制程，因此这一比例反映的是 AI 芯片在整体先进制程制造中的实际份额，而非 AI 专用产能的占比。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.linkedin.com/posts/nnewstech_asml-upgrades-full-year-outlook-as-ai-boom-activity-7483541805381079040-JWlY">ASML Upgrades Outlook Amid AI Driven EUV Demand | LinkedIn</a></li>
<li><a href="https://singularity.kiwi/asml-q2-2026-raises-forecast-euv-capacity-2026/">ASML Just Raised Its 2026 Forecast to €45 Billion... | Singularity.Kiwi</a></li>
<li><a href="https://www.remio.ai/post/asml-spare-parts-price-hike-pressures-samsung-and-sk-hynix-as-ai-expansion-accel">ASML Spare Parts Price Hike Pressures Samsung and SK hynix as AI...</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#semiconductor manufacturing`, `#EUV lithography`, `#hardware constraints`, `#Nvidia`

---
{% endraw %}
