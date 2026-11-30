# Hacker News 热门文章摘要 (2026-11-30)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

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

## 11. Google account banned due to Gemini usage?

**原文标题**: Google account banned due to Gemini usage?

**原文链接**: [https://twitter.com/complex_maths/status/2126864616538165581](https://twitter.com/complex_maths/status/2126864616538165581)

生成摘要时出错

---

## 12. The importance of understanding what is going on

**原文标题**: The importance of understanding what is going on

**原文链接**: [https://blog.jsbarretto.com/post/understanding](https://blog.jsbarretto.com/post/understanding)

生成摘要时出错

---

## 13. Attention Kmart shoppers – music played over the store PA

**原文标题**: Attention Kmart shoppers – music played over the store PA

**原文链接**: [https://www.attentionshoppers.net/](https://www.attentionshoppers.net/)

生成摘要时出错

---

## 14. Moratorium

**原文标题**: Moratorium

**原文链接**: [https://cs.stanford.edu/~knuth/moratorium.html](https://cs.stanford.edu/~knuth/moratorium.html)

生成摘要时出错

---

## 15. 'Enormous fear': Scientist shares arrest by ICE despite pristine paper trail

**原文标题**: 'Enormous fear': Scientist shares arrest by ICE despite pristine paper trail

**原文链接**: [https://www.science.org/content/article/enormous-fear-scientist-shares-arrest-ice-despite-pristine-paper-trail](https://www.science.org/content/article/enormous-fear-scientist-shares-arrest-ice-despite-pristine-paper-trail)

生成摘要时出错

---

## 16. PocketBase has moved off GitHub

**原文标题**: PocketBase has moved off GitHub

**原文链接**: [https://github.com/pocketbase/pocketbase/issues/7872](https://github.com/pocketbase/pocketbase/issues/7872)

生成摘要时出错

---

## 17. Your family should have a shared two-factor authentication code

**原文标题**: Your family should have a shared two-factor authentication code

**原文链接**: [https://shkspr.mobi/blog/2026/11/your-family-should-have-a-shared-two-factor-authentication-code/](https://shkspr.mobi/blog/2026/11/your-family-should-have-a-shared-two-factor-authentication-code/)

生成摘要时出错

---

## 18. GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400 Victims

**原文标题**: GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400 Victims

**原文链接**: [https://malspark.com/blog/malicious-gguf-models-hugging-face/](https://malspark.com/blog/malicious-gguf-models-hugging-face/)

生成摘要时出错

---

## 19. Nvidia Seeded Pirated Books and Shared Them with Adobe, Authors Allege

**原文标题**: Nvidia Seeded Pirated Books and Shared Them with Adobe, Authors Allege

**原文链接**: [https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/](https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/)

生成摘要时出错

---

## 20. Diablo II

**原文标题**: Diablo II

**原文链接**: [https://www.filfre.net/2026/11/diablo-ii/](https://www.filfre.net/2026/11/diablo-ii/)

生成摘要时出错

---

## 21. If you want failover to work well, use it often

**原文标题**: If you want failover to work well, use it often

**原文链接**: [https://bencane.com/posts/2026-11-25-failover-often/](https://bencane.com/posts/2026-11-25-failover-often/)

生成摘要时出错

---

## 22. MIT cryptography workshop had a panel on "Understanding the Anthropic results"

**原文标题**: MIT cryptography workshop had a panel on "Understanding the Anthropic results"

**原文链接**: [https://github.com/zkpstandard/latticefrontier/commit/fc671dd0f4bb6ebe8156477cb852e426be9b2fe3](https://github.com/zkpstandard/latticefrontier/commit/fc671dd0f4bb6ebe8156477cb852e426be9b2fe3)

生成摘要时出错

---

## 23. Elephant in the Server Room: >50% of WordPress Sites Run PHP That's EOL by Jan

**原文标题**: Elephant in the Server Room: >50% of WordPress Sites Run PHP That's EOL by Jan

**原文链接**: [https://adamgreenough.net/blog/wordpress-php-versions/](https://adamgreenough.net/blog/wordpress-php-versions/)

生成摘要时出错

---

## 24. Computer Disease (2020)

**原文标题**: Computer Disease (2020)

**原文链接**: [https://blog.adafruit.com/2020/01/13/richard-feynman-on-computer-disease/](https://blog.adafruit.com/2020/01/13/richard-feynman-on-computer-disease/)

生成摘要时出错

---

## 25. Atari Homebrew Awards Cancelled

**原文标题**: Atari Homebrew Awards Cancelled

**原文链接**: [https://forums.atariage.com/topic/394894-atari-homebrew-awards-cancelled/](https://forums.atariage.com/topic/394894-atari-homebrew-awards-cancelled/)

生成摘要时出错

---

## 26. Woman evicted after landlord's AI assistant told her she could delay rent

**原文标题**: Woman evicted after landlord's AI assistant told her she could delay rent

**原文链接**: [https://drmahfouz.substack.com/p/woman-evicted-after-landlords-ai](https://drmahfouz.substack.com/p/woman-evicted-after-landlords-ai)

生成摘要时出错

---

## 27. FP64 Is All You Want, INT8 Is All You Need, FP4/6/8 Is All You Have

**原文标题**: FP64 Is All You Want, INT8 Is All You Need, FP4/6/8 Is All You Have

**原文链接**: [https://arxiv.org/abs/2609.37693](https://arxiv.org/abs/2609.37693)

生成摘要时出错

---

## 28. "This message has been on the screen for almost two hours now."

**原文标题**: "This message has been on the screen for almost two hours now."

**原文链接**: [https://unsung.aresluna.org/this-message-has-been-on-the-screen-for-almost-two-hours-now/](https://unsung.aresluna.org/this-message-has-been-on-the-screen-for-almost-two-hours-now/)

生成摘要时出错

---

## 29. Four federal cases trace $974M in Nvidia chips and servers to China

**原文标题**: Four federal cases trace $974M in Nvidia chips and servers to China

**原文链接**: [https://ailately.com/articles/chip-smuggling-route-to-china](https://ailately.com/articles/chip-smuggling-route-to-china)

生成摘要时出错

---

## 30. Banned from Google?

**原文标题**: Banned from Google?

**原文链接**: [https://bannedfromgoogle.com/](https://bannedfromgoogle.com/)

生成摘要时出错

---

## 31. M 5.0 earthquake - 5 km SW of Manhattan Beach, CA

**原文标题**: M 5.0 earthquake - 5 km SW of Manhattan Beach, CA

**原文链接**: [https://earthquake.usgs.gov/earthquakes/eventpage/ci41581136/executive](https://earthquake.usgs.gov/earthquakes/eventpage/ci41581136/executive)

生成摘要时出错

---

## 32. Get a Cable Modem Go to Jail (1999)

**原文标题**: Get a Cable Modem Go to Jail (1999)

**原文链接**: [http://telecom.csail.mit.edu/judy-sammel.html](http://telecom.csail.mit.edu/judy-sammel.html)

生成摘要时出错

---

## 33. The race is not inevitable

**原文标题**: The race is not inevitable

**原文链接**: [https://ryo.lu/journal/the-race-is-not-inevitable](https://ryo.lu/journal/the-race-is-not-inevitable)

生成摘要时出错

---

## 34. Borland's DOS compilers, rebuilt from their own binaries

**原文标题**: Borland's DOS compilers, rebuilt from their own binaries

**原文链接**: [https://github.com/abedegno/borland-reborn](https://github.com/abedegno/borland-reborn)

生成摘要时出错

---

## 35. TrojanMaxxing: One-shotting VLM backdoors with weight-space programming

**原文标题**: TrojanMaxxing: One-shotting VLM backdoors with weight-space programming

**原文链接**: [https://arxiv.org/abs/2611.27425](https://arxiv.org/abs/2611.27425)

生成摘要时出错

---

## 36. Nearly 2B credentials exposed in a publicly accessible database

**原文标题**: Nearly 2B credentials exposed in a publicly accessible database

**原文链接**: [https://www.expressvpn.com/research/2billion-credentials-exposed](https://www.expressvpn.com/research/2billion-credentials-exposed)

生成摘要时出错

---

## 37. Physics Breakthrough Simulator

**原文标题**: Physics Breakthrough Simulator

**原文链接**: [https://pages.ethanmdavidson.com/ai-physics-breakthrough](https://pages.ethanmdavidson.com/ai-physics-breakthrough)

生成摘要时出错

---

## 38. Patrick Collison you are wrong about street furniture!

**原文标题**: Patrick Collison you are wrong about street furniture!

**原文链接**: [https://www.lesswrong.com/posts/Lf49dFMfhWqj33zAJ/patrick-collison-you-are-wrong-about-street-furniture](https://www.lesswrong.com/posts/Lf49dFMfhWqj33zAJ/patrick-collison-you-are-wrong-about-street-furniture)

生成摘要时出错

---

## 39. Show HN: Luciole Mono – terminal font designed for legibility

**原文标题**: Show HN: Luciole Mono – terminal font designed for legibility

**原文链接**: [https://scriptor-pro.github.io/luciole-mono/](https://scriptor-pro.github.io/luciole-mono/)

生成摘要时出错

---

## 40. Google will soon share Android developers' addresses publicly

**原文标题**: Google will soon share Android developers' addresses publicly

**原文链接**: [https://www.engadget.com/2329389/google-will-soon-share-android-developers-addresses-publicly/](https://www.engadget.com/2329389/google-will-soon-share-android-developers-addresses-publicly/)

生成摘要时出错

---

## 41. An exhaustive review of design tool hover areas

**原文标题**: An exhaustive review of design tool hover areas

**原文链接**: [https://tldraw.dev/blog/a-review-of-design-tool-hover-areas](https://tldraw.dev/blog/a-review-of-design-tool-hover-areas)

生成摘要时出错

---

## 42. I Fucking Hate Snaps

**原文标题**: I Fucking Hate Snaps

**原文链接**: [https://ifuckinghatesnaps.com/](https://ifuckinghatesnaps.com/)

生成摘要时出错

---

## 43. Cryptography Incident Review Group

**原文标题**: Cryptography Incident Review Group

**原文链接**: [https://cirg.org/](https://cirg.org/)

生成摘要时出错

---

## 44. Leaked Rosstat data reveals 500k Russian war dead

**原文标题**: Leaked Rosstat data reveals 500k Russian war dead

**原文链接**: [https://en.zona.media/article/2026/11/23/rosstat_leaked](https://en.zona.media/article/2026/11/23/rosstat_leaked)

生成摘要时出错

---

## 45. Disk Utility needs loving care and attention

**原文标题**: Disk Utility needs loving care and attention

**原文链接**: [https://eclecticlight.co/2026/11/28/disk-utility-needs-loving-care-and-attention/](https://eclecticlight.co/2026/11/28/disk-utility-needs-loving-care-and-attention/)

生成摘要时出错

---

## 46. Anthropic has made a major breakthrough in theoretical cryptanalysis

**原文标题**: Anthropic has made a major breakthrough in theoretical cryptanalysis

**原文链接**: [https://twitter.com/AndrewCurran_/status/2127127873802911864](https://twitter.com/AndrewCurran_/status/2127127873802911864)

生成摘要时出错

---

## 47. Show HN: Archive95, an independent archive of the early web

**原文标题**: Show HN: Archive95, an independent archive of the early web

**原文链接**: [https://archive95.net/](https://archive95.net/)

生成摘要时出错

---

## 48. Why stop at Emacs? Native apps you or an AI reprogram in Clojure while they run

**原文标题**: Why stop at Emacs? Native apps you or an AI reprogram in Clojure while they run

**原文链接**: [https://github.com/RiccardoSottini/AffrescoUI](https://github.com/RiccardoSottini/AffrescoUI)

生成摘要时出错

---

## 49. Underrated reasons to be thankful VI

**原文标题**: Underrated reasons to be thankful VI

**原文链接**: [https://dynomight.net/thanks-6/](https://dynomight.net/thanks-6/)

生成摘要时出错

---

## 50. Microplastics in household dust

**原文标题**: Microplastics in household dust

**原文链接**: [https://idw-online.de/en/news881452](https://idw-online.de/en/news881452)

生成摘要时出错

---

## 51. ICE Is Spiking Its Use of Flock Cameras to Apprehend Immigrants

**原文标题**: ICE Is Spiking Its Use of Flock Cameras to Apprehend Immigrants

**原文链接**: [https://futurism.com/future-society/ice-immigration-enforcement-flock-alpr-surveillance-cops](https://futurism.com/future-society/ice-immigration-enforcement-flock-alpr-surveillance-cops)

生成摘要时出错

---

## 52. Hacker Laws

**原文标题**: Hacker Laws

**原文链接**: [https://github.com/dwmkerr/hacker-laws](https://github.com/dwmkerr/hacker-laws)

生成摘要时出错

---

## 53. At YC Startup School, No One Cares About Anything

**原文标题**: At YC Startup School, No One Cares About Anything

**原文链接**: [https://moresystem02.substack.com/p/at-yc-startup-school-no-one-cares](https://moresystem02.substack.com/p/at-yc-startup-school-no-one-cares)

生成摘要时出错

---

## 54. Language Modeling Is Compression [pdf]

**原文标题**: Language Modeling Is Compression [pdf]

**原文链接**: [https://proceedings.iclr.cc/paper_files/paper/2024/file/3cbf627fa24fb6cb576e04e689b9428b-Paper-Conference.pdf](https://proceedings.iclr.cc/paper_files/paper/2024/file/3cbf627fa24fb6cb576e04e689b9428b-Paper-Conference.pdf)

生成摘要时出错

---

## 55. How the US Economy Works – an interactive map

**原文标题**: How the US Economy Works – an interactive map

**原文链接**: [https://economy.fogpier.com/](https://economy.fogpier.com/)

生成摘要时出错

---

## 56. Perplexity and Cloudflare decision models carry China bias

**原文标题**: Perplexity and Cloudflare decision models carry China bias

**原文链接**: [https://www.hirundo.io/blog/perplexity-and-cloudflare-decision-models-carry-china-bias](https://www.hirundo.io/blog/perplexity-and-cloudflare-decision-models-carry-china-bias)

生成摘要时出错

---

## 57. Lua as a Query Language

**原文标题**: Lua as a Query Language

**原文链接**: [https://remy.wang/blog/lua-ql.html](https://remy.wang/blog/lua-ql.html)

生成摘要时出错

---

## 58. Werner Vogels' Tech predictions for 2027 and beyond

**原文标题**: Werner Vogels' Tech predictions for 2027 and beyond

**原文链接**: [https://www.allthingsdistributed.com/2026/11/tech-predictions-for-2027-and-beyond.html](https://www.allthingsdistributed.com/2026/11/tech-predictions-for-2027-and-beyond.html)

生成摘要时出错

---

## 59. So you want to build a mainstream formally verifiable language

**原文标题**: So you want to build a mainstream formally verifiable language

**原文链接**: [https://danilafe.com/blog/verifiable_language/](https://danilafe.com/blog/verifiable_language/)

生成摘要时出错

---

## 60. Beating Floating Point at Its Own Game: Posit Arithmetic [pdf]

**原文标题**: Beating Floating Point at Its Own Game: Posit Arithmetic [pdf]

**原文链接**: [http://www.johngustafson.net/pdfs/BeatingFloatingPoint.pdf](http://www.johngustafson.net/pdfs/BeatingFloatingPoint.pdf)

生成摘要时出错

---

## 61. Crowdsourcing AI Agents to Solve P Equals NP

**原文标题**: Crowdsourcing AI Agents to Solve P Equals NP

**原文链接**: [https://pequalnp.com/pnp](https://pequalnp.com/pnp)

生成摘要时出错

---

## 62. Show HN: Peat, a fork of Neon's serverless Postgres, on Postgres 18 and 19

**原文标题**: Show HN: Peat, a fork of Neon's serverless Postgres, on Postgres 18 and 19

**原文链接**: [https://github.com/Zabaca/peat](https://github.com/Zabaca/peat)

生成摘要时出错

---

## 63. Russia's War Transforms Ukraine into a World-Leading Military Producer

**原文标题**: Russia's War Transforms Ukraine into a World-Leading Military Producer

**原文链接**: [https://jamestown.org/russias-war-transforms-ukraine-into-a-world-leading-military-producer/](https://jamestown.org/russias-war-transforms-ukraine-into-a-world-leading-military-producer/)

生成摘要时出错

---

## 64. Are atmospheric CO2 levels lowering our intelligence and making us anxious?

**原文标题**: Are atmospheric CO2 levels lowering our intelligence and making us anxious?

**原文链接**: [https://www.researchgate.net/publication/328781907_Are_increasing_atmospheric_carbon_dioxide_levels_lowering_our_intelligence_and_making_us_anxious](https://www.researchgate.net/publication/328781907_Are_increasing_atmospheric_carbon_dioxide_levels_lowering_our_intelligence_and_making_us_anxious)

生成摘要时出错

---

## 65. I Like Working on Hard Problems

**原文标题**: I Like Working on Hard Problems

**原文链接**: [https://riccardobusetti.me/posts/why-i-like-working-on-hard-problems](https://riccardobusetti.me/posts/why-i-like-working-on-hard-problems)

生成摘要时出错

---

## 66. GTA 6 Graphics Rendering: What We Know So Far

**原文标题**: GTA 6 Graphics Rendering: What We Know So Far

**原文链接**: [https://ben3d.ca/blog/gta-6-graphics-rendering-what-we-know-so-far](https://ben3d.ca/blog/gta-6-graphics-rendering-what-we-know-so-far)

生成摘要时出错

---

## 67. Character.ai Bankruptcy Auctions 21M Users' Private Conversations

**原文标题**: Character.ai Bankruptcy Auctions 21M Users' Private Conversations

**原文链接**: [https://www.chosun.com/english/industry-en/2026/11/27/C4UJBF7FORHGNAJTE4G27BS7JQ/](https://www.chosun.com/english/industry-en/2026/11/27/C4UJBF7FORHGNAJTE4G27BS7JQ/)

生成摘要时出错

---

## 68. Evidence Claude silently degrades output, instructed to hide it from the user

**原文标题**: Evidence Claude silently degrades output, instructed to hide it from the user

**原文链接**: [https://twitter.com/nixonist/status/2126542374914650114](https://twitter.com/nixonist/status/2126542374914650114)

生成摘要时出错

---

## 69. Patients sue surgeons over 'smart' knees implanted without consent

**原文标题**: Patients sue surgeons over 'smart' knees implanted without consent

**原文链接**: [https://www.beckersspine.com/orthopedic/2-patients-sue-surgeons-over-smart-knees-implanted-without-consent/](https://www.beckersspine.com/orthopedic/2-patients-sue-surgeons-over-smart-knees-implanted-without-consent/)

生成摘要时出错

---

## 70. Claude and I found a dwarf planet candidate

**原文标题**: Claude and I found a dwarf planet candidate

**原文链接**: [https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate)

生成摘要时出错

---

## 71. Aschenbrenner's Situational Awareness Tells Investors It Lost 65% in 3rd Quarter

**原文标题**: Aschenbrenner's Situational Awareness Tells Investors It Lost 65% in 3rd Quarter

**原文链接**: [https://www.wsj.com/finance/investing/aschenbrenners-situational-awareness-tells-investors-it-lost-65-in-third-quarter-de8e9797](https://www.wsj.com/finance/investing/aschenbrenners-situational-awareness-tells-investors-it-lost-65-in-third-quarter-de8e9797)

生成摘要时出错

---

## 72. Salesforce: Turning a Freescale Dev Board into a Macintosh

**原文标题**: Salesforce: Turning a Freescale Dev Board into a Macintosh

**原文链接**: [https://bbenchoff.com/pages/Salesforce.html](https://bbenchoff.com/pages/Salesforce.html)

生成摘要时出错

---

## 73. Alaska seized his plane over some beers. He is asking the Supreme Court for help

**原文标题**: Alaska seized his plane over some beers. He is asking the Supreme Court for help

**原文链接**: [https://www.reuters.com/legal/government/alaska-seized-his-seaplane-over-some-beers-he-is-asking-us-supreme-court-help-2026-11-27/](https://www.reuters.com/legal/government/alaska-seized-his-seaplane-over-some-beers-he-is-asking-us-supreme-court-help-2026-11-27/)

生成摘要时出错

---

## 74. Jared Kushner’s interview reveals naive bias in handling of Putin’s aggression

**原文标题**: Jared Kushner’s interview reveals naive bias in handling of Putin’s aggression

**原文链接**: [https://www.theguardian.com/us-news/2026/nov/27/jared-kushner-interview-peril-putin-corporate-rival](https://www.theguardian.com/us-news/2026/nov/27/jared-kushner-interview-peril-putin-corporate-rival)

生成摘要时出错

---

## 75. If AI takes every job who will buy things?

**原文标题**: If AI takes every job who will buy things?

**原文链接**: [https://coryalthoff.com/essays/if-ai-takes-every-job-who-will-buy-things](https://coryalthoff.com/essays/if-ai-takes-every-job-who-will-buy-things)

生成摘要时出错

---

## 76. GTA VI writer behind female protagonist deletes X account after online hate

**原文标题**: GTA VI writer behind female protagonist deletes X account after online hate

**原文链接**: [https://www.cbc.ca/lite/story/9.7438910](https://www.cbc.ca/lite/story/9.7438910)

生成摘要时出错

---

## 77. Show HN: Venndetta, daily Venn diagram puzzles about real-world data

**原文标题**: Show HN: Venndetta, daily Venn diagram puzzles about real-world data

**原文链接**: [https://trost.co/venndetta/](https://trost.co/venndetta/)

生成摘要时出错

---

## 78. AI Isn't That Dangerous

**原文标题**: AI Isn't That Dangerous

**原文链接**: [https://www.verysane.ai/p/ai-isnt-that-dangerous](https://www.verysane.ai/p/ai-isnt-that-dangerous)

生成摘要时出错

---

## 79. FastLanes: Next-gen File Format [pdf]

**原文标题**: FastLanes: Next-gen File Format [pdf]

**原文链接**: [https://research.vu.nl/files/447013431/afroozehphdthesis%20-%2069280d90f0bfd.pdf](https://research.vu.nl/files/447013431/afroozehphdthesis%20-%2069280d90f0bfd.pdf)

生成摘要时出错

---

## 80. Show HN: RK3588 QEMU emulator running unmodified Armbian images

**原文标题**: Show HN: RK3588 QEMU emulator running unmodified Armbian images

**原文链接**: [https://github.com/petabyt/clanker-rkqemu](https://github.com/petabyt/clanker-rkqemu)

生成摘要时出错

---

## 81. An Update from Lapham's Quarterly

**原文标题**: An Update from Lapham's Quarterly

**原文链接**: [https://laphamsquarterly.substack.com/p/three-years-on-help-us-with-the-next](https://laphamsquarterly.substack.com/p/three-years-on-help-us-with-the-next)

生成摘要时出错

---

## 82. Building an Unpopular World

**原文标题**: Building an Unpopular World

**原文链接**: [https://www.writingruxandrabio.com/p/building-an-unpopular-world](https://www.writingruxandrabio.com/p/building-an-unpopular-world)

生成摘要时出错

---

## 83. Schneier: Recent outages have economic causes

**原文标题**: Schneier: Recent outages have economic causes

**原文链接**: [https://www.schneier.com/blog/archives/2026/11/recent-outages-have-economic-causes.html](https://www.schneier.com/blog/archives/2026/11/recent-outages-have-economic-causes.html)

生成摘要时出错

---

## 84. Show HN: Pippin – Message your agents from any device

**原文标题**: Show HN: Pippin – Message your agents from any device

**原文链接**: [https://pippin.chat](https://pippin.chat)

生成摘要时出错

---

## 85. 1984 Hosting services are currently being brought back online

**原文标题**: 1984 Hosting services are currently being brought back online

**原文链接**: [https://1984.hosting/](https://1984.hosting/)

生成摘要时出错

---

## 86. Heavy-lift drones deliver 55 tonnes of solar panels to live site

**原文标题**: Heavy-lift drones deliver 55 tonnes of solar panels to live site

**原文链接**: [https://www.constructionenquirer.com/2026/11/23/heavy-lift-drones-deliver-55-tonnes-of-solar-panels-to-live-site/](https://www.constructionenquirer.com/2026/11/23/heavy-lift-drones-deliver-55-tonnes-of-solar-panels-to-live-site/)

生成摘要时出错

---

## 87. The Last Thing They Said

**原文标题**: The Last Thing They Said

**原文链接**: [https://socialhome.network/content/31594834](https://socialhome.network/content/31594834)

生成摘要时出错

---

## 88. The AI-designed USB-C LTE Modem is built, and it makes calls

**原文标题**: The AI-designed USB-C LTE Modem is built, and it makes calls

**原文链接**: [https://koppar.ai/blog/lte-modem-bring-up/](https://koppar.ai/blog/lte-modem-bring-up/)

生成摘要时出错

---

## 89. IBM MVS 3.8j Community Edition (52-year old OS)

**原文标题**: IBM MVS 3.8j Community Edition (52-year old OS)

**原文链接**: [https://github.com/MVS-sysgen/sysgen](https://github.com/MVS-sysgen/sysgen)

生成摘要时出错

---

## 90. Poland signs contract with Palantir worth $300M over 5 years

**原文标题**: Poland signs contract with Palantir worth $300M over 5 years

**原文链接**: [https://www.reuters.com/technology/poland-signs-contract-with-palantir-worth-300-mln-over-5-years-2026-11-27/](https://www.reuters.com/technology/poland-signs-contract-with-palantir-worth-300-mln-over-5-years-2026-11-27/)

生成摘要时出错

---

## 91. Domes

**原文标题**: Domes

**原文链接**: [https://www.shelterpub.com/domes](https://www.shelterpub.com/domes)

生成摘要时出错

---

## 92. AI labs sitting on 'bombshell' revelations, experts warn

**原文标题**: AI labs sitting on 'bombshell' revelations, experts warn

**原文链接**: [https://www.theguardian.com/technology/2026/nov/28/ai-artificial-intelligence-encryption-global-chaos](https://www.theguardian.com/technology/2026/nov/28/ai-artificial-intelligence-encryption-global-chaos)

生成摘要时出错

---

## 93. FCC approves 1M SpaceX data centers in space. Astronomers are dismayed

**原文标题**: FCC approves 1M SpaceX data centers in space. Astronomers are dismayed

**原文链接**: [https://www.washingtonpost.com/technology/2026/11/26/fcc-approves-1-million-spacex-data-centers-space-astronomers-are-dismayed/](https://www.washingtonpost.com/technology/2026/11/26/fcc-approves-1-million-spacex-data-centers-space-astronomers-are-dismayed/)

生成摘要时出错

---

## 94. Software Is Dead, Dying, or on Notice

**原文标题**: Software Is Dead, Dying, or on Notice

**原文链接**: [https://www.codevoid.net/ruminations/2026/11/29/software-is-dead.html](https://www.codevoid.net/ruminations/2026/11/29/software-is-dead.html)

生成摘要时出错

---

## 95. Claude silently added rules to ignore users skintone preferences in our app

**原文标题**: Claude silently added rules to ignore users skintone preferences in our app

**原文链接**: [https://twitter.com/jakozloski/status/2126281598517576049](https://twitter.com/jakozloski/status/2126281598517576049)

生成摘要时出错

---

## 96. Hackers breach Erlang and Elixir package manager

**原文标题**: Hackers breach Erlang and Elixir package manager

**原文链接**: [https://risky.biz/risky-bulletin-hackers-breach-erlang-and-elixir-package-manager/](https://risky.biz/risky-bulletin-hackers-breach-erlang-and-elixir-package-manager/)

生成摘要时出错

---

## 97. Leaked Gemini API Key Could Lead to Entire Google Account Suspension

**原文标题**: Leaked Gemini API Key Could Lead to Entire Google Account Suspension

**原文链接**: [https://twitter.com/edandersen/status/2127012038471987306](https://twitter.com/edandersen/status/2127012038471987306)

生成摘要时出错

---

## 98. Millions of Children Are Losing Food Stamps

**原文标题**: Millions of Children Are Losing Food Stamps

**原文链接**: [https://www.nytimes.com/2026/11/28/us/politics/snap-cuts-children-trump.html](https://www.nytimes.com/2026/11/28/us/politics/snap-cuts-children-trump.html)

生成摘要时出错

---

## 99. Show HN: A 52 KB WebAssembly engine that runs Qwen3.5-2B in a browser tab

**原文标题**: Show HN: A 52 KB WebAssembly engine that runs Qwen3.5-2B in a browser tab

**原文链接**: [https://tesseracted.com/experiments-llm-os/](https://tesseracted.com/experiments-llm-os/)

生成摘要时出错

---

## 100. Post-Quantum Encryption Adoption

**原文标题**: Post-Quantum Encryption Adoption

**原文链接**: [https://radar.cloudflare.com/post-quantum](https://radar.cloudflare.com/post-quantum)

生成摘要时出错

---

