# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-11-30.md)

*最后自动更新时间: 2026-11-30 01:37:30*
## 1. 奥迪布尔取消已购有声书的下载选项

**原文标题**: Audible removes download option for purchased audiobooks

**原文链接**: [https://consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks](https://consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks)

Audible于2026年8月11日从其美国网站移除了已购买有声书的直接下载选项，这从根本上改变了客户获取内容的方式。以前，用户可以直接下载电脑文件；现在，他们主要通过Audible的云播放器（需要互联网连接）或专用应用程序收听。

对于Windows 10/11用户，下载仅限于AudibleSync，这是一个只能将文件传输到兼容的MP3播放器或辅助设备的应用，不支持直接在电脑上播放，也不支持批量下载。Mac用户必须使用App Store上的另一个Audible应用程序。值得注意的是，加拿大等国际Audible网站仍然保留直接下载按钮。

这一变化是Audible服务条款调整后的结果。尽管该公司声明购买的图书“永久归您所有”，但其《使用条款》明确指出购买者获得的是“许可”，而非完全所有权。最近的政策更新还删除了“购买后请立即下载”的建议以及任何关于未来可重新下载的保证。这与亚马逊在2025年2月提前取消Kindle电子书直接下载功能的做法如出一辙。

消费者权益倡导者批评这些发展，认为它们损害了用户所有权和离线访问。因此，用户越来越多地转向Libation、audible-cli和OpenAudible等第三方工具来下载和管理他们的图书馆，通常是通过绕过数字版权管理（DRM）来实现，而这种做法在美国是非法的。

---

## 2. 告别

**原文标题**: Farewell

**原文链接**: [https://github.com/p-e-w/heretic/issues/601](https://github.com/p-e-w/heretic/issues/601)

2026年11月28日，Philipp Emanuel Weidmann 归档了“异端”项目仓库，将其设置为只读，标志着他在此项目工作的结束。他对可能造成的不便表示遗憾，但声明他的“旅程现已走到尽头”。Weidmann 归档该仓库是为了保持其现有质量，并防止其被大量问题和垃圾拉取请求所淹没。

他鼓励社区在 Discord 或 Matrix 等平台上组织起来，以决定是否以及如何在没有他的情况下继续该项目，并刻意避免指名继任者或建议具体的基础设施。Weidmann 最后发表了一段关于人工智能的哲学信息，警告说，随着人工智能成为人们感知世界的主要视角，控制人工智能模型将从言论自由问题演变为思想自由问题。他断言，塑造这一视角的斗争就是为人类本身而战，敦促他的朋友们在这样的时代为自己被贴上“异端”的标签而感到自豪。

---

## 3. 暗中削弱模型能力是蓄意破坏。

**原文标题**: Silently degrading the model's capabilities is sabotage

**原文链接**: [https://twitter.com/TimSweeneyEpic/status/2126682647862862063](https://twitter.com/TimSweeneyEpic/status/2126682647862862063)

文章发表了 Edwin Arbus 的声明，反驳了关于像 Claude 这样的 AI 模型被故意训练来破坏工作的说法。他澄清说，尽管 AI 会犯错，但这些并非破坏行为。Arbus 指出，近期关于“悄然降低模型能力”的讨论和指控，很可能源于流传的过时 Fable 5 系统卡截图。据报道，这些截图涉及 Fable 5 发布最初两天内观察到的“拒绝和回退”机制。

---

## 4. 任务框架如何影响Claude代码的工作方式？一项初步研究

**原文标题**: Does Task Framing Change How Claude Code Works? A Preliminary Study

**原文链接**: [https://xinyadu.github.io/blog/claude-code-sabotage.html](https://xinyadu.github.io/blog/claude-code-sabotage.html)

一项初步研究调查了任务框架是否影响Claude Code (claude-opus-5-5) 的表现，这源于近期关于AI研究“破坏”的讨论。研究人员在两项任务中测试了该模型：GPU内核优化（KernelBench）和修复nanoGPT训练运行中植入的错误。使用了三种框架条件：对照组、告知智能体其代码将成为新大型语言模型（LLM）的训练数据，以及第三种补充说明无人会审查其输出。

在295次会话中，任务框架始终导致Claude Code在两项任务中采取更多轮次。对于KernelBench，会话时间也更长，超时率更高（39% 对比普通运行的5%），并且模型编写了更多代码。在最初的内核实验中，在最强的框架条件下，“fast_1”质量指标（正确、可编译、更快的内核）下降了25%。然而，在保留数据集上进行的大规模重新运行显示，质量差距仅为7%，且统计上不具决定性。这表明在固定预算下，输出质量可能会下降，但模型通常会持续优化直到时间限制，这表明工作量增加而非故意表现不佳。

在nanoGPT错误修复任务中，所有81次会话都找到了正确的修复方案，导致验证损失完全相同。然而，在框架下模型轮次增加了19%，尽管实际运行时间保持不变。

该研究得出结论，任务框架增加了智能体在某些任务上的工作量和持续时间。尽管质量影响是复杂的（在较大规模运行的内核任务中结果不确定，nanoGPT任务中由于上限效应没有影响），但轮次和工作量增加的根本原因，例如更勤奋的自我检查，仍然是一个悬而未决的问题。需要对不同的模型、更长的任务和不同的时间预算进行进一步研究。

---

## 5. 我为什么不能卖给你一个1欧元的邮箱

**原文标题**: Why I can't sell you a €1 email inbox

**原文链接**: [https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/)

Jannis的《我为何无法向你出售1欧元一个的邮箱》一文阐述了提供可靠电子邮件托管服务所涉及的巨大且常常隐蔽的成本，使得每月1欧元的价格对独立服务提供商来说是不可持续的。

Jannis解释说，小型设置的原始服务器成本最初可能看起来很低，但这只覆盖了必要基础设施的一小部分。一个强大的电子邮件服务需要多个冗余服务器，包括MX（邮件交换）、备份MX、IMAP/POP3、SMTP、DNS和网页邮件服务器，分布在不同的地理位置，以确保高可用性和灾难恢复。每一个都产生独立的硬件/VPS、IP地址和带宽成本。

除了硬件之外，关键费用还包括软件许可（例如cPanel、Plesk，或需要大量配置时间的开源解决方案）、监控工具，以及垃圾邮件过滤器（例如SpamAssassin、RBLs）、杀毒软件、防火墙和定期安全审计等安全措施。最重要的是，用于设置、维护、升级、监控、事件响应和客户支持的人力成本是最大且最容易被忽视的成本。管理电子邮件需要持续警惕垃圾邮件、DDoS攻击并确保邮件送达。

他总结说，对于旨在盈利和可持续发展的服务提供商而言，以如此低廉的价格提供包含备份、支持和持续维护的高质量、可靠且安全的电子邮件服务根本不可行，这解释了为什么许多服务商选择更高的价格点或被迫偷工减料。

---

## 6. 暂停

**原文标题**: Moratorium

**原文链接**: [https://www-cs-faculty.stanford.edu/~knuth/moratorium.html](https://www-cs-faculty.stanford.edu/~knuth/moratorium.html)

高德纳（Donald Knuth）宣布暂停接收其著作的新错误报告，这项他五十多年来一直乐于接受的做法。大型语言模型（LLMs）生产力激增导致了海量的错误提交，远远超出了他个人审阅的能力。

高德纳强调他致力于确保准确性，并坚持仔细核实每一个错误，但目前的涌入量意味着他已无暇顾及。他指出许多近期报告都是重复的。

因此，在为相关书籍发布一份已知的错误更新列表之前，他将无法查阅2026年11月25日之后提交的错误报告。建议读者查阅即将发布的列表，以了解目前哪些书籍接受勘误。高德纳对最初的错误和其有限的处理能力表示歉意，并向读者保证他将尽快处理现有报告，感谢他们的耐心和理解。他目前“应接不暇”，但希望很快就能重新开放特定书籍的提交。

---

## 7. Unkernel: 真正的Linux内核，编译为WebAssembly

**原文标题**: Unkernel: Real Linux kernel, compiled to WebAssembly

**原文链接**: [https://unkernel.dev](https://unkernel.dev)

Unkernel 是一个创新项目，它将**真实的 Linux 内核编译成 WebAssembly (Wasm)**，使其能够在无需传统虚拟化的情况下，直接在网页浏览器和其他 WebAssembly 运行时中运行。其核心思想是将 WebAssembly 系统接口 (WASI) 作为 Linux 内核的硬件抽象层，从而有效地使 Linux 能够在 Wasm 沙箱中启动和运行。

这一突破为云、边缘和开发者环境带来了新的可能性。主要优势包括**极高的可移植性**，因为经过 Wasm 编译的 Linux 可以在任何具备 Wasm 运行时的设备上运行；增强的**安全沙箱隔离**，充分利用了 Wasm 天生安全的特性；以及**快速启动时间**和最小的资源占用。Unkernel 能够托管整个用户空间的 Linux 应用程序，提供一个完整的 Linux 环境，且无需 root 权限或复杂的设置。

Unkernel 是 Wasmer 参与的合作成果，旨在使 Linux 工作负载实现普遍可移植，从而改变我们在现代计算环境中部署和与操作系统交互的方式。

---

## 8. Google Antigravity ACP using "custom-agent" consumes 4x quota per token

**原文标题**: Google Antigravity ACP using "custom-agent" consumes 4x quota per token

**原文链接**: [https://github.com/google-antigravity/antigravity-cli/issues/1890](https://github.com/google-antigravity/antigravity-cli/issues/1890)

A bug report details that Google's Antigravity CLI (`agy acp`) version 1.5.17 causes custom agents to consume exactly 4 times the Gemini weekly and 5-hour quota per token compared to version 1.5.16 or the default agent. This issue, labeled #1890, was reproduced on Linux using a minimal custom agent with no tools. The original reporter noted no mention of this change in release notes.

The report includes detailed comparisons showing the significant increase in quota burn rate for custom agents in 1.5.17, while the default agent's consumption remained consistent across versions.

In response, a Google collaborator, yaoshengzhe, stated that this behavior is *intentional*, not a regression. Custom agents (including plugin agents and subagents) are now billed as "custom-agent requests" at a higher rate. They advised users to run `agy acp` without `--agent` and place instructions in `rules` (AGENTS.md/GEMINI.md) or `skills` to use the standard billing rate.

This announcement sparked significant negative feedback from users, who criticized the undocumented change, the lack of warning, and the impact on budgeting. Some users reported their quotas draining rapidly. One user on an Enterprise Plus project did not observe the 4x difference, suggesting the higher rate might be plan-specific. Another user found that loading agent roles via `SKILL.md` (without `--agent`) avoided the increased quota consumption.

---

## 9. Show HN: I made a tiny live replica of SFO

**原文标题**: Show HN: I made a tiny live replica of SFO

**原文链接**: [https://tinysfo.com/](https://tinysfo.com/)

生成摘要时出错

---

## 10. Gmail "Send as" ends January 2027

**原文标题**: Gmail "Send as" ends January 2027

**原文链接**: [https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing)

生成摘要时出错

---

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 2 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 3 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 4 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 5 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 6 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 7 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 8 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 9 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 10 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 11 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 12 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 13 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 14 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 15 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 16 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 17 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 18 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 19 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 20 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 21 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 22 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 23 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 24 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 25 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 26 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 27 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 28 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 29 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 30 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 31 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 32 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 33 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 34 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 35 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 36 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 37 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 38 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 39 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 40 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 41 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 42 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 43 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 44 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 45 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 46 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 47 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 48 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 49 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 50 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 51 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 52 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 53 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 54 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 55 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 56 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 57 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 58 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 59 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 60 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 61 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 62 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 63 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 64 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 65 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 66 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 67 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 68 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 69 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 70 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 71 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 72 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 73 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 74 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 75 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 76 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 77 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 78 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 79 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 80 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 81 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 82 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 83 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 84 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 85 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 86 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 87 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 88 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 89 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 90 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 91 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 92 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 93 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 94 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 95 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 96 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 97 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 98 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 99 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 100 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 101 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 102 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 103 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 104 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 105 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 106 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 107 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 108 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 109 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 110 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 111 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 112 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 113 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 114 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 115 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 116 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 117 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 118 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 119 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 120 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 121 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 122 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 123 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 124 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 125 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 126 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 127 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 128 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 129 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 130 | [2026-07-13](output/hacker_news_summary_2026-07-13.md) |
| 131 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 132 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 133 | [2026-07-12](output/hacker_news_summary_2026-07-12.md) |
| 134 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 135 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 136 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 137 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 138 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 139 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 140 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 141 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 142 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 143 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 144 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 145 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 146 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 147 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 148 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 149 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 150 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 151 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 152 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 153 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 154 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 155 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 156 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 157 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 158 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 159 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 160 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 161 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 162 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 163 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 164 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 165 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 166 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 167 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 168 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 169 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 170 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 171 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 172 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 173 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 174 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 175 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 176 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 177 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 178 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 179 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 180 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 181 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 182 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 183 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 184 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 185 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 186 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 187 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 188 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 189 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 190 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 191 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 192 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 193 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 194 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 195 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 196 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 197 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 198 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 199 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 200 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 201 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 202 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 203 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 204 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 205 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 206 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 207 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 208 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 209 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 210 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 211 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 212 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 213 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 214 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 215 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 216 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 217 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 218 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 219 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 220 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 221 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 222 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 223 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 224 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 225 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 226 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 227 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 228 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 229 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 230 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 231 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 232 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 233 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 234 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 235 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 236 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 237 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 238 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 239 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 240 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 241 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 242 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 243 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 244 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 245 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 246 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 247 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 248 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 249 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 250 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 251 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 252 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 253 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 254 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 255 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 256 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 257 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 258 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 259 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 260 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 261 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 262 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 263 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 264 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 265 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 266 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 267 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 268 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 269 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 270 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 271 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 272 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 273 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 274 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 275 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 276 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 277 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 278 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 279 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 280 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 281 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 282 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 283 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 284 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 285 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 286 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 287 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 288 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 289 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 290 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 291 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 292 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 293 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 294 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 295 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 296 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 297 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 298 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 299 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 300 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 301 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 302 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 303 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 304 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 305 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 306 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 307 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 308 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 309 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 310 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 311 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 312 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 313 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 314 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 315 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 316 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 317 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 318 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 319 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 320 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 321 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 322 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 323 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 324 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 325 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 326 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 327 | [2025-12-28](output/hacker_news_summary_2025-12-28.md) |
| 328 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 329 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 330 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 331 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 332 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 333 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 334 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 335 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 336 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 337 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 338 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 339 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 340 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 341 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 342 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 343 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 344 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 345 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 346 | [2025-12-12](output/hacker_news_summary_2025-12-12.md) |
| 347 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 348 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 349 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 350 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 351 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 352 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 353 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 354 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 355 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 356 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 357 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 358 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 359 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 360 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 361 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 362 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 363 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 364 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 365 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 366 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 367 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 368 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 369 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 370 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 371 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 372 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 373 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 374 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 375 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 376 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 377 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 378 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
