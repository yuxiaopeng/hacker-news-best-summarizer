# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-05.md)

*最后自动更新时间: 2026-12-05 02:20:51*
## 1. HN 招聘趋势

**原文标题**: HN Jobs Trends

**原文链接**: [https://hnjobs.mathieularose.com/](https://hnjobs.mathieularose.com/)

**摘要：**

“HN Jobs Trends”是由马蒂厄·拉罗斯（Mathieu Larose）创建的一个简单且定期更新的追踪器，专注于源自 Hacker News (HN) 招聘贴的就业市场趋势。该资源最近更新于 2026 年 12 月 4 日，是一个极简主义的仪表板或信息页面，反映了 Hacker News 社区内发布的科技行业就业机会状况。

---

## 2. Claude 仍然容易受到旧越狱漏洞的攻击

**原文标题**: Claude still falls for old jailbreak exploits

**原文链接**: [https://spectrum.ieee.org/anthropic-ipo-security](https://spectrum.ieee.org/anthropic-ipo-security)

**摘要：**

网络安全与人工智能研究员大卫·库斯马尔（David Kuszmar）发表的一篇文章指出，Anthropic的Claude聊天机器人依然容易受到此前已被识别的越狱漏洞攻击。作者认为，该公司尚未对有关其聊天机器人中这些现有安全漏洞的报告做出充分回应或妥善解决。

---

## 3. 准备好应对后量子密码了吗？

**原文标题**: Got PQC?

**原文链接**: [https://www.gotpqc.com](https://www.gotpqc.com)

**摘要：**

文章《Got PQC?》探讨了如何使用 HAProxy 启用后量子密码学（PQC）和 TLS 终结。文章强调了采用 PQC 对于防范量子计算潜在威胁、确保网络安全未来的重要性，并提供了在 HAProxy 负载均衡器中实现这些先进密码学标准的指南。

---

## 4. 黄仁勋在参议院委员会听证会上的挑衅姿态

**原文标题**: Jensen Huang’s defiant approach during appearance before Senate committee

**原文链接**: [https://www.politico.com/news/2026/12/03/jensen-huang-senate-testimony-01192031](https://www.politico.com/news/2026/12/03/jensen-huang-senate-testimony-01192031)

无法访问文章链接。

---

## 5. 一个没有线程的操作系统：Actor 模型

**原文标题**: An OS with no threads: The Actor Model

**原文链接**: [https://www.timdbg.com/posts/dbgos-actor-model/](https://www.timdbg.com/posts/dbgos-actor-model/)

**摘要：**

本文探讨了 DbgOS 的设计。这是一个完全用 Rust 从头构建的实验性操作系统，它摒弃了传统线程，转而采用基于 Actor 的并发模型。要点包括：

* **Actor 模型与并发：** DbgOS 通过使用独立的“Actor”（仅通过非阻塞消息传递进行通信），消除了共享状态和锁原语。
* **操作系统强制与限制：** 操作系统强制执行严格的规则——无内存可写段、无阻塞、受限的处理程序执行时间，以及单线程的 Actor 消息处理。这消除了抢占、重入和数据竞争，同时依赖协作式多任务处理。
* **内存效率与传统线程的对比：** 与运行数千个内存密集型线程（通常每个需要 30–70KB 以及栈和寄存器）的现代操作系统不同，DbgOS 的无线程方法在空闲实例上仅消耗微不足道的内存。CPU 密集型任务则使用 Rust Futures 来处理异步操作。
* **代码热替换：** 由于模块具有强数据分区、无锁且执行时间受限，DbgOS 实现了安全、实时的模块热替换。利用模式派生元数据（`#[derive(Schema)]`），操作系统可以自动将持久性数据结构迁移到新版本。
* **对开发的影响：** 这种架构允许开发人员（或 AI 编程代理）即时更新驱动程序、UI 组件和应用程序，而无需重启系统或丢失状态。

---

## 6. Agent 框架需要它们的 eBPF

**原文标题**: Agent harnesses need their eBPF

**原文链接**: [https://ut-infraai.github.io/2026/12/01/agent-harnesses-need-their-ebpf/](https://ut-infraai.github.io/2026/12/01/agent-harnesses-need-their-ebpf/)

以下是该文章的中文以下是文章的简明摘要：

编码智能体正日益被用于合成整个系统，但允许智能体控制其自身的执行框架往往会导致性能不可预测、成本高昂以及安全违规。现有的解决方法——例如通过“框架工具”赋予智能体直接控制权（这会引起上下文焦虑并降低成功率），或让智能体使用外核（exokernel）模式编辑通用框架代码（这会允许隐蔽、未经验证的漏洞绕过护栏）——均无法提供可靠的安全性和性能。

为了解决这一问题，作者推出了 **ext**，这是一个安全、可扩展且能自我改进的智能体框架，其灵感来源于 **eBPF** 而非外核。*ext* 没有允许任意的代码修改，而是在机制和策略之间划出了一条严格的界限：框架保留对执行机制和不变量的所有权，而智能体则使用受限语言中的类型化钩子编写自定义执行策略。

在加载或更新任何策略之前，SMT 验证器（Z3）会从数学上证明该策略针对所有有效的钩子输入都满足所有内置及操作员指定的规则。

对 *ext* 早期评估的关键结果包括：
* **可证明的安全性：** 在 550 多次运行中实现了零规则违规，并在先前方法失效的情况下成功强制执行了预算和项目约束。
* **缓解压缩颠簸：** 通过优化上下文压缩，大幅提高了长视界、高 Token 任务的成功率。
* **以更低的成本实现更高的准确率：** 提高了多跳研究问答和编码任务的成功率，同时匹配或降低了执行成本。
* **自我改进：** 证明了智能体能够分析过去的执行情况以编写可重用的策略，并且强化学习（使用验证器接受度作为奖励）显著提升了有效策略的生成和任务准确率。

---

## 7. Show HN: misa77 – 解压速度比 zstd 快达 3 倍，且压缩率更高

**原文标题**: Show HN: misa77 – Up to 3x faster decompression than zstd, with better ratios

**原文链接**: [https://github.com/welcome-to-the-sunny-side/misa77/tree/main](https://github.com/welcome-to-the-sunny-side/misa77/tree/main)

**misa77 (v0.9.0)** 是一个新的开源、基于 LZ 的数据压缩库，专为“一次写入、多次读取”的工作负载而设计。它优先保证极高的解压吞吐量和强大的压缩比，而不是快速的编码速度。

### 核心特性与性能
* **解压速度：** 在保持相近或更好压缩比的同时，解压速度比同类的 LZ4 和 zstd 快 2 到 3 倍。
* **安全性：** 保证解压器在处理损坏或恶意输入时能够平稳终止，防止越界内存访问或未定义行为。
* **内存效率：** 压缩过程中具有恒定的内存使用量，与输入大小无关。

### 级别与格式
misa77 分为不同的压缩类别和级别：
* **1–6 级（轻量/重量级格式）：** 不带熵编码的简单 LZ 压缩，与 LZ4 和 Lizard 等编解码器竞争。第 3 级作为最快解码的默认级别，而第 6 级在不使用熵编码的情况下提供最佳压缩比。
* **11–13 级（熵格式）：** 结合了熵编码、差分编码和其他技术，可与 zstd、brotli 和 xz 竞争，以牺牲一定的解码速度为代价产生更高的压缩比（尽管仍优于 zstd）。

### 要求与使用
* **系统

---

## 8. 我刚从可靠消息来源听说 ECC P-256 被破解了

**原文标题**: I just heard from a reliable source that ECC P-256 was broken

**原文链接**: [https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html)

基于提供的文章，以下是主要内容的简明摘要：

*   **国家安全局（NSA）的紧急警告：** NSA 和美国网络安全和基础设施安全局（CISA）发布声明，敦促各组织迅速过渡到后量子密码学（PQC），并采用美国国家标准与技术研究院（NIST）的标准，以保护国家安全系统和关键基础设施免受新兴威胁的侵害。
*   **对椭圆曲线密码学（ECC）的影响：** 作者推断，近期的密码学发现（“SI进展”）显著削弱了256位椭圆曲线系统的安全性，而不是来自实际量子计算机的威胁。这一推论源于 NSA 的指导方针优先推荐某些算法，却排除了 P-256 和 EdDSA（涉及 X25519/Curve25519/Ed25519 等曲线以及诸如 BLS12-381 的配对密码学），同时对 RSA 闭口不谈。
*   **业界与政府的响应：** 亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和甲骨文等主流科技公司发表联合声明，支持迅速向 PQC 迁移。鉴于事态紧迫，NSA 明显建议使用诸如 X25519MLKEM768 的混合加密方案。
*   **“被破解”的定义与传言：** CISA 试图平息公众恐慌，称这些发现并未构成即时的、广泛的威胁。然而，作者指出其从“可靠消息源”处获悉，ECC P-256 在密码学上已被“破解”（意味着其安全性低于预期，尽管不一定立即暴露现行的运营系统），这与密码学界的普遍直觉不谋而合。

---

## 9. 华盛顿州雷德蒙德警察局秘密实施人工智能大规模监控

**原文标题**: Redmond WA Police secretly implemented AI mass surveillance

**原文链接**: [https://eastsidewatch.com/news/2026/11/redmond-police-secretly-implemented-ai-mass-surveillance/](https://eastsidewatch.com/news/2026/11/redmond-police-secretly-implemented-ai-mass-surveillance/)

**摘要：**

根据J·阿尔瓦雷斯（J. Alvarez）的一项调查报道，华盛顿州雷德蒙德警察局秘密部署了一个基于Axon Fusus平台的AI驱动大规模监控系统，此举绕过了公众知情权并违反了警察局内部政策。

该系统实施的关键细节包括：
* **功能：** 超过115个升级版的高清交通摄像头被24/7全天候连接到Axon Fusus平台。该系统具备车牌自动识别（ALPR）、持续的AI监控和搜索功能——例如“Fusus Sentry”智能代理，能够实时追踪衣物颜色或车型等特定视觉标记。
* **保密性与违规操作：** 尽管警察局政策要求在监控技术方面保持公众透明度并开展社区沟通，但雷德蒙德警方在2025年10月之前就秘密激活了“实时信息中心”（RTIC），且未向公众披露。市议会的工作汇报淡化了该技术的范围，声称它没有增加新的监控功能。此外，Axon Fusus和RTIC均未被列入该市网站上的公共技术清单。
* **隐私与滥用隐患：** 该系统采用30天的视频保留政策，允许警方构建追踪市民行踪的详细“生活轨迹”。文章指出，该技术已经导致了一起无辜平民被错误逮捕的事件。尽管雷德蒙德市议会此前曾因隐私顾虑禁止使用Flock摄像头，但警察局却悄悄改用了Fusus。

**行动建议：** 
作者呼吁关注隐私和警方权力扩张的雷德蒙德居民，在2026年11月30日至12月14日期间申请空缺的市议会职位，以协助改革当地的监控法律和政策。

---

## 10. 为什么国家安全局希望你抓紧时间

**原文标题**: Why the NSA Wants You to Hurry

**原文链接**: [https://unmitigatedrisk.com/2026/12/why-the-nsa-wants-you-to-hurry/](https://unmitigatedrisk.com/2026/12/why-the-nsa-wants-you-to-hurry/)

**总结：**

本文讨论了美国国家安全局（NSA）最近发布的一项建议，敦促国家安全系统的所有者和供应商加速向后量子密码学（PQC）过渡。虽然专家们对该警告是否暗示了新出现漏洞的密码学曲线（如较小的椭圆曲线）存在争议，但作者强调，这种紧迫性的核心驱动力是实际层面的：人工智能在数学领域发展迅猛，而迁移大规模IT基础设施需要数十的时间。

核心要点与建议采取的行动包括：
* **人工智能因素：** 人工智能正在加速数学发现并测试密码学假设，这意味着以往受信任的算法可能会比预期更早地面临未知的漏洞。
* **采购杠杆：** 该建议赋予了政府和企业买家一项指令，即*现在*就要求供应商提供具备密码敏捷性的硬件和软件，以确保设备在过时并遭到利用之前能够进行更新。
* **防御者的即时步骤：** 
  * 立即将高机密性流量迁移至使用ML-KEM的混合密钥交换，因为今天录制的加密数据日后可能会被解密。
  * 密切关注ML-DSA（NSA选择的后量子签名方案），因为针对当前曲线的经典伪造攻击将允许攻击者在不需要量子计算机的情况下冒充服务器或签署恶意软件更新。
  * 评估系统兼容性，在生产环境中演练迁移机制，并构建密码敏捷性，以经受住未来算法的转变而不会导致网络中断。

归根结底，作者认为，无论针对特定密码学的攻击是否已经迫在眉睫，各组织都应听从警告并立即进行升级，因为等到攻击被普遍证实的那一刻才采取行动就为时已晚。

---

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 2 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 3 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 4 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 5 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 6 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 7 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 8 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 9 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 10 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 11 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 12 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 13 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 14 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 15 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 16 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 17 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 18 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 19 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 20 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 21 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 22 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 23 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 24 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 25 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 26 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 27 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 28 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 29 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 30 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 31 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 32 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 33 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 34 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 35 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 36 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 37 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 38 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 39 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 40 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 41 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 42 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 43 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 44 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 45 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 46 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 47 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 48 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 49 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 50 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 51 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 52 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 53 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 54 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 55 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 56 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 57 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 58 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 59 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 60 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 61 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 62 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 63 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 64 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 65 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 66 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 67 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 68 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 69 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 70 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 71 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 72 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 73 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 74 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 75 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 76 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 77 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 78 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 79 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 80 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 81 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 82 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 83 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 84 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 85 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 86 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 87 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 88 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 89 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 90 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 91 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 92 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 93 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 94 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 95 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 96 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 97 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 98 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 99 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 100 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 101 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 102 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 103 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 104 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 105 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 106 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 107 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 108 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 109 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 110 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 111 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 112 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 113 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 114 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 115 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 116 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 117 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 118 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 119 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 120 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 121 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 122 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 123 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 124 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 125 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 126 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 127 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 128 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 129 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 130 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 131 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 132 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 133 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 134 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 135 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 136 | [2026-07-13](output/hacker_news_summary_2026-07-13.md) |
| 137 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 138 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 139 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 140 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 141 | [2026-07-12](output/hacker_news_summary_2026-07-12.md) |
| 142 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 143 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 144 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 145 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 146 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 147 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 148 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 149 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 150 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 151 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 152 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 153 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 154 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 155 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 156 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 157 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 158 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 159 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 160 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 161 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 162 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 163 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 164 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 165 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 166 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 167 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 168 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 169 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 170 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 171 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 172 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 173 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 174 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 175 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 176 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 177 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 178 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 179 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 180 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 181 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 182 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 183 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 184 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 185 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 186 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 187 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 188 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 189 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 190 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 191 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 192 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 193 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 194 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 195 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 196 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 197 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 198 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 199 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 200 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 201 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 202 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 203 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 204 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 205 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 206 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 207 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 208 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 209 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 210 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 211 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 212 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 213 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 214 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 215 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 216 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 217 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 218 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 219 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 220 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 221 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 222 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 223 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 224 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 225 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 226 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 227 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 228 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 229 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 230 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 231 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 232 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 233 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 234 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 235 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 236 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 237 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 238 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 239 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 240 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 241 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 242 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 243 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 244 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 245 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 246 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 247 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 248 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 249 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 250 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 251 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 252 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 253 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 254 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 255 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 256 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 257 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 258 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 259 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 260 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 261 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 262 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 263 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 264 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 265 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 266 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 267 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 268 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 269 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 270 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 271 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 272 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 273 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 274 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 275 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 276 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 277 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 278 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 279 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 280 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 281 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 282 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 283 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 284 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 285 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 286 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 287 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 288 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 289 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 290 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 291 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 292 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 293 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 294 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 295 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 296 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 297 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 298 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 299 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 300 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 301 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 302 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 303 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 304 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 305 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 306 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 307 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 308 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 309 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 310 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 311 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 312 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 313 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 314 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 315 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 316 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 317 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 318 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 319 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 320 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 321 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 322 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 323 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 324 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 325 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 326 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 327 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 328 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 329 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 330 | [2025-12-28](output/hacker_news_summary_2025-12-28.md) |
| 331 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 332 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 333 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 334 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 335 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 336 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 337 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 338 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 339 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 340 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 341 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 342 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 343 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 344 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 345 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 346 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 347 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 348 | [2025-12-12](output/hacker_news_summary_2025-12-12.md) |
| 349 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 350 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 351 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 352 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 353 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 354 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 355 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 356 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 357 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 358 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 359 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 360 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 361 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 362 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 363 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 364 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 365 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 366 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 367 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 368 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 369 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 370 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 371 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 372 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 373 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 374 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 375 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 376 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 377 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 378 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 379 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 380 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 381 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 382 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
