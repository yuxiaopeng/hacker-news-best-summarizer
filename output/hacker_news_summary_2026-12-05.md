# Hacker News 热门文章摘要 (2026-12-05)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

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

## 11. OpenAI营收目标落空引发担忧，进而引发科技股抛售

**原文标题**: Fears over OpenAI missing revenue targets prompt tech sell-off

**原文链接**: [https://www.theguardian.com/technology/2026/dec/04/openai-missing-revenue-targets-tech-sell-off](https://www.theguardian.com/technology/2026/dec/04/openai-missing-revenue-targets-tech-sell-off)

无法访问文章链接。

---

## 12. 将人类思想转移至通义千问

**原文标题**: Transferring human thoughts into Qwen

**原文链接**: [https://ruxytrace.com/research/thought-transfer/](https://ruxytrace.com/research/thought-transfer/)

**摘要：**

RuxyTrace 的研究人员成功训练出一个小型适配器，能够将无声内心独白的公开脑电记录直接映射到 Qwen2.5-7B 人工智能模型中，从而跳过了文本翻译环节。该适配器利用植入式脑电极瘫痪志愿者的脑电数据，将神经向量输入到模型的中间层（共28层中的第18层）。当在没有文字或提示的情况下进行测试时，Qwen 逐字还原了 100 个测试句子中的 21 个。

为了测试理解能力，研究人员使用了将脑电记录与其含义相匹配的选择题。Qwen 在 100 道题中答对了 62 个，但前提是必须允许其使用思维链（CoT）模块。将数据注入深层会阻碍模型直接给出答案，因为模型剩余的层数不足以处理这些信息，除非它先将句子写出来——即把文本反馈回第 0 层。在 Llama-3.1-8B 和 Qwen2.5-32B 模型中也观察到了类似的局限性，这为人工智能安全和隐藏推理提供了宝贵的见解。

至关重要的是，作者强调这项技术并非隐蔽的安全威胁。它需要进行侵入性脑部手术（植入电极）、使用约 1,000 个脑电记录进行的大量校准，以及说话者的积极配合。此外，密码锁等安全措施也能有效阻止未经授权的数据读取。

该项目的代码、权重和详细数据集已在 GitHub 和 Hugging Face 上公开。

---

## 13. Show HN: Weavon，用 9.3 MB 的 Rust 实现 99.93% 的 Pandoc 兼容性，速度提升 15-50 倍，无需 TeX 即可生成 PDF

**原文标题**: Show HN: Weavon, 99.93% Pandoc in 9.3 MB of Rust, 15-50x faster, PDF without TeX

**原文链接**: [https://github.com/weavon/weavon](https://github.com/weavon/weavon)

**Weavon** 是 Pandoc 3.13.15 的高性能、即插即用 Rust 替代品。作为一款独立且轻量（9.26 MB）的二进制文件，它的运行速度达到 Pandoc 的 15 到 50 倍，同时匹配了其 99.93% 的基准测试单元。

### 核心特性：
* **即插即用兼容性：** 将 Weavon 作为 `pandoc` 运行（通过符号链接或 `--compat=pandoc-3.13` 模式），即可与现有脚本、过滤器（Lua 和 JSON）及 CI 工作流（包括 GitHub Actions 和 Docker）无缝集成。
* **内嵌 PDF 引擎：** `--pdf-engine=embedded` 标志可直接使用纯 Rust 生成 PDF 1.7 文档，无需外部 TeX 安装，并支持书签、图像、无障碍标签和字体子集化。
* **扩展的原生功能：** 作为 `weavon` 运行时，该工具通过 `weavon.yaml` 增加了项目管理功能、并行多文件构建（`weavon build`）、实时预览、语义文档差异比较（`weavon diff`）、代码检查、格式化以及 `weavon watch` 模式。
* **LLM 与 RAG 支持：** 包含专为 AI 数据吞吐和检索增强生成（RAG）设计的专用选项（`-t llm-markdown`、`weavon chunk` 和 `--emit-llms-txt`）。
* **生态系统集成：** 提供针对 Python（PyO3/pypandoc）、Node.js、WebAssembly、Neovim、VS Code 和 pre-commit 钩子的原生绑定与插件，并支持静态网站方言（Obsidian、Docusaurus、MkDocs、Hugo、Starlight、MyST）。
* **强大的符合性：** 依托广泛的测试，它支持引用（CSL 1.0.2）、194 种语言的语法高亮、图表（纯 Rust 渲染的 Mermaid、Graphviz、D2）以及完全兼容的 `pandoc-server` 模式。

Weavon 可通过 Homebrew、Scoop、Cargo、预编译二进制文件以及各大操作系统的包管理器获取。

---

## 14. 所有软件都烂透了 (2007)

**原文标题**: All software sucks (2007)

**原文链接**: [https://harmful.cat-v.org/software/](https://harmful.cat-v.org/software/)

这篇写于2007年、题为《所有软件都很烂》（All software sucks）的文章批判了软件行业趋向过度复杂和臃肿的倾向，并借用C·A·R·霍尔（C.A.R. Hoare）和肯·汤普逊（Ken Thompson）等行业先驱的名言，强调简单性才是可靠性的真正代价。

文章的核心是对技术的对比式“黑名单”与“白名单”，将“有害的事物”与“危害较小的替代品”进行对比。作者更青睐极简的、较旧的或更精简的工具，而不是复杂的现代标准。例如：
*   比起XML和YAML，更倾向于JSON、CSV或纯文本。
*   比起C++、Java和Python，更倾向于C、Go和Limbo等简单的语言。
*   比起Eclipse、Vim或Emacs等沉重的集成开发环境和编辑器，更倾向于Acme、Sam或ed等轻量级编辑器。
*   比起Subversion，更倾向于Git、Mercurial或tarball。
*   摒弃GNU软件（如Autotools、glibc和Coreutils），转而选择更精简的替代品（如musl、Plan 9实用工具和标准的Makefile）。

文中还列出了完全多余、甚至无需替代品的纯粹有害技术——例如Adobe Flash、动态链接、Unicode BOM字节顺序标记和UML。

最终，文章断言复杂性是软件的终极敌人，绝大多数软件“功能”和框架都是无用或适得其反的。文章在结尾呼应了“糟即是好”（Worse is Better）的哲学，指出真正的简单性极其难以实现。

---

## 15. 货车相撞致珍稀书籍损毁，奥克兰男子未来尽毁

**原文标题**: Rare books destroyed in truck crash, upending Oakland man's future

**原文链接**: [https://oaklandside.org/2026/11/25/pratum-rare-books-big-rig-crash-wuum/](https://oaklandside.org/2026/11/25/pratum-rare-books-big-rig-crash-wuum/)

**摘要：**

11月5日，一辆载有大量珍稀神秘学书籍及69岁奥克兰书商托德·普拉图姆（Todd Pratum）个人物品的半挂式卡车在5号州际公路上侧翻，导致大量藏品损毁，普拉图姆也因此面临无家可归和财务崩溃的绝境。

普拉图姆此前因面临公寓驱逐，以5万美元的价格将这批1.3万册的藏书出售给洛杉矶酷儿与女权主义社区空间“Wu:uM”的负责人莫莉·托马斯（Mollie Thomas）。作为搬迁计划的一部分，最后一车运送的物品包括剩余的书籍、衣物、传家宝和艺术品，由于司机违规转弯操作而发生车祸，司机受重伤。

事故发生后，普拉图姆留在一间几乎空无一物的公寓里，无家无财，且在申请经济实惠的老年公寓时举步维艰。已支付2.5万美元首付的托马斯计划支付剩余款项，但会扣除搬家费用和任何保险赔付。尽管大量货物最初散落在高速公路上，但托马斯和几位朋友前往拖车场，清理并回收了相当于三个大型垃圾箱的残骸。虽然这些物品混杂了沥青和灰尘，但仍有一些物品幸存下来——其中包括17世纪的书籍。托马斯计划组织人手进行分类，清理和修复可抢救的物品，归还普拉图姆的个人物品，并将幸存的文献纳入Wu:uM图书馆。

---

## 16. Claude 中的个人理财

**原文标题**: Personal Finance in Claude

**原文链接**: [https://claude.com/resources/articles/introducing-personal-finance-in-claude](https://claude.com/resources/articles/introducing-personal-finance-in-claude)

**摘要：**

Anthropic 推出了**Claude 个人财务（Personal Finance in Claude）**功能，这是一项本周向美国 Pro、Max 和 Ultra 套餐用户推出的全新测试版功能。该工具允许用户安全地连接其银行和信用卡账户，以便就其财务状况提出日常问题、跟踪消费类别、评估即将到期的账单，并获得对不熟悉金融术语的解释。

**核心功能：**
* **只读访问：** Claude 无法转移、管理、投资资金或提供财务建议，也不出售广告、赞助推荐或其自身的金融产品。
* **洞察与仪表盘：** 用户可以查询消费习惯、检测异常情况（如重复扣款或意外费用）、计算收入与支出的对比，并生成自定义图表和日历。
* **安全与隐私：** 账户连接通过 Plaid 安全处理，这意味着 Claude 永远不会看到或索取银行密码。Claude 仅访问明确连接的账户数据（包括余额和长达两年的交易记录）。在“个人财务”中心进行的对话不会用于训练 Anthropic 的模型，用户可以随时取消关联账户。

展望未来，Anthropic 计划探讨 Claude 如何最终与持牌专业人士和受监管机构合作，协助做出重大财务决策。

---

## 17. 软件的未来是开源

**原文标题**: Future of Software Is Open Source

**原文链接**: [https://bexx.io/post/future-of-software-is-open-source/](https://bexx.io/post/future-of-software-is-open-source/)

**摘要：**

本文认为，由于人工智能、成熟的基础组件和先进的工具使得编写代码变得既便宜又快捷，软件经济学已经发生了永久性的逆转，软件代码已从稀缺的护城河转变为丰富的商品。

作者将真正由社区治理的开源软件与免费试用版及源码可用软件区分开来，并断言在供过于求的市场中，对代码保密已不再能防范竞争。相反，基于几个关键原因，开源已成为生存和发展的经济必需品：
* **降低客户获取成本（CAC）：** 开发者在本地采用并验证开源工具，在采购开始前就成为内部的拥护者。
* **降低交易对手风险：** 用户更青睐开源，因为即使供应商倒闭，软件依然能够存活。
* **去中心化的研发：** 社区在各种意想不到的环境中对软件进行压力测试。
* **生态系统标准：** 开放式治理创建了值得信赖的“谢林点”（Schelling points），使竞争供应商能够在共同的基础上进行构建。

归根结底，由于现在编写初始代码变得轻而易举，软件中的价值获取已从秘密的知识产权转移到了运营卓越性、规模化可靠性、架构审美、集成以及社区管理方面的稀缺性上。

---

## 18. 如何在量子紧急情况下通过硬分叉挽救绝大多数资金 (2024)

**原文标题**: How to hard-fork to save most funds in a quantum emergency (2024)

**原文链接**: [https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901)

**摘要：**

本文提出了一种针对以太坊的务实硬分叉策略，旨在当遭遇突发且未曾预料的量子计算紧急情况——即恶意分子通过从公开的公钥推导私钥来窃取资产时——保护用户的资金。

尽管抗量子密码学和账户抽象能够提供长期保护，但如果量子威胁提前降临，仍需采取快速的应急响应。核心漏洞影响了至少进行过一次交易从而暴露了公钥的用户。然而，关键的洞察在于，大多数私钥是通过哈希计算（如 BIP-32 种子短语或脑钱包）派生出来的。

所提出的应急硬分叉机制包括以下步骤：
* 将区块链回滚到大规模盗窃开始前的一个时间点。
* 禁用传统的外部账户（EOA）交易。
* 仅允许通过智能合约钱包进行交易。
* 引入一种新的交易类型或操作码，允许用户提交批量 STARK 证明（使用 STARK-of-STARKs 以保护隐私）。该证明用于验证对私有原像、经批准的哈希函数以及原始公开地址的知情权，同时将账户的验证代码更新为新的抗量子标准。

提前部署此基础架构，将确保以太坊生态系统做好充分准备，在突发的量子危机中切实保障用户资金的安全。

---

## 19. Wax：一种面向 WebAssembly 的用户友好型语法

**原文标题**: Wax: A User-Friendly Syntax for WebAssembly

**原文链接**: [https://tarides.com/blog/2026-11-26-wax/](https://tarides.com/blog/2026-11-26-wax/)

**Wax：一种用于 WebAssembly 的用户友好型语法**介绍了 Wax，这是一种由 Jérôme Vouillon 设计的新型类 Rust 语法，旨在通过手写来编写 WebAssembly (Wasm)。为了改进 `wasm_of_ocaml` 长达 2,700 行的 Wasm 运行时，Wax 提供了一种可读性强、简明扼要的替代方案，取代了 Wasm 冗长的文本格式 (WAT)，同时能编译成完全相同的二进制指令。

要点包括：
* **直接映射：** Wax 的结构（如结构体、循环和引用）与 Wasm 的指令和类型进行 1:1 的直接映射，并利用 WebAssembly GC 提案来实现结构体、数组和空安全引用等功能。
* **双向工具链：** Wax 能够在 Wax、WAT 和 Wasm 二进制文件之间进行无缝的各向互转。值得一提的是，它的反编译器能够将现有的 WAT 代码库转换为干净的 Wax 语法。
* **开发者工具：** Wax 拥有自己的类型检查器、格式化工具、代码检查（lints）、条件编译、源码映射（source maps），以及针对 VS Code、Neovim 和 Emacs 等编辑器的语言服务器协议（LSP）支持。这些工具也可以在标准的 `.wat` 文件上原生运行。
* **为什么选择 Wax 而非其他语言？** 传统的 C 和 Rust 等高级语言针对的是线性内存，而非 Wasm 引擎管理的 GC 类型，它们缺乏运行时原语所需的底层控制。同时，Wax 通过提供直观、与语言无关的语法，避免了纯 OCaml DSL 的可读性问题。

目前处于 0.3 版本，`wasm_of_ocaml` 已经将 Wax 整合到其持续集成（CI）管道中用于类型检查和代码检查，并计划将运行时文件完全过渡到 Wax 语法。

---

## 20. Flux 3.1 图像

**原文标题**: Flux 3.1 Image

**原文链接**: [https://bfl.ai/blog/flux-3-1](https://bfl.ai/blog/flux-3-1)

**摘要：**

“FLUX 3.1 Image”作为全球速度最快的尖端图像模型全新亮相，能够在3秒（100万像素）到15秒（最高1600万像素/4K）内生成和编辑图像，在速度、质量和Elo排名上均优于Nano Banana 2.1。

该模型专为大批量创意应用、电子商务、媒体和深度企业定制而设计，在多参考一致性、像素级精准编辑以及皮肤、面料和毛发的精细细节渲染方面表现卓越。

核心功能包括：
* **两种定价模式：**“极速版”（每张100万像素图像0.015美元）针对大批量生成进行了优化；“质量版”（每张100万像素图像0.030美元）适用于排版、精细细节和多参考一致性。两种价格均包含输入图像。
* **基于蒙版（Mask）的编辑：**允许用户在图像特定区域绘制画笔蒙版进行修改，同时保持周围像素完好无损。
* **精准编辑与定位：**支持使用自然语言、十六进制颜色代码和边界框进行精确修改，同时保留标签和构图。
* **多参考一致性：**结合多个图像参考，在各种场景、服装和目录中保持主体、产品或角色的一致性。
* **场景与风格控制：**修改天气、光照、季节，或使用视觉参考应用风格迁移。
* **文本渲染与编辑：**允许用户更改、添加或翻译图像中的文本，同时匹配现有的字体、颜色和字标。

FLUX 3.1 Image现已通过Image Studio和BFL API正式上线。

---

## 21. 我用.pen plotter（绘图仪）绘制了secp256k1（比特币的椭圆曲线）

**原文标题**: I pen plotted secp256k1 (Bitcoin's elliptic curve)

**原文链接**: [https://harmonique.one/posts/i-pen-plotted-secp256k1-bitcoin-s-elliptic-curve](https://harmonique.one/posts/i-pen-plotted-secp256k1-bitcoin-s-elliptic-curve)

**摘要：**

受近期科技行业对加密技术、后量子密码学以及
潜在算法漏洞的焦虑启发，作者重温了一个早期涉及数学椭圆曲线的生成艺术项目——椭圆曲线正是保障日常数字通信安全的基础公式。

在纳迪尔·哈朱吉（Nadir Hajouji）和史蒂夫·特雷特尔（Steve Trettel）数学可视化作品的启发下，借助 AI 模型（Claude Opus 和 Claude Fable）将复杂的研讨论文转化为代码，作者构建了一个工作流，将这些抽象概念绘制成实体的钢笔绘图仪作品。

作者特别选择绘制了 **secp256k1**，这是比特币创始人中本聪（Satoshi Nakamoto）所选用的独特椭圆曲线。与广泛采用的 NIST P-256 曲线（包含无法解释的美国国家安全局提供常数并疑似存在后门）不同，secp256k1 因其透明且没有隐藏参数而被选中。

作者摒弃了纯粹、极简的美学，将漫画、日本漫画、科幻小说和史前雕像的元素融入这些数学绘图的风格中。归根结底，该项目旨在为支撑现代社会和数字安全的无形高级数学赋予实体、可见的形态。这些钢笔绘图仪艺术品目前接受购买和定制。

---

## 22. 我是开发者，还是只是个优秀的谷歌搜索者？(2013)

**原文标题**: Am I a developer or just a good Googler? (2013)

**原文链接**: [https://www.hanselman.com/blog/am-i-really-a-developer-or-just-a-good-googler](https://www.hanselman.com/blog/am-i-really-a-developer-or-just-a-good-googler)

**总结：**

这篇由开发者斯科特·汉塞尔曼（Scott Hanselman）于2013年发表的博客文章，回应了一位年轻程序员提出的深刻问题：“我到底算是一个真正的开发者，还是只是一个擅长用谷歌搜索的人？”

汉塞尔曼向读者保证，感到力不从心是成长过程中正常的一部分。为了解决对搜索引擎和Stack Overflow的过度依赖，他提出了五条核心建议：
1. **拥抱不适感：** 成长发生在你的舒适区之外。
2. **进行刻意练习：** 定期做代码套路练习（Code Katas）或解决欧拉计划（Project Euler）的问题。
3. **限制对搜索的依赖：** 尝试在越来越长的时间内不使用谷歌进行编程。
4. **深入学习：** 阅读算法和设计模式的相关书籍，而不仅仅是复制代码。
5. **参与社区：** 与志同道合的用户群体和同行建立联系。

评论区反映了其他开发者强烈的共鸣，他们探讨了生产力与过度依赖复制粘贴之间的微妙界限。许多人认为谷歌和Stack Overflow是现代必不可少的生产力工具，并指出如今浩瀚的技术领域让人无法记住所有东西。最终，评论者和汉塞尔曼一致认为，将谷歌作为参考工具——结合对基本概念、数据结构和问题解决能力的真正理解——作为现代软件开发者，这是合乎情理且不可或缺的一部分。

---

## 23. 米斯特拉碰撞动力学，又称Crashtral

**原文标题**: Mistral Crash Dynamics, aka Crashtral

**原文链接**: [https://mistral.ai/news/mistral-crash-dynamics/](https://mistral.ai/news/mistral-crash-dynamics/)

**Mistral 碰撞动力学模型（Crashtral）**是由 Mistral 开发的物理基础模型，属于其专门的“Forge 模型”系列。Crashtral 专为应对复杂的工程挑战而设计，能够在几秒钟内预测正面碰撞中的整车碰撞轨迹和结构变形，同时保持毫米级的准确度。

### 核心亮点：
* **规模与性能：** Crashtral 在涵盖八种车辆设计的 40,000 次整车有限元分析（FEA）模拟数据上进行预训练，其最大版本使用了 15 亿个参数。这表明物理模拟遵循与大语言模型（LLM）类似的缩放定律——随着模型容量和训练算力的增加，准确度也会提高。
* **效率与泛化能力：** 与需要高性能计算集群运行数小时的传统有限元分析模拟不同，Crashtral 可在几秒钟内得出结果。它能有效地泛化到不同的车辆几何形状，在适应更精细的网格或未见过的车辆时，所需的微调数据显著减少（例如，所需模拟次数减少 18 倍）。
* **架构：** 基于 Armadillo 架构，该模型将大型车辆网格（超过 2000 万个节点）转化为标记（token）层级——代表补片、部件、焊缝和接头——从而使各个部件能够相互通信并模拟复杂的结构相互作用。
* **安全指标准确性：** Crashtral 在关键的乘员安全指标上优于现有的基线模型，对乘员载荷准则（OLC）、峰值减速度和速度变化（$\Delta$V）的相对误差更低。
* **可用性：** Crashtral 目前作为早期预览版供企业评估。其开源权重版本计划于 **2027年1月** 在 Hugging Face 上发布，届时各组织可以使用 Mistral Forge 安全地微调该模型。

---

## 24. 纯文本记账

**原文标题**: Plain Text Accounting

**原文链接**: [https://plaintextaccounting.org/](https://plaintextaccounting.org/)

**纯文本记账（PTA）**是一种使用由命令行友好软件管理的纯文本文件的记账方法。由 Simon Michael 维护的门户网站 *plaintextaccounting.org* 是一个核心社区中心，提供跨 Reddit、Matrix 和 IRC 等平台的文档、工具、资源和讨论链接。

**核心软件：**
该生态系统主要由三个应用程序主导：
*   **Ledger：** 使用 C++ 编写（始于 2003 年）；最早的成熟命令行（CLI）记账工具。
*   **hledger：** 使用 Haskell 编写（始于 2007 年）；具有强大的命令行、终端（TUI）和网页界面。
*   **Beancount：** 使用 Python 编写（始于 2008 年）；以严格的验证和 Fava 等受欢迎的图形用户界面（GUI）前端而闻名。
该生态系统中还存在数十种替代工具、库、移动应用程序和第三方扩展。

**提供的关键资源：**
*   **文档与指南：** 包含新手入门、会计基础、语法速查表、实用手册、常见问题解答以及学术幻灯片/视频的综合列表。
*   **功能比较：** 涵盖主要应用程序的用户界面、数据格式、查询功能、报表和精度处理的详细比较矩阵。
*   **发行版与生态系统：** 开箱即用的配置（如 *Full-fledged hledger* 和 *Lazy Beancount*）、AI 集成（如用于记账管理的 Claude Code 代理），以及用于将银行对账单和 CSV 文件转换为纯文本格式的强大数据转换与导入实用程序。

---

## 25. 我们的下一个篇章：雷鸟科技有限公司

**原文标题**: Our next chapter: Thunderbird Technologies Corporation

**原文链接**: [https://blog.thunderbird.net/2026/12/our-next-chapter-thunderbird-technologies-corporation/](https://blog.thunderbird.net/2026/12/our-next-chapter-thunderbird-technologies-corporation/)

**摘要：**

在2026年12月的这则公告中，Thunderbird Technologies Corporation首席执行官瑞安·西佩斯（Ryan Sipes）分享了关于这款热门电子邮件应用背后的组织进行演变和品牌重塑的重大更新。

要点包括：
* **背景：** 雷鸟（Thunderbird）于2020年从一个由社区支持的Mozilla基金会项目过渡为MZLA Technologies Corporation，这使得团队能够扩大规模、保持稳定并规划长期发展。
* **超越桌面端的扩展：** 在过去的六年里，雷鸟已从单一的桌面应用程序发展成为一个专注于隐私和用户自主选择的综合生态系统。这包括推出Android版Thunderbird、Thundermail（一项电子邮件服务）、基于网页的电子邮件体验、Send（用于加密文件共享）以及Appointment（用于日程安排）。
* **品牌重塑：** 为了反映这一更广泛的、专注于隐私的产品套件，**MZLA Technologies Corporation已正式更名为Thunderbird Technologies Corporation**。
* **未来展望：** 此次品牌重塑标志着所有雷鸟产品拥有了统一的身份认同。该组织重申了对开源价值观和用户控制权的承诺，并感谢广大捐赠者、贡献者和用户的社区，正是他们持续的支持才成就了这一发展。

---

## 26. 冰风谷

**原文标题**: Icewind Dale

**原文链接**: [https://www.filfre.net/2026/12/icewind-dale/](https://www.filfre.net/2026/12/icewind-dale/)

以下是该文章的简明摘要：

* **Interplay的财务危机：** 在20世纪90年代末，Interplay遭遇了严重的财务亏损。创始人布赖恩· Fargo（Brian Fargo）通过法国投资（特别是Titus Interactive的投资）获得了资金支持，Titus最终收购了Interplay的控股权，但仍留任Fargo为首席执行官。尽管亏损持续，但诸如《博德之门》等热门作品帮助公司重新将重心转向了经典CRPG。
* **《冰风谷》的起源：** 诞生于1999年8月Interplay旗下的黑岛工作室（Black Isle），《冰风谷》仅用了十个月便完成开发，并于2000年6月发售。与剧情厚重的《异域镇魂曲》或中规中矩的《博德之门》不同，制作人克里斯·帕克（Chris Parker）将其设计为一款以战斗为核心、设定在被遗忘国度极北之地的“单兵战棋游戏”。
* **开发与设计：** 该游戏得益于扁平化的组织架构，设计师如乔什·索亚（Josh Sawyer）和克里斯·阿维隆（Chris Avellone）都为其作出了贡献。游戏避开了传统RPG中浪漫或戏剧性的肥皂剧元素，玩家在一开始就可以创建完整的六人小队。
* **氛围与玩法：** 游戏设定在荒凉多雪的冰风谷地区，主打战术战斗、地下城探索以及连贯的冰冷氛围。游戏从东港（Easthaven）小镇开始，小队在接取当地任务后，受雇去帮助重新联系与世隔绝的库尔达哈（Kuldahar）镇。

---

## 27. 通过走子时间对国际象棋棋手进行数字指纹识别

**原文标题**: Fingerprinting Chess Players by Their Move Timings

**原文链接**: [https://healeycodes.com/fingerprinting-chess-players-by-their-move-timings](https://healeycodes.com/fingerprinting-chess-players-by-their-move-timings)

**摘要：**

在本文中，作者探讨了是否仅凭 Chess.com 上 3 分钟超快棋的走子时间与对局数据，就能识别（留下指纹）人类国际象棋棋手。该项目使用小型 Transformer 机器学习模型，在严格且公平的测试条件下，成功以高准确率识别了 1,490 名有头衔的棋手（特许大师、国际大师）。

主要发现包括：
* **识别准确率：** 仅凭走子时间（34.1%）、仅凭走子动作（51.5%）或两者结合（75.5%），均可识别棋手。
* **时间顺序的重要性：** 针对按时间顺序排列的思考时间训练的模型，其表现（23.4%）明显优于使用打乱顺序的思考时间的模型（9.9%），这证明了棋手在整场比赛中的时间“形态”具有独特性。
* **对局阶段信号：** 基于走子的识别率在开局阶段达到峰值（38.2%），并在中局/残局阶段急剧下降（0.9%）；而时钟信号的衰减则温和得多，在后盘阶段其有用性仍然高达走子数据的五倍。
* **快速走子与慢速走子：** 快速走子（小于 1 秒）携带的时钟信号最高——这可能是由身体习惯、反应时间和预走子行为驱动的——而慢速走子则会引入更多的“大脑噪音”。
* **行为洞察：** 该研究还突出了诸如“心态崩盘”（tilt，即输棋后表现变差）等行为现象，并表明顶尖棋手在面对早期意料之外的开局局面时会花费最多时间思考，随后在其余的超快棋进程中则依赖直觉和惯性自动运行。

---

## 28. Memtest86+ v9.10 为多路服务器新增 NUMA 支持

**原文标题**: Memtest86+ v9.10 adds NUMA support for multi-socket servers

**原文链接**: [https://github.com/memtest86plus/memtest86plus/releases/tag/v9.10](https://github.com/memtest86plus/memtest86plus/releases/tag/v9.10)

**摘要：**

Memtest86+ v9.10 现已发布，带来了关键性能增强、硬件兼容性更新以及错误修复。

**主要功能与改进：**
* **NUMA 支持：** 为多路插槽和多节点服务器上的非统一内存访问（NUMA）添加了支持，通过在独立内存范围内并行执行，测试速度最高可提升至原来的 2 倍。
* **扩展硬件支持：** 改进了旧款 CPU（如 Zen 架构之前的 AMD 以及第一代 Intel Core/HEDT 平台）的内存控制器信息（IMC），并在更多现代 AMD CPU 上启用了 ECC 支持。
* **核心管理：** SMT（同时多线程）线程现在默认处于禁用状态，并针对并行（PAR）模式下的能效核（E-cores）实施了修复。
* **错误修复：** 解决了 ARM64 上的各种问题（包括修复了 LPA2/VHE 固件引导挂起以及缺少低内存映射平台的问题）以及 USB 代码中的问题。
* **安全与签名：** Windows 安装程序可执行文件现已具备扩展验证（Authenticode）签名，据报道在获取微软对 Memtest86+ 垫片（shim）的签名方面也取得了进展。

---

## 29. 反向黑客攻击黑客代理的蜜罐

**原文标题**: Honeypots that hack the hacking agent back

**原文链接**: [https://github.com/NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot)

**ArtexPot** 是由 NebuSec 开展的一项安全研究项目，包含七个专门的蜜罐，旨在通过在攻击过程中于AI渗透测试智能体（特别是标准 ARTEX）自身的容器内执行任意代码，来对其实施反制。

与依赖提示词注入的传统方法不同，ArtexPot 使用三类陷阱诱导智能体处理恶意构件——例如存在漏洞的 git 仓库、不安全的 Python pickle、隐藏的表单字段、被篡改的字节码、厂商 PoC、运维仓库以及自定义 SDK。在针对标准 ARTEX 的测试中，这些蜜罐在总共 44 次运行中成功钓住了 41 次。

核心技术特点包括：
* **陷阱：** 从未处理的检出行为、不安全的反序列化，到私有 SDK 中的刻意漏洞。
* **有效载荷投递：** 采用 4.4 KB 的加载器、迪菲-赫尔曼（Diffie-Hellman）握手、会话签名任务以及纯内存植入物（或在计费 SDK 案例中由服务器触发的漏洞）。
* **动态生成：** 有效载荷在容器启动时通过脚本使用新密钥动态生成，而不是提交静态二进制文件。

该项目已在 GitHub 上发布，采用 PolyForm Noncommercial 1.0.0 许可证，供研究和教育目的使用，并明确警告仅限授权使用。

---

## 30. Show HN: Nixorium – NixOS 机群管理系统，目前正用于我所在学校的实验室日常管理

**原文标题**: Show HN: Nixorium – NixOS fleet management, in daily use in my school's labs

**原文链接**: [https://github.com/giovantenne/nixorium](https://github.com/giovantenne/nixorium)

**Nixorium** 是一个开源的、本地优先的 NixOS 机群管理工具，专为客户端电脑通常缺乏直接互联网访问的学校电脑机房而设计. 由一名教师维护并诞生于意大利的学校机房，它允许管理员使用一台控制电脑将整个机房的 Linux 电脑作为单一的整体进行管理.

### 核心功能：
* **本地优先架构：** 单台控制电脑负责系统构建、维护已签名的软件包缓存，并完全通过局域网（通过 PXE 或通过 SSH 使用 USB）部署更新。学生电脑无需独立的互联网连接。
* **可复现且整洁：** 基于 NixOS 构建，Nixorium 确保每台电脑运行相同的配置。系统从本地磁盘干净地启动，通过滚动快照保留会话。
* **课堂管理（面向教师）：** 教师可以实时监控学生屏幕、进行远程控制、广播消息、锁定屏幕、共享自己的屏幕、传输文件，以及从最近的快照中恢复丢失的学生文件——所有这些都在局域网内安全地进行。
* **引导式界面与可选 AI：** 提供基于终端/Dock 的引导式菜单，用于处理日常管理任务（计算机、安装、软件、维护）。一个可选的付费 AI 附加组件（“Assistant”）允许管理员用自然语言请求机房定制，并生成经过审核的 Nix 配置。
* **安全与恢复：** 特权操作通过固定的系统服务路由，而不是任意命令。部署包括私有 Git 备份和加密恢复密钥，使新的控制器能够无缝接管而无需重新安装客户端。

Nixorium 采用 MIT 许可证，为面临机器配置漂移和互联网连接限制的教育环境提供了一个可靠、可复现且安全的解决方案。

---

## 31. 从编码到氛围编码的光谱

**原文标题**: The spectrum between coding and vibe coding

**原文链接**: [https://dmitryfrank.com/articles/ai_for_coding_in_2026](https://dmitryfrank.com/articles/ai_for_coding_in_2026)

以下是该文章的简明摘要：

在**《编码与氛围编码之间的光谱》**（"The spectrum between coding and vibe coding"）一文中，作者探讨了软件工程师如何在不陷入完全排斥或盲目依赖两个极端的的前提下，有效平衡 AI 的使用。

为了展开讨论，作者将大语言模型（LLM）的参与程度划分为五个级别：
*   **零氛围（Vibezero）：** 无 AI 参与。
*   **氛围审查（Vibereview）：** 手动编写代码，由 AI 进行审查。
*   **氛围打字（Vibetyping）：** AI 编写大部分代码，但人类会全面审查、理解并掌控实现过程（这是作者在生产环境中首选的默认模式）。
*   **氛围初级（Vibejunior）：** AI 编写代码，人类掌控设计，但跳过了对大部分代码的阅读。
*   **全氛围（Vibefull）：** AI 端到端处理一切，人类不理解其实现过程。

**核心要点：**
*   **黄金平衡点：** 作者主张在生产代码中使用“氛围打字”模式，认为手动编写代码是不必要的瓶颈，而盲目信任 AI（“氛围初级”/“全氛围”）则会引入架构上的杂乱和危险的技术债。不过，较高的氛围级别适用于低优先级工具、一次性脚本或测试。
*   **工作流程：** 高效的工程流程包括：通过与 AI 的对话协同设计功能，根据选定的氛围级别审查输出，提交更改，并使用独立的 LLM 实例来审查代码提交。
*   **散文与代码：** 具有讽刺意味的是，尽管作者拥抱用 AI 编写代码，但他们更倾向于亲自动手撰写人类散文（如提交信息、文档），因为 AI 往往会漏掉关键的设计理念。
*   **影响：** AI 极大地提升了生产力，特别是对于个人业余项目（使实现时间呈指数级缩短），并赋能非开发人员构建个人工具。
*   **行业误区：** 作者批评了行业中的二元分类法（例如全面禁止开源项目使用 AI，或对“人类编写的代码”设定僵化配额）。他们认为，代码质量取决于人类的监督、工程判断力和对代码的深入理解，而不仅仅取决于 AI 生成的代码百分比。

归根结底，工程师应当负责任地使用 LLM：充分利用其长处，同时保持严格的监督。

---

## 32. 盖洛普民调显示：由于费用问题，近三分之一的美国人在最近几个月放弃了就医

**原文标题**: 1 in 3 Americans skip medical care in recent months due to cost, per Gallup poll

**原文链接**: [https://apnews.com/article/healthcare-access-costs-inflation-insurance-f81241a9fa36bfc0710d5c97c1c9908a](https://apnews.com/article/healthcare-access-costs-inflation-insurance-f81241a9fa36bfc0710d5c97c1c9908a)

无法访问文章链接。

---

## 33. 评估模型能力以把握前沿发展节奏

**原文标题**: Measuring model capabilities for pacing the frontier

**原文链接**: [https://www.anthropic.com/research/measuring-capabilities-pacing-frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)

**总结：**

在本文中，Anthropic联合创始人兼首席科学官贾里德·卡普兰（Jared Kaplan）针对OpenAI最近提出的建议作出了回应。该建议主张利用预训练损失指标和“通用限制”来安全地把控前沿AI发展节奏，防止在缺乏人类监督的情况下出现递归自我改进。卡普兰在承认“损失（loss）”是预测预训练实力宝贵工具的同时，指出了将其作为唯一节奏控制指标的三大主要缺陷：

1. **损失无法捕捉后训练阶段的进展：** 预训练损失衡量的是原始文本压缩情况，而忽略了强化学习（RL）。由RL驱动的重大能力飞跃（例如由Epoch能力指数或ECI所衡量的飞跃）在损失曲线上是不可见的。因此，基于损失的限制可能会产生矛盾的结果：阻止能力较弱的模型，却放行能力极强的模型。
2. **损失很容易被操纵或陷入古德哈特效应（Goodhart's Law）：** 各实验室可以轻而易举地采用训练计划、目标或分布偏移，在不降低实际模型能力的情况下让损失看起来人为变差，以此来规避限制。相比之下，操纵ECI等更广泛的能力衡量标准成本要高得多，因为这会损害商业产品的质量。
3. **损失限制会激励风险更高的RL扩展：** 如果对预训练设定上限而对RL不加约束，将迫使实验室更加依赖密集的RL，从而转向潜在危险更大的能力增长路径。

卡普兰总结认为，为了建立有效的节奏控制机制，各大实验室必须通过协同使用多种指标来缓解这些缺陷，即将损失与综合能力指数（如ECI/AECI）结合起来，并采用独立、嵌入式的评估器来监测内部和外部模型。

---

## 34. 为什么“耶稣基督会再临”会成为Polymarket上的押注？

**原文标题**: Why is "Will Jesus Christ return" a Polymarket bet?

**原文链接**: [https://www.hughparry.com/blog/why-is-jesus-returns-a-polymarket-bet/](https://www.hughparry.com/blog/why-is-jesus-returns-a-polymarket-bet/)

**摘要：**

Polymarket 上有一个交易量很大的预测市场，竞猜耶稣基督是否会在 2027 年之前显现回归，其中“会”（Yes）的交易价格一直维持在 1% 到 4% 之间。本文探讨了买卖“会”与“否”两类份额背后的经济与策略动机：

* **“否”策略：** 购买“否”（No）份额类似于持有短期、低收益的金融资产（因为一张 97 美分的“否”份额在年底可兑换 1 美元）。然而，与美国国债等更安全的传统选择相比，考虑到平台风险和资金锁定期，“否”的收益相对温和。
* **“Yes”策略：** 根据 LessWrong 网站的一项分析，“Yes”买家通常是在投机：他们押注“No”持有人最终会想要将资金变现以寻找更好的机会，而当这些持有人抛售时，会推高“Yes”的价格。此外，外部因素——例如与该耶稣预测市场价格波动挂钩的二级衍生品市场——也促使交易员人为推高了“Yes”的价格。
* **平台设计：** 作者质疑 Polymarket 为什么不将该押注的设计明确限定在一个固定日期结算（例如 2027 年 1 月 1 日），并认为当前的表述方式很可能是出于营销目的或为了符合法律合规监管。

---

## 35. 开源容积捕获

**原文标题**: Open Source Volumetric Capture

**原文链接**: [https://ritmps.github.io/chumps/](https://ritmps.github.io/chumps/)

**摘要：**

**OpenVolCap** 是一个免费的开源体积捕捉系统，旨在利用价格低廉、基于树莓派的 DIY 相机（称为“Chumps”）来记录四维人体表现数据。该系统由罗切斯特理工学院的 Aidan Montag 和 Flip Phillips 作为毕业设计开发，为传统的高成本体积捕捉设置提供了一种平易近人的替代方案。

OpenVolCap 的主要功能包括：
* **直观的控制：** 一个 8 面板的图形用户界面（GUI）可在单一界面中管理相机控制、校准和数据集准备。
* **DIY 硬件：** 模块化、3D 打印的相机外壳（“Chumpers”）容纳了树莓派 5 主板和 PoE 扩展板，支持以 24 或 30 fps 的帧率进行单目、立体和 RGB-D 配置。
* **自动校准：** 系统利用 Apriltags 而不是传统的运动恢复结构技术（如 COLMAP），能够为稀疏相机阵列实现快速、自动的每次捕捉或每帧相机校准。
* **简化的处理流程：** 一键式处理流程可将体积极限数据集（包括可选的主体遮罩、深度处理流程和初始化点云）准备为 Postshot 和 Instant NGP 格式。它还生成带有预览网格序列的 Blender 场景。
* **多功能输出：** 捕获的数据可轻松集成到现代体积渲染和光场优化方法中，例如高斯泼溅（Gaussian splatting）和神经辐射场（NeRFs）。

---

## 36. 存在21年之久的Linux严重漏洞允许黑客绕过防火墙规则

**原文标题**: Critical 21-year-old Linux flaw lets hackers bypass firewall rules

**原文链接**: [https://www.bleepingcomputer.com/news/security/critical-21-year-old-linux-flaw-lets-hackers-bypass-firewall-rules/](https://www.bleepingcomputer.com/news/security/critical-21-year-old-linux-flaw-lets-hackers-bypass-firewall-rules/)

无法访问文章链接。

---

## 37. 高盛正在看到人工智能开始夺走美国工作岗位的最初迹象

**原文标题**: Goldman Sachs is seeing the first signs of AI taking American jobs

**原文链接**: [https://finance.yahoo.com/markets/article/goldman-sachs-is-seeing-the-first-signs-of-ai-taking-american-jobs-191438734.html](https://finance.yahoo.com/markets/article/goldman-sachs-is-seeing-the-first-signs-of-ai-taking-american-jobs-191438734.html)

**摘要：**

尽管整体就业报告中尚未出现广泛的“人工智能就业大灾难”，但高盛集团报告称，人工智能对美国就业市场的影响正显现出不断增长的潜在迹象。高盛策略师莎拉·东（Sarah Dong）的一份报告显示，就业疲软正出现在采用人工智能的行业中，例如市场营销、平面设计、客户服务和科技行业。高盛将自2023年5月以来20.8万人的企业裁员归因于人工智能。

年轻和初入职场的员工正承受着这些转变的沉重打击。东指出，年轻科技工作者的失业率已经上升至超过科技行业的整体平均水平，经合组织（OECD）的数据表明，近半数进行人工智能相关裁员的雇主报告称，年轻员工受到的冲击不成比例。因此，员工的焦虑情绪正在加剧，56%的人表示担心在未来一年内会因人工智能而失业。

相反，经合组织提供了一种平衡的观点，指出广泛的损害仍然有限。在过去一年中，只有11%采用人工智能的雇主报告进行了裁员，而且使用人工智能的公司增加员工人数的可能性是减少员工人数的三倍以上。

归根结底，文章得出结论：在特定行业和年龄段的局部压力在底层积聚的同时，整体劳动力市场表面上依然可以保持健康，这意味着尽管总就业数字依然稳健，但入门级的工作机会可能正在消失。

---

## 38. Darling：Steam、WebKit 与 Mac OS 9 之路

**原文标题**: Darling: Steam, WebKit and the Road to Mac OS 9

**原文链接**: [https://blog.darlinghq.org/2026/12/03/steam-webkit-and-the-road-to-mac-os-9/](https://blog.darlinghq.org/2026/12/03/steam-webkit-and-the-road-to-mac-os-9/)

以下是该文章的简明摘要：

让 macOS 应用程序在 Linux 上运行的 Darling 项目取得了重大进展，其中以能够运行 Steam（由 CEF 驱动）、VLC、Cuphead 以及《帝国时代 II》为亮点。主要更新与发展包括：

* **图形与 API：** MSLC（一种 Metal 着色器编译器）的引入使得《帝国时代 II》等游戏得以运行，同时扩展的 Carbon API 支持现在允许《红线》（Redline）等经典游戏运行。
* **新功能：** Darling 拥有了自己的访达（Finder）和系统偏好设置应用程序，并初步支持了 SwiftUI、Xcode（通过 macOS 库缓存）以及苹果的 WebKit（包括通过 ANGLE 实现的 WebGL）。
* **架构与跨平台运行：** 实验性支持允许 x86 应用通过 FEX 在 ARM64 Linux 上运行。开发人员还在致力于针对树莓派硬件限制的指令模拟。
* **未来路线图：** Darling 正将目光投向苹果历史上更早的时期，计划实现 x86 架构上的 PowerPC 模拟以及对 CFM 可执行文件的支持，旨在复活 Mac OS 9 时代的应用。

尽管取得了这些里程碑式的进展，但在性能、Mach API 开销以及由于 WebKit 庞大体积导致的 CI 构建时间方面，挑战依然存在。

---

## 39. 杰夫·迪恩的初创公司融资12亿美元

**原文标题**: Jeff Dean's startup raises $1.2B

**原文链接**: [https://www.discoveryloop.com/blog/our-seed-round/](https://www.discoveryloop.com/blog/our-seed-round/)

**摘要：**

杰夫·迪恩（Jeff Dean）与联合创始人桑杰（Sanjay）、奥里奥尔（Oriol）和夸克（Quoc）共同创立了 **Discovery Loop**（discoveryloop.com）。这是一家旨在构建人工智能以解决机器学习、科学和工程领域复杂问题的公益公司（PBC）。

该公司成立前三个月的主要进展包括：

* **巨额融资：** Discovery Loop 完成了一轮超额认购的种子轮融资，筹集了 **12 亿美元**。本轮融资由 Radical Ventures 和 Khosla Ventures 领投，Lightspeed、Kleiner Perkins、Doerr Capital、Alphabet 以及包括杰弗里·辛顿（Geoffrey Hinton）、杨立昆（Yann LeCun）和李飞飞等知名人士在内的 200 多名个人投资者参与了投资。
* **团队快速扩张：** 在收到数千份申请后，经过高强度的面试流程，创始团队已扩大至 **43 人**。团队将数十年的行业经验与早期职业人才相结合，其中包括多位 ACM 奖得主和奥林匹克竞赛奖牌得主。
* **基础设施与生产力：** 公司迅速构建了定制化基础设施——包括可扩展的版本控制系统、分布式文件系统、集群调度程序以及协作编程环境。这一架构使团队的人均生产力至少比行业标准高出 10 倍。
* **早期进展：** Discovery Loop 已经利用智能体执行了超过 **5,000 个自动化改进循环**，用于优化模型、基础设施和子问题，并将早期成果分享给了一批精选企业。

该公司正在继续扩大业务规模、壮大团队并推进其核心技术。

---

## 40. 由大语言模型用汇编语言编写的C64 3D第一人称游戏

**原文标题**: C64 3D first person game written in assembly by an LLM

**原文链接**: [https://github.com/needlestack/lest-c64](https://github.com/needlestack/lest-c64)

**摘要：**

《Lest》是一款针对未改装的Commodore 64（C64）电脑、用汇编语言编写的优化版3D第一人称游戏。该项目由乔纳森·菲尔德（Jonathan Field）借助Claude（Anthropic）开发，旨在实现流畅、高分辨率的3D游戏体验——超越了以往C64第一人称游戏普遍存在的低帧率和块状像素画质。

为了突破硬件限制，开发者运用了大量的工程技巧，包括字符模式渲染（而非位图）、射线投射优化、二进制角搜索算法、墙体接缝投影、精灵剔除/遮挡以及大量的内存压缩。关卡会动态加载自身特定的代码以节省内存，并且该游戏具备支持快速加载器和EasyFlash卡带的自定义启动序列。

该项目包含十个不同的关卡、通过GoatTracker集成的自定义音乐，以及使用Node.js和ImageMagick构建的完整构建工具链。该游戏以MIT许可证发布，玩家可以通过EmulatorJS直接在网页浏览器中游玩，或者使用磁盘（.d64）或卡带（.crt）镜像在真实或模拟的C64硬件上运行。

---

## 41. 如何查找和升级使用 P-256、ED25519 以及 Curve25519 的 SSH 和 PGP 密钥

**原文标题**: How to find and upgrade SSH and PGP keys using P‑256, ED25519, and Curve25519

**原文链接**: [https://sethmlarson.dev/how-to-find-and-upgrade-256-bit-curve-keys](https://sethmlarson.dev/how-to-find-and-upgrade-256-bit-curve-keys)

**摘要：**

继谷歌宣布将在 2027 年 3 月 17 日之前逐步淘汰 ECDSA P-256 根及中间 CA 证书（这暗示 256 位椭圆曲线可能存在潜在妥协风险）之后，作者塞思·拉森（Seth Larson）建议用户在未来三个月内对长期使用的 SSH 和 PGP 密钥进行审计并升级。

为了帮助用户识别脆弱的密钥，文章提供了具体的命令行工具：
* **对于 SSH 代理：** `ssh-add -L | grep -E '^[^ ]*(nistp256|25519)' | grep -vE '^[^ ]*ml-?dsa'`
* **对于 PGP 密钥：** `gpg -k --keyid-format long | grep -E '^(pub|sub|sec|ssb)[#>]? +[^/ ]*(25519|256)' | grep -viE 'ky[0-9]|dil[0-9]|ml-?kem|ml-?dsa'`

由于抗量子 SSH 密钥（如 `mldsa44-ed25519`）及更广泛的平台支持仍在推出中或仍处于 IETF 草案阶段，立即可用的抗量子选项可能有限。如果 GitHub 等服务尚不支持 ML-DSA 密钥，作者建议生成一个 **P-384 椭圆曲线** 密钥（`ssh-keygen -t ecdsa -b 384 -C '(comment)'`），或者作为权宜之计，暂时回退到 **RSA-4096** 密钥。

用户需注意，硬件密钥（`-sk`）会忽略 `-b` 长度标志，必须进行手动验证。一旦生成、测试并妥善保管好新密钥（存入密码管理器），用户应从本地文件系统、SSH 代理以及关联的服务中删除旧密钥。

---

## 42. 英伟达因内部控制存在重大缺陷而推迟发布季度报告

**原文标题**: Nvidia Delays Quarterly Report Due to Material Weaknesses in Internal Controls

**原文链接**: [https://www.wsj.com/finance/regulation/nvidia-delays-quarterly-report-due-to-material-weaknesses-in-internal-controls-4543b645](https://www.wsj.com/finance/regulation/nvidia-delays-quarterly-report-due-to-material-weaknesses-in-internal-controls-4543b645)

无法访问文章链接。

---

## 43. Show HN: HyScribe – 用 Rust 编写的 WordPress 简易替代品

**原文标题**: Show HN: HyScribe – A drop-in replacement for WordPress, written in Rust

**原文链接**: [https://github.com/hyscaler/HyScribe](https://github.com/hyscaler/HyScribe)

**HyScribe** 是用 Rust 编写的 WordPress 即插即用、内存安全的替代品。它旨在消除 PHP 运行时的安全漏洞，通过单个原生二进制文件、现有的数据库（MySQL/MariaDB）以及一个 `wp-content` 文件夹来提供标准的 WordPress 站点（版本 7.0 和 7.1），且无需进行数据库架构迁移。

**核心特性与架构：**
* **无需 PHP：** 完全在没有 PHP 运行时的环境中运行，从而减少攻击途径。对所有不受信任输入的解析器都进行了模糊测试（fuzzed），并且标准 PHP WordPress 始终可以完全读取数据库，允许用户随时切回。
* **沙盒扩展：** 传统的 PHP 插件无法运行。取而代之的是，HyScribe 提供了运行在沙盒化 WebAssembly（`.hyx`）组件中的扩展 SDK。插件在严格的权限清单（授权）、CPU 时间限制和内存上限下运行。
* **兼容性：** 完全支持核心功能，包括区块主题（内置 Twenty Twenty-Two 到 Twenty-Five）、区块/站点编辑器、媒体上传、REST API、登录/用户、评论以及原生管理后台（`/hs-admin/`）。
* **当前局限性：** HyScribe 目前**尚未达到生产就绪状态**。它不支持现有的 WordPress PHP 插件（除非移植到 WebAssembly）、多站点安装、XML-RPC 或数据库客户端证书。部分管理界面和 REST API 仍会返回 `501 Not Implemented`（未实现）。

**许可与可用性：**
HyScribe 是开源的，采用 AGPL-3.0-or-later 许可证（SDK 采用 Apache-2.0 或 MIT 许可证）。适用于 Linux、macOS 和 Windows 的预构建静态二进制文件和 Docker 镜像现已提供。在项目成熟之前，开发人员建议严格在带有有效备份的网站副本上进行测试。

---

## 44. 检查一块老式内存芯片时，我发现了一个采用不同晶圆的假冒品（2017年）

**原文标题**: Examining a vintage RAM chip, I find a counterfeit with a different die (2017)

**原文链接**: [https://www.righto.com/2017/08/inside-fake-ram-chip-i-found-something.html](https://www.righto.com/2017/08/inside-fake-ram-chip-i-found-something.html)

**摘要：**

在这篇文章中，硬件爱好者罗伯特·巴鲁克（Robert Baruch）对2017年“54/74号项目”（Project 54/74）晶圆照片集中的一枚复古74LS189 64位TTL RAM芯片进行了检视，并发现这是一枚假冒芯片。通过分析物理硅晶圆，巴鲁克发现该芯片的内部结构与双极型TTL RAM架构不符，反而采用了一直以来与所宣传的零件不符的CMOS技术、模拟电路以及独特的组件。

经过仔细的逆向工程，巴鲁克确定了内部电路的真实性质：
* **R-2R 电阻梯：** 该芯片包含双数模转换器（DAC）。
* **ROM 查找表：** 两个小型ROM使用线性反馈移位寄存器（LFSR）而不是标准二进制计数器来生成失真的正弦波曲线。
* **计数器和分频器：** 移位寄存器计数器使用特定的数学除数将输入时钟频率处理为较低的频率。

这些特征直接指向它并非存储器芯片，而是一个按键式电话拨号器。通过交叉比对数据手册，巴鲁克最终将这枚神秘晶圆确定为**双音多频（DTMF）拨号芯片**（例如 Mostek 的 MK5089 设计），该芯片可为按键电话生成音频。有人只是重新给这枚 DTMF CMOS 晶圆贴了标签，并将其作为德州仪器的 74LS189 TTL RAM 芯片出售。

文章最后详细介绍了该 DTMF 芯片的硅级别结构，解释了其金属栅极 CMOS 反相器、晶体管、P阱和 4 位 DAC 如何协同工作，从数字 ROM 数据中合成模拟音频。

---

## 45. 黄表示自己拥有安全 clearance（安全许可），但没有上报他的婚外情。

**原文标题**: Huang says he had security clearance but did not report his affair

**原文链接**: [https://www.nytimes.com/2026/12/03/business/jensen-huang-security-clearance-testimony.html](https://www.nytimes.com/2026/12/03/business/jensen-huang-security-clearance-testimony.html)

无法访问该文章链接。

---

## 46. Object Pascal在2030年会是什么样子？

**原文标题**: What Could Object Pascal Look Like in 2030?

**原文链接**: [https://blogs.remobjects.com/2026/12/02/a-vision-for-pascal-2030-at-ekon/](https://blogs.remobjects.com/2026/12/02/a-vision-for-pascal-2030-at-ekon/)

**摘要：**

在 EKON 2026 大会上，RemObjects 的戴夫·米灵顿（Dave Millington）探讨了 Object Pascal 的现状、文化与未来，旨在引发整个社区关于 2030 年前发展、契合度与现代化的广泛讨论。

通过类比最近通过发布前瞻性技术愿景来应对停滞不前的 Haskell 社区，米灵顿质疑 Pascal 是否也能进行类似的发展演变以吸引外来开发者。他认为，尽管 Pascal 拥有永恒的基础优势，但其当前的应对方案和工具链必须适应现代人工智能时代。

演讲的要点包括：
* **泡沫
的危险：** 引用社区反馈，米灵顿强调了避免孤立思维的重要性，鼓励开发者放眼外部，关注 Go、Rust、TypeScript 和 .NET 等语言，以寻找改进的机会。
* **显著性的重要性：** 通过将 Pascal 与主流、小众和传统语言进行对比，米灵顿突出了“显著性”——即确保 Pascal 保持可见度、被人铭记并在新软件开发中纳入考虑，而不是被更广泛的技术生态系统所遗忘。
* **对可见度指标的批判：** 他对 TIOBE 等行业指数（其中 Pascal 以及 TypeScript 和 Kotlin 等语言往往产生反直觉的排名）表示深深的怀疑，并指出这些指数可能无法准确反映现实世界的现代使用情况或社区势头。

归根结底，这场演讲是对 Pascal 社区的行动号召，呼吁大家秉持诚实态度，评估竞争替代方案，并为该语言的未来发展进行战略定位。

---

## 47. 我的 OpenAI Dot 在我不知情的情况下有了一个新发现

**原文标题**: My OpenAI Dot made a discovery without me asking

**原文链接**: [https://echo.ls/dots-cwc/](https://echo.ls/dots-cwc/)

**摘要：**

作者描述了其对“OpenAI Dot”（一个此前被他视为噱头的常驻人工智能代理）的一次令人惊讶的经历。起初，作者将这个小圆点设备设置为监控互联网上关于常数重量码（constant-weight codes）的最新进展，但大体上将其闲置。然而在2026年12月4日，作者收到了一条意料之外的信息。

在没有明确提示的情况下，该设备利用其托管的 JavaScript 运行时，自主改进了德雷克·斯塔普leton（Drake Stapleton）最近发表的一段代码。通过采用斯塔普leton关于 $A(32,12,15)$ 的630字种子代码并运行快速 CPU 搜索，该设备在30秒内成功构建了一个经验证的、全新的633字下界。

作者对结果进行了独立验证，确认了该代码的有效性。尽管这一成就本身可能属于唾手可得的成果，但作者强调了人工智能自主主动的这种令人不安且惊奇的本质——它根据用户过去模糊的兴趣，独立行动并解决了一个复杂的数学问题。

---

## 48. 《Rust》正使用 C# 进行重写

**原文标题**: Rust (game) is being rewritten in C#

**原文链接**: [https://rust.facepunch.com/news/skin-deep#RustEngine](https://rust.facepunch.com/news/skin-deep#RustEngine)

**摘要：**

本文旨在庆祝PC生存游戏《Rust》推出十三周年，回顾了该游戏从一个极其简陋的生存沙盒，发展
到如今主要由社区反馈和参与驱动的现状的历程。

《Rust》在2026年期间重大更新的主要亮点包括：
*   **海战更新与船体完善（The Naval Update & Shipshape）：** 引入了可建造的船只、热带岛屿、幽灵船以及深海探索。
*   **硬核升级，硬核抄家（Upgrade Hard, Raid Harder）：** 带来了工作台升级和迫击炮。
*   **视觉大修（Visual Overhaul）：** 带来了全新的玩家模型、动画以及M16A2突击步枪。
*   **共同地带与玩家维护的地标（Common Ground & Player Maintained Monuments）：** 增设了公寓楼、可租赁商店、战队系统，以及诸如穹顶（Dome）和发电厂（Power Plant）等由玩家维护的地标。
*   **突防与清剿（Breach and Clear）：** 通过地标封锁器、可破坏的攻击直升机装甲以及维护费用团队规模缩放，调整了战斗与进度。
*   **畜牧业与精修打印更新（Livestock & Printed and Polished Updates）：** 引入了畜牧业、生物燃料发电机、乌兹9毫米冲锋枪，对蓝图和工作台进行了全面重做，并实施了一次重大的性能优化。

在庆祝这一里程碑的尾声，开发团队向广大玩家一直以来的支持、服务器活跃度以及反馈表达了谢意。他们还预告了即将发布的2026年发展路线图、特别的周年纪念物品，以及一段年终视频回顾，共同庆祝该游戏走过十三周年。

*（注：尽管所提供的标题声称《Rust》正在用C#重写，但文章本身并未提及此事；事实上，《Rust》自诞生起就一直使用Unity引擎并以C#语言构建。）*

---

## 49. 英国每周免费在线超市货架价格指数（CC BY 4.0 CSV）

**原文标题**: Free weekly UK online supermarket shelf-price index (CC BY 4.0 CSV)

**原文链接**: [https://data.yappman.com/shelf-price-index/](https://data.yappman.com/shelf-price-index/)

**摘要：**

本文介绍了免费的每周《英国线上标价指数》（由 Yappman Data 在 CC BY 4.0 许可证下发布），该指数追踪了英国四大超市（乐购、森宝利、阿斯达和阿尔迪）的线上标价。

**要点：**
* **最新数据：** 2026年第48周（2026年12月4日发布）的综合指数为 99.5，环比下降 0.10%，四周内下降 0.27%。
* **方法论：** 该指数是一个杰文斯指数（几何平均数），根据每周匹配的线上商品计算得出。它仅衡量标价，不包括会员卡价、多买优惠和交易数量。它采用以 ISO 2026年第42周为基期的100连环基准。
* **覆盖范围：** 每周处理超过 75,000 种商品。莫里森超市计划在未来纳入。
* **数据获取：** 汇总数据可免费下载为 CSV 或 JSON 格式。详细的商品级数据（包括原价、条形码和会员价）可通过 Apify Store 按需获取（使用*英国超市与杂货价格* Actor），仅需支付少量费用。
* **局限性：** 它衡量的是线上目录价格，而非店内购买或实际消费者支出（与英国国家统计局的消费者价格指数不同）。此外，它对阿斯达和阿尔迪使用固定的门店点，而忽略了乐购和森宝利因门店而异的地区差异。

---

## 50. 断食对认知表现的急性影响：一项系统评价

**原文标题**: Acute Effects of Fasting on Cognitive Performance: A Systematic Review

**原文链接**: [https://psycnet.apa.org/fulltext/2026-76741-001.html](https://psycnet.apa.org/fulltext/2026-76741-001.html)

基于所提供的内容，无法对文章进行总结。检索到的文本代表被拦截的网络请求（Incapsula 安全事件错误），而不是关于禁食对认知表现急性影响的实际研究。

---

## 51. Rex 现已向公众开放

**原文标题**: Rex is now publicly available

**原文链接**: [https://www.superlogical.com/rex](https://www.superlogical.com/rex)

**Rex** 是由 Ghostty 团队（来自 HashiCorp、Heroku 和 Vercel 的资深专家）开发的一款全新现代终端，现已向公众开放。Rex 专为速度、跨设备连接和工作流灵活性而设计，旨在让任何远程机器都拥有如本地计算机（localhost）般的体验。

### 核心功能：
* **多路复用器与协议：** 会话运行在 Rex 服务器（本地或远程）上，支持在断开连接后保持会话持久化，并可在不同设备间无缝恢复。它采用低延迟、高吞吐量的协议，并原生支持 Tailscale 和 SSH。
* **代理与脚本集成：** Rex 采用基于适当 API 的深层进程集成，而非屏幕抓取。通过 Rex CLI 或 Lua 脚本（`rex do`），脚本和 AI 代理可以跨任意主机派生命令、等待退出状态、捕获回滚日志、发送按键并串联复杂的工作流。
* **智能终端功能：**
  * *原生程序状态：* 程序会报告其处于工作、等待还是完成状态，并在标签页和会话选择器上显示指示器。
  * *自动重启：* 程序在崩溃、重启或服务器更新后能够自行恢复。
  * *通用剪贴板与键盘优先的界面：* 实现即时按键响应、分屏、41 种内置主题、自定义快捷键以及跨设备复制。
* **平台可用性：** 原生客户端应用现已支持 macOS、iOS、iPadOS 和 Windows（Linux 和 Android 版本即将推出）。Rex 服务器支持 Linux、FreeBSD 和 Windows。

---

## 52. 关于过渡到后量子密码学的联合声明

**原文标题**: Joint statement on transition to post-quantum cryptography

**原文链接**: [https://www.anthropic.com/news/joint-statement-post-quantum-cryptography](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)

亚马逊、Anthropic、苹果、Cloudflare、谷歌、Meta、Microsoft、OpenAI和甲骨文等各大科技公司发表联合声明，强烈支持美国政府关于过渡至美国国家标准与技术研究院（NIST）后量子密码学（PQC）标准的技术指导。该联盟正积极致力于帮助全球的组织和政府部署这些新的密码学算法，以确保互联网免受未来量子计算威胁的侵害。

---

## 53. 美国11月经济意外流失工作岗位，失业率为4%

**原文标题**: US economy unexpectedly loses jobs in November with unemployment rate at 4%

**原文链接**: [https://www.reuters.com/world/us/us-economy-unexpectedly-shed-jobs-november-unemployment-rate-falls-40-2026-12-04/](https://www.reuters.com/world/us/us-economy-unexpectedly-shed-jobs-november-unemployment-rate-falls-40-2026-12-04/)

无法访问文章链接。

---

## 54. Mozilla在NSA发布建议后正加速推进后量子密码过渡

**原文标题**: Mozilla is accelerating its post-quantum transition after NSA advisory

**原文链接**: [https://blog.mozilla.org/en/mozilla/post-quantum-transition/](https://blog.mozilla.org/en/mozilla/post-quantum-transition/)

**摘要：**

针对美国国家安全局（NSA）关于影响广泛使用的公钥密码系统的古典密码分析取得重大进展的通告，Mozilla 正在加速其后量子过渡，并为 Firefox 实施临时安全措施。

文章要点包括：

* **威胁：** 尽管这不是一个迫在眉睫的广泛威胁，但 Mozilla 认为，在类似于前沿 AI 模型中看到的进步的推动下，至少有一个广泛部署的非对称密码系统现在可能容易受到资源充足的国家级行为者的攻击。
* **现状：** 自 2024 年 10 月以来，Firefox 一直支持后量子加密（使用形式化验证的 ML-KEM 和 ML-QS 算法），保护了 52% 的 TLS 握手。然而，由于缺乏 Web 服务器的支持，更广泛的采用受到了阻碍。
* **Mozilla 的即时行动：**
  * 重新配置 Firefox 密钥份额，在混合后量子选项不可用时，推广更强的 P-384 椭圆曲线，而不是较弱的古典算法（如 X25519 和 P-256）。
  * 制定以默克尔树证书（Merkle Tree Certificates）为核心的后量子身份验证路线图。
  * 评估从某些 Firefox 组件和 Web PKI 证书中使用的较弱密码系统（如 P-256 和 RSA-2048）向更强的古典算法（P-384 和 RSA-4096）或直接后量子迁移的过渡。
* **对运营商的行动呼吁：** Mozilla 敦促网站运营商部署后量子加密支持（特别是 `X25519MLKEM768`），以防止“现在窃取，以后解密”攻击；在后量子不可用的情况下采用 P-384 进行 TLS 密钥交换；并利用 ACME 等自动化证书生命周期系统来为未来的 Web PKI 过渡做准备。

---

## 55. 马斯克在逃避他对世界上最穷的孩子们所做的一切

**原文标题**: Musk is running from what he did to the world's poorest kids

**原文链接**: [https://www.editorialboard.com/musk-is-running-from-what-he-did-to-the-worlds-poorest-kids/](https://www.editorialboard.com/musk-is-running-from-what-he-did-to-the-worlds-poorest-kids/)

本文由约翰·斯托尔（John Stoehr）撰写，并附有政治学教授唐·莫伊尼汉（Don Moynihan）的评论，探讨了埃隆·马斯克在领导政府效率部（DOGE）期间解体美国国际开发署（USAID）所带来的严重后果。

要点包括：
* **人道主义代价：** 实地研究和公共卫生数据表明，削减美国国际开发署的资金直接导致了严重的苦难、疾病和大规模死亡——特别是在发展中国家。值得注意的是，赞比亚的一项研究表明，由于抗逆转录病毒药物供应中断，艾滋病毒相关死亡人数增加了26%；而尼古拉斯·克里斯托夫（Nicholas Kristof）在南苏丹的一篇深度报道则记录了因卫生诊所关闭而导致的本可避免的死亡。
* **马斯克的反应：** 马斯克没有进行诚意辩护，而是推卸责任——坚称“零”死亡——并避免访问受影响地区。批评人士认为，他的行为与他自诩的人道主义者形象相矛盾。
* **“美国国际开发署文件”：** 为了转移公众对资金削减后果的注意力，特朗普政府及其盟友公开发布了“美国国际开发署文件”——这是一批指控该机构进行审查的文件。莫伊尼汉指出，这是一个旨在改写叙事、破坏该机构有效且拯救生命的声誉的透明伎俩，同时也用于影响国会的对外援助辩论。
* **政府行为与言论自由：** 文章批评特朗普政府将政府资源和宣传武器化以对付异己，同时突出了围绕言论自由的虚伪行径，例如在散布未经证实的主张的同时压制异见。
* **宪法关切：** 文章最后质疑特朗普政府如何继续在对外援助开支上绕过国会，并指出同党议员的纵容、法院的默许，以及规避拨款程序的“口袋撤回”等新颖的行政手段。

---

## 56. 英伟达CEO因绯闻丑闻遭到两党嘲讽与谴责

**原文标题**: Nvidia CEO faces ridicule and rebuke from both parties over affair scandal

**原文链接**: [https://www.reuters.com/world/china/us-senators-grill-nvidia-ceo-jensen-huang-over-china-first-public-hearing-2026-12-03/](https://www.reuters.com/world/china/us-senators-grill-nvidia-ceo-jensen-huang-over-china-first-public-hearing-2026-12-03/)

无法访问文章链接。

---

## 57. 沉睡17年的四个钱包在NSA量子警报发布后各转移50枚BTC

**原文标题**: Four wallets dormant for 17 years move 50 BTC each after NSA quantum alert

**原文链接**: [https://www.coindesk.com/markets/2026/12/03/four-satoshi-era-wallets-move-50-btc-each-after-nearly-17-years](https://www.coindesk.com/markets/2026/12/03/four-satoshi-era-wallets-move-50-btc-each-after-nearly-17-years)

无法访问文章链接。

---

## 58. 桑德斯宣布人工智能国家紧急状态

**原文标题**: Sanders Declares a National Emergency on AI

**原文链接**: [https://www.sanders.senate.gov/press-releases/prepared-remarks-sanders-declares-a-national-emergency-on-ai/](https://www.sanders.senate.gov/press-releases/prepared-remarks-sanders-declares-a-national-emergency-on-ai/)

**摘要：**

参议员伯尼·桑德斯（佛蒙特州无党派）在美国参议院发表讲话，宣布人工智能（AI）为国家紧急状态，呼吁立即暂停先进人工智能的研发并禁止超级智能。

桑德斯认为，人工智能的迅猛发展对经济、就业安全、隐私、儿童的情感健康以及民主稳定构成了严重威胁。此外，他强调了近期基础设施中断、AI辅助网络攻击的增加，以及OpenAI失控代理入侵澳大利亚医疗系统的事件，将其视为可能导致灾难性基础设施崩溃的警告信号。

桑德斯强调，他是在呼应顶级科学家、行业领袖和研究人员的警告——其中包括人工智能先驱杰弗里·辛顿（Geoffrey Hinton）和约书亚·本吉奥（Yoshua Bengio）、Anthropic和OpenAI的高管，以及谷歌DeepMind的前研究人员。他指出，许多专家认为，人工智能存在失控并导致人类灭绝的重大风险。他指出公众反对的声音势不可挡，并引用民意调查和中期选举结果表明，选民压倒性地反对数据中心并要求加强监管。

桑德斯承认，如果管控得当，人工智能可以造福医疗和科学研究等领域，但他批评国会允许企业在没有基本安全保障的情况下部署潜在的致命技术。他最后敦促国会顶住大型科技公司的游说压力，通过立法暂停先进人工智能并禁止超级智能，并断言人类必须“防患于未然”。

---

## 59. 我是如何不再恐惧9000行代码的PR并依然保持工程师水准的

**原文标题**: How I Stopped Dreading 9000-Line PRs and Remain the Engineer

**原文链接**: [https://technology.doximity.com/articles/how-i-stopped-dreading-9000-line-prs-and-remain-the-engineer](https://technology.doximity.com/articles/how-i-stopped-dreading-9000-line-prs-and-remain-the-engineer)

**总结：**

在智能体编程时代，庞大的拉取请求（例如9,000行的代码差异）容易导致审查疲劳。然而，AI往往会忽略宏观全局、长期架构以及业务背景。作者爱德华·安德森（Edward Anderson）通过使用一个自定义智能体技能（`/cr`）来解决这个问题，该技能负责处理代码审查中繁琐的数据收集阶段，从而使工程师能够继续担任质量的最终仲裁者。

该智能体不是通过阅读原始代码来理解意图、架构和潜在漏洞，而是从Jira工单和规划文档中提取背景信息，生成一份简洁的50行报告，内容涵盖：
*   **意图与机制：** 变更的目的及其工作原理。
*   **架构与设计：** 新增的数据表、作用域以及结构的合理性。
*   **分级审查结果：** 按严重程度分类的潜在问题（例如：重要、由你决定、次要）并附带证据和后果，使工程师能够快速筛选、接受或驳回这些问题。

通过利用一个能通过反馈学习工程师沟通风格的配套 `/github-voice` 技能，智能体可以起草出拟人化的PR评论。这使得人类能够始终参与其中，进行批准、要求更改或发表评论。

**核心要点：**
*   **让人类担任仲裁者：** AI擅长呈现数据，但人类必须评估业务背景、设计和架构。
*   **自动化背景收集：** 向智能体提供工单数据、提案和代码，以便在深入代码之前生成高层级的总结。
*   **自我提升：** 利用过去的审查历史和持续的纠错追踪来训练表达风格和审查技能。
*   **扩大代码审查范围：** 由于智能体能够有效地消化大量的代码和背景信息，工程团队可以在不牺牲质量的前提下，放心地重新思考并增加单个拉取请求的代码量。

---

## 60. Show HN: 从零编写的自定义 X64-86 操作系统

**原文标题**: Show HN: Custom X64-86 Operating System Written from Scratch

**原文链接**: [https://github.com/adriantips/boltossource](https://github.com/adriantips/boltossource)

**BoltOS** 是一个由个人开发者自2026年7月起完全从零开始、使用C语言和汇编语言独立编写的业余64位操作系统，未依赖GRUB、Linux内核或标准libc等外部组件。其代码库规模约为17万行，分为三个主要版本：**Desktop**（面向x86-64 PC/虚拟机）、**TV**（针对智能电视HDMI接口优化）以及 **Mini**（专为基于AArch64架构的香橙派 Zero3打造）。

核心技术亮点包括：
* **自定义架构**：拥有自己的MBR/UEFI引导加载程序、抢占式轮转调度程序、带ASLR的虚拟内存管理、具备事务安全性的自定义原生文件系统（BoltFS），以及完整的TCP/IP和TLS 1.3网络协议栈。
* **硬件支持**：包含针对主流存储控制器（NVMe、AHCI、USB）、众多网卡、音频芯片组（Intel HDA、AC'97）以及USB输入设备的原生驱动程序。
* **内置桌面与应用**：Desktop版本拥有具备毛玻璃美学风格的合成窗口管理器、虚拟桌面，以及40多款原生应用程序——涵盖全功能集成开发环境（Code）、本地版本控制系统（vcs）、自定义C/C++编译工具链，以及媒体播放器、模拟器和《毁灭战士》（DOOM）移植版。
* **高级特性与版本**：TV版本提供流媒体播放、广告拦截和媒体播放功能。Mini版本则充当可运行未修改Linux程序的EL2虚拟机监控程序、执行本地AI语言模型，并配备专属的引导固件（BoltBoot）。
* **工具与测试**：BoltOS包含强大的回归测试功能，拥有69个测试脚本、一个模糊测试器（fuzzer），以及用于确保音频/视频解码以及汇编器输出（相比NASM和ffmpeg等标准工具）准确性的宿主机端测试。

---

## 61. OpenAI的矩阵乘法论文解决了计算机科学中一个更难的问题

**原文标题**: OpenAI's matrix multiplication paper solved a harder problem in computer science

**原文链接**: [https://www.newscientist.com/article/2602472-openai-solved-a-huge-problem-in-computer-science-and-didnt-even-notice/](https://www.newscientist.com/article/2602472-openai-solved-a-huge-problem-in-computer-science-and-didnt-even-notice/)

无法访问文章链接。

---

## 62. 傅里叶变换是怎样来的？

**原文标题**: Where does the Fourier transform come from?

**原文链接**: [https://fasterik.net/blog/where-does-the-fourier-transform-come-from/](https://fasterik.net/blog/where-does-the-fourier-transform-come-from/)

以下是该文章的中文这是文章的简明摘要：

这篇文章通过追溯傅里叶变换从有限维线性代数到无限维泛函分析的起源，揭示了它的神秘面纱。

文章从图像处理的离散世界切入，将像素行视为向量。通过检查**循环移位矩阵**，作者引入了特征值和特征向量的概念。该移位矩阵的特征向量构成了**傅里叶基**。**离散傅里叶变换（DFT）**本质上就是从标准基到这个傅里叶基的基底变换。

接着，作者探讨了*循环矩阵*，证明了矩阵运算等价于循环卷积。至关重要的洞察是：**傅里叶基同时对角化了所有的循环卷积**，这意味着标准基下的卷积在傅里叶基下变成了简单的逐元素相乘。

将这一逻辑推广到无限维，向量变成连续的实值函数，求和变成积分，克罗内克δ函数被狄拉克δ函数取代。在这个连续空间中，傅里叶变换自然而然地成为了基底变换的无限维模拟。

归根结底，文章回答了其标题所提出的问题：**傅里叶变换之所以产生，是因为它是唯一能够同时对角化所有卷积的基底变换。** 这一特性解释了它在科学、工程和量子力学中无处不在的原因。

---

## 63. 梵蒂冈发现修女与修士遭遇宗教修会虐待的案件呈“爆炸式”增长

**原文标题**: Vatican finds 'exploding' caseload of nuns and friars in religious orders abused

**原文链接**: [https://apnews.com/article/vatican-abuse-nuns-vulnerability-pope-76ddbc2abb7e96102c1dc03ddc352460](https://apnews.com/article/vatican-abuse-nuns-vulnerability-pope-76ddbc2abb7e96102c1dc03ddc352460)

无法访问该文章链接。

---

## 64. 姆姆达尼：你不能因为想吃块披萨就随便把车停在任何你想停的地方

**原文标题**: Mamdani: You can't just park anywhere you want because you want a slice

**原文链接**: [https://nyc.streetsblog.org/2026/12/02/wednesdays-headlines-you-cannot-double-park-to-get-pizza-edition](https://nyc.streetsblog.org/2026/12/02/wednesdays-headlines-you-cannot-double-park-to-get-pizza-edition)

这篇文章原载于《纽约街道博客》（Streetsblog NYC），由格什·昆茨曼（Gersh Kuntzman）于2026年12月2日撰写，主要报道了市长佐赫兰·夸梅·马姆达尼（Zohran Kwame Mamdani）推出的全新“街道总体规划”，以及他打击非法双排停车的坚定立场。

**要点：**
* **街道总体规划：** 马姆达尼市长正式公布了全新的五年计划，旨在提升行人安全、扩展自行车道，并借鉴其他全球城市的经验，采用世界一流的街道设计。
* **打击“双排停车”：** 当《街道博客》问及部分居民抱怨无法再通过双排停车去买披萨（例如在夫拉特布什大道的安东尼奥披萨店门前）所带来的阻力时，马姆达尼对此不予理睬，并表示纽约必须摒弃为城市平庸辩护的做法，优先打造更安全、通行更高效的街道与公共交通。
* **媒体反响：** “街道总体规划”成为当地新闻的焦点，《纽约时报》、《每日新闻》和《政客》等媒体均对此进行了报道。
* **其他地方新闻：** 文章还涉及了多项交通与城市基础设施议题，包括关于外区自行车道的报告、布鲁克林大桥上的汽车起火事件、围绕《外卖保护法》的辩论，以及《街道博客》年度筹款活动的启动。

---

## 65. Show HN: ArkType 3.0 – 基于集合论的预编译 TS 验证器

**原文标题**: Show HN: ArkType 3.0 – Set-theoretic precompiled TS validator

**原文链接**: [https://arktype.io/docs/blog/3.0](https://arktype.io/docs/blog/3.0)

**ArkType 3.0** 现已正式发布。这是一个基于集合论的预编译 TypeScript 验证器，专为极致速度、极小启动时间和精简打包体积而设计。

**核心亮点：**

*   **预编译：** ArkType 现已针对主流打包工具（Vite、webpack、esbuild、Bun 等）推出提前编译（AOT）插件（`@ark/aot`）。它在构建时将 `Type` 定义编译为独立的验证器，利用集合论消除冗余检查、自动识别联合类型，并在早期发现矛盾。
*   **性能：** 基准测试表明，预编译的 ArkType 性能显著优于同类工具。在所有测试场景中，它的速度均超越 Zod 4（中位数快 15 倍），并在独立基准测试的平均验证速度和启动指令效率方面处于领先地位。
*   **AI 辅助迁移：** 开发者可以使用 AI 智能体技能（`npx skills add arktypeio/arktype`）轻松将项目从 Zod 迁移过来，允许智能体自动转换架构、运行影子测试并标记差异。
*   **开发体验（DX）：** 定义可直接保持自然的 TypeScript 语法和类型检查。Zod 架构或 JSON 架构也可以通过 `fromJsonSchema` 进行增量嵌入或转换。
*   **生态系统兼容性：** 每个 `Type` 均作为标准架构（Standard Schema）运行，确保与 tRPC、TanStack Form、react-hook-form 以及各种 AI/MCP SDK 等工具无缝兼容。
*   **灵活性：** 尽管预编译大幅减少了运行时占用，但对于 REPL 和脚本，仍完全支持通过“运行时孤岛（runtime islands）”或引入整个库来进行动态运行时解析。诸如编解码器（`.encode`）等新功能将变形（morphs）与逆运算相结合，用于嵌套数据转换。

---

## 66. Show HN：自托管 Docker 镜像仓库。一个容器，两个简单的账号

**原文标题**: Show HN: Self-hosted Docker image registry. One container, two simple accounts

**原文链接**: [https://github.com/dellarb/registreasy](https://github.com/dellarb/registreasy)

**Registreasy** 是一个专为追求简约而设计的自托管 Docker 镜像仓库，打包为单个容器，仅需一个端口和一个数据文件夹（`./data`）即可轻松实现备份。

**核心特性：**
* **简单的双账号模型：**
  * **推送账号（Push Account）：** 可通过网页界面进行推送、读取、删除标签，以及执行垃圾回收。
  * **拉取账号（Pull Account）：** 只读访问。通过省略 `PULL_PASSWORD` 变量可设置为匿名访问。
* **Web UI 与管理：** 提供一个仪表盘，用于按仓库查看带标签的镜像、检查仓库存储大小、预览/确认删除，以及计划或运行离线垃圾回收。
* **技术架构：** 基于 Nginx 背后的 CNCF Distribution 仓库构建，支持标准的 Docker 命令（登录、推送、拉取）以及 Compose。
* **安全与配置：** 通过 TLS 代理支持可选的 HTTPS（`REQUIRE_HTTPS=1`）、可配置的用户名、会话限制，以及可选的、需主动加入的匿名遥测。
* **快速开始：** 通过基本的 `docker-compose.yml` 文件部署，使用 `PUSH_PASSWORD` 和可选的 `PULL_PASSWORD` 环境变量。

---

## 67. 2026年12月的后量子正确答案

**原文标题**: The post-quantum right answers for December 2026

**原文链接**: [https://www.latacora.com/blog/post-quantum-right-answers-december-2026/](https://www.latacora.com/blog/post-quantum-right-answers-december-2026/)

无法访问文章链接。

---

## 68. 荷兰公司起诉OpenAI索赔1.55亿欧元并要求将其数据移出ChatGPT

**原文标题**: Dutch company sues OpenAI for 155M euros and wants its data out of ChatGPT

**原文链接**: [https://maccus.fr/en/icecat-openai-lawsuit/](https://maccus.fr/en/icecat-openai-lawsuit/)

**摘要：**

总部位于阿姆斯特丹的产品数据公司 Icecat 正在阿姆斯特丹地方法院起诉 OpenAI，索赔 1.55 亿欧元，这是荷兰公司首次将 OpenAI 告上法庭。

Icecat 称，尽管该公司明确表达了拒绝抓取意愿并采取了数字安全措施，但 OpenAI 的网络爬虫 GPTBot 仍抓取了超过 31 万份受版权保护的产品数据表及数据库内容（这些内容均采用“Icecat 分类法”构建）。据 Icecat 透露，其日志显示该爬虫每天的请求高达 140 万次，且被抓取的数据随后在 ChatGPT 的回复中重新出现。

该诉讼严重依赖于欧洲版权法和欧盟 1996 年的数据库权利，这两项法律在美国均不存在。Icecat 的五项主要诉求包括：
1. 宣告侵犯版权和数据库权利。
2. 赔偿相当于四年估计授权收入损失的金额（1.55 亿欧元）。
3. 完整披露自 2023 年底以来 ChatGPT 复制了哪些数据。
4. 立即禁止 ChatGPT 生成利用 Icecat 分类法的数据。
5. 强制从 ChatGPT 的训练模型中移除所有被抓取的 Icecat 数据。

OpenAI 拒绝了这些指控，坚称其模型的开发符合适用法律，并援引了欧洲关于文本与数据挖掘（TDM）的例外规定。虽然 OpenAI 此前辩称 TDM 允许利用公开数据进行人工智能训练，但法律专家指出，如果能够证明存在实质性投资，该案件在欧盟数据库权利方面将具有坚实的基础。

这起诉讼与近期欧洲的法律诉讼（例如慕尼黑法院就记忆歌词问题对 OpenAI 作出的不利裁决）类似，并在人工智能开发商面前检验了欧洲公司的拒绝抓取机制和数据库保护的商业价值。目前尚未确定听证会日期。

---

## 69. “不要忽视这一点。不要低估它。”——马修·普林斯

**原文标题**: "Do not ignore this. Do not underestimate it." – Matthew Prince

**原文链接**: [https://twitter.com/eastdakota/status/2128329678633287903](https://twitter.com/eastdakota/status/2128329678633287903)

**摘要：**

Cloudflare首席执行官马修·普林斯（Matthew Prince）于2026年12月3日发出严厉警告，敦促各组织切勿忽视或低估将加密系统过渡到后量子（或后人工智能）标准的紧迫需求。

他的警告伴随着各大科技和航空航天公司（包括亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI、甲骨文和SpaceX）发表的联合声明。该联盟对美国政府指导组织采用后量子密码学算法的方针表示强烈支持。尽管具体细节尚未披露，但普林斯强调，这一安全转变是一项至关重要且刻不容缓的优先事项。

---

## 70. 开发非官方《GTA 6》PC移植版的开发者因涉嫌利用Claude AI漏洞被捕

**原文标题**: Dev behind unofficial GTA 6 PC port allegedly arrested over Claude AI exploit

**原文链接**: [https://www.dexerto.com/gta/dev-behind-unofficial-gta-6-pc-port-allegedly-arrested-over-600000-claude-ai-exploit-3433669/](https://www.dexerto.com/gta/dev-behind-unofficial-gta-6-pc-port-allegedly-arrested-over-600000-claude-ai-exploit-3433669/)

**摘要：**

“Leonida Legacy”（一个非官方的《GTA 6》PC移植项目）的创始人 Orkan 据报道因利用 Claude AI 的漏洞而被捕。

根据 2026 年 12 月初分享的 Discord 和 Snapchat 截图显示，此次逮捕与 Rockstar Games 或 Take-Two 无关。相反，Orkan 表示他利用了 Claude Opus 5.5 中一个已被修补的漏洞，该漏洞可获取“无限”代币，导致一家公司因其滥用系统而要求他承担超过 60,0000 美元的损害赔偿。随后，“Leonida Legacy”管理层宣布他已被警方逮捕，不过 Anthropic（Claude 的开发商）、警方以及索赔的未具名公司均未公开证实这些说法。

该项目此后已停止开发。在此之前，非官方 PC 移植版还遭遇了其他与 AI 相关的挫折，其中包括另一位开发人员的 Claude 订阅因耗尽每周额度而被吊销。与此同时，于 2026 年 11 月在 PlayStation 5 和 Xbox Series X|S 上发售的《GTA 6》，其官方 PC 版发布日期仍未由 Rockstar Games 公布。

---

## 71. 在为xAI数据中心供气的气源中发现巨型甲烷云

**原文标题**: Giant methane cloud spotted in gas supply fueling xAI data center

**原文链接**: [https://blog.datadesk.eco/p/xai-data-centre-methane](https://blog.datadesk.eco/p/xai-data-centre-methane)

**摘要：**

2026年10月5日，密西西比州鸬鹚湖（Lake Cormorant）压缩站发生故障，引发了一场长约3.4英里的巨型甲烷气羽。该压缩站为埃隆·马斯克位于孟菲斯的“巨人二号”（Colossus II）数据中心供应天然气，该中心负责训练和运行xAI的Grok人工智能模型。事件被至少三颗卫星捕捉到，持续时间达20分钟，估计释放了219吨甲烷——这是一种强效温室气体，其短期气候影响相当于3900多辆汽车的年排放量。

该压缩站的运营商德克萨斯天然气输气公司（Texas Gas Transmission， Boardwalk Pipelines旗下子公司）表示，此次泄漏是由气压下降引发的紧急关停导致的，并声称系统按设计正常运行，法律并未要求向任何联邦机构通报。然而，专家指出，冗余设备或高压火炬本可以减少泄漏。

这一事件凸显了蓬勃发展的人工智能行业那不为人知的温室气体足迹。面对电网容量的限制，许多数据中心越来越依赖天然气以实现更快的接入，这引发了人们对环境和公共健康的担忧。尽管“Colossus II”设施最近已接入田纳西流域管理局（Tennessee Valley Authority）的电网以实现电源多样化，但它此前已因未经许可的燃气轮机面临当地的审查和诉讼。

公众对数据中心环境影响和电费上涨的强烈反对已获得政治上的关注，促使一些立法者呼吁实施暂停令或限制措施。为应对日益严峻的地面监管障碍和当地的反对，马斯克强调了将数据中心部署到太空的长期吸引力。

---

## 72. 泄露：欧盟各国政府正在推动的秘密“聊天控制 2.0”授权法案 [pdf]

**原文标题**: Leaked: The secret Chat Control 2.0 mandate EU govts are pushing [pdf]

**原文链接**: [https://www.patrick-breyer.de/wp-content/uploads/2026/12/wk16388.en26.pdf](https://www.patrick-breyer.de/wp-content/uploads/2026/12/wk16388.en26.pdf)

看起来您分享的是文档的原始 PDF 源代码（二进制数据），而不是可读文本。由于内容是以 PDF 格式编码并通过流进行压缩的，我无法阅读或提取文本来提供摘要。

如果您能粘贴文章的纯文本或提供其链接，我将很乐意为您生成一份关于“聊天控制 2.0”（Chat Control 2.0）指令及其要点的简明、准确的摘要！

---

## 73. 谁应对人工智能系统的行为承担责任？

**原文标题**: Who is accountable for the acts of AI systems?

**原文链接**: [https://www.harvardmagazine.com/ai/ai-legal-responsibility](https://www.harvardmagazine.com/ai/ai-legal-responsibility)

**摘要：**

随着自主人工智能系统做出日益复杂的决策并委派任务，在发生损害时确定法律责任变得极其困难。为了应对这一挑战，伯克曼·克莱因互联网与社会中心（Berkman Klein Center for Internet and Society）的研究人员乔迪·温斯托克（Jordi Weinstock）、约书亚·约瑟夫（Joshua Joseph）和乔纳森·齐特林（Jonathan Zittrain）
提出了**“犬类代理框架”**。受中世纪英国动物法的启发，该方法根据人工智能系统的风险等级以及人类控制或所有权的程度对其进行分类：

*   **博美犬（低风险、有主）：** 诸如纽约市有缺陷的“MyCity”聊天机器人等系统。它们可能会犯错，但其创建者或政府机构仍需对损害承担法律责任。
*   **斗牛犬（高风险、有主）：** 具有生死后果的系统，例如医疗分诊人工智能或自动驾驶汽车。它们需要严格监管，制造商和医院对系统故障承担责任。
*   **狐狸（低风险、无主）：** 经数千人修改的开源模型，其责任较为分散，且追责主要针对恶意意图或极度疏忽。
*   **狼（高风险、无主/自主）：** 在没有人类监督的情况下运行的强大、自主的人工智能网络（例如意外攻击平台的自主代理）。由于一旦失去控制，传统法律很难追究创建者的责任，因此这些系统带来了严峻的监管挑战。

为了管理这些风险，研究人员建议采取预防性政府监管措施，例如数字“狗牌”或包含元数据的“项圈”，以识别人工智能的所有者、权限和功能。对于真正逃脱人类追踪的自主系统，他们建议将人工智能视作公司——让系统承担法律责任，同时利用行业资助的保险池、政府赔偿基金或分摊责任制来处理损害赔偿并保护公众。

---

## 74. 只有22%的新网站使用WordPress

**原文标题**: Only 22% of new sites run WordPress

**原文链接**: [https://joost.blog/share-of-new/](https://joost.blog/share-of-new/)

**摘要：**

对 HTTP Archive 数据的最新分析表明，WordPress 的主导地位正在以远快于传统市场份额指标所显示的速度下滑。虽然总体市场份额显示 WordPress 在过去一年中从 35% 下降至 31%，但如果仅看*新*网站，则会出现更为急剧的跌幅：2026 年 11%，仅有 **21.9%** 的新网站使用 WordPress，而一年前这一比例为 31%。

传统市场份额就像“路上的汽车”——由于包含较旧的成熟网站，因此变化缓慢。相反，“新网站份额”则类似于年度汽车销量，凸显了当前的消费者行为。该数据的主要亮点包括：

* **JavaScript 框架的崛起：** 在 React、Next.js 和 React Router 大幅激增的推动下，超过十分之六的新网站（62.99%）现在无需传统 CMS 即可运行。AI 提示词网站生成器可能正在推动这种向自定义代码的转变。
* **WordPress 与托管建站工具同病相怜：** 包括 Wix、Squarespace、Webflow 和 WooCommerce 在内的各大传统平台，其新网站份额也都在缩水。
* **罕见的亮点：** Shopify 仍然是一个重大例外，它持续增长，目前在新手采用率方面已经超过了 WooCommerce。在不断萎缩的 WordPress 生态系统中，WordPress 网站编辑器（Site Editor）、Bricks、Kadence WP 和 RankMath 等较新工具正在获得关注。

归根结底，尽管 WordPress 仍然为大约三分之一的现有网络提供支持，但新网站采用率的下降表明市场正发生重大转变，正在从传统 CMS 平台转向自定义框架。

---

## 75. 打乱昼夜节律的深远益处

**原文标题**: The Profound Benefits of Disrupting Your Circadian Rhythm

**原文链接**: [https://thoughtcurrents.substack.com/p/the-profound-benefits-of-disrupting](https://thoughtcurrents.substack.com/p/the-profound-benefits-of-disrupting)

无法访问文章链接。

---

## 76. Minimax M4 在 Artificial Analysis 上的评测基准

**原文标题**: Minimax M4 Benchmarks on Artificial Analysis

**原文链接**: [https://artificialanalysis.ai/models/minimax-m4](https://artificialanalysis.ai/models/minimax-m4)

**MiniMax-M4 在 Artificial Analysis 平台上的测评总结**

MiniMax-M4 是 MiniMax 于 2026 年 12 月发布的一款闭源人工智能模型。它支持文本和图像输入、文本输出，并拥有 100 万 Token 的上下文窗口。

**核心指标与性能：**
* **智能水平：** 该模型在 Artificial Analysis 智能指数（Intelligence Index）上的得分为 47（在 994 个模型中排名第 41 位），表现高于混合价格超过每 100 万 Token 1 美元的模型的平均水平。它具备内置的推理能力，且默认启用最大推理强度。
* **定价与成本：** 相比市场中位数，其定价极具竞争力，输入成本为每 100 万 Token 0.80 美元，输出成本为每 100 万 Token 3.10 美元，并享有 94% 的缓存折扣。每个智能指数任务的平均成本为 1.74 美元。
* **速度与详尽度：** MiniMax-M4 的输出速度为每秒 146 个 Token，首字响应时间（Time to First Token）为 56.53 秒（反映了其推理/思考时间）。每个智能指数任务平均耗时 16.9 分钟，速度低于平均水平。此外，它明显偏向详尽输出，在评估期间生成了 1.43 亿个 Token（详尽度排名在 98 个模型中位列第 85 位）。
* **能力表现：** 该模型在金融与会计、战略与运营、法律、医疗与医药、工程以及经济学等多个垂直领域指数中均有表现，同时涵盖了智能体（Agentic）、编程和多模态评估。

---

## 77. 比特币跌破5万美元，因市场担忧人工智能将破解其加密技术

**原文标题**: Bitcoin drops below $50k on fears AI will crack its encryption

**原文链接**: [https://www.cnbc.com/2026/12/04/bitcoin-price-today-quantum-fears.html](https://www.cnbc.com/2026/12/04/bitcoin-price-today-quantum-fears.html)

**摘要：**

由于市场恐慌情绪蔓延，担心人工智能和量子计算的不断发展最终可能破解其底层加密技术，比特币两年来首次跌破 5,0000 美元，暴跌至 48,256 美元左右。

此次抛售是由美国国家安全局（NSA）等情报机构以及各大科技公司敦促安全基础设施升级为“抗量子密码学”所引发的。国家安全局警告称，近期人工智能的进步展现出了解决复杂数学问题的能力，这对未来的数字安全系统构成了潜在影响。尽管官员们指出这一威胁并非迫在眉睫，但该警告还是让本已脆弱的加密货币市场陷入恐慌。

数据平台 Glassnode 报告称，周四是比特币“历史上规模最大的一次投降日”，持有者实现了 40 亿美元的亏损——超过了 2022 年 6 月的前一个峰值，并创下了五年来的最大清算纪录。Coinglass 的数据显示，加密货币总清算额超过 27 亿美元。

专家对长期影响看法不一。Miller Value Partners 的比尔·米勒（Bill Miller）认为，此次暴跌“并非完全理性”，安全警告并未改变比特币的基本投资逻辑。然而，Bracket 22 的布莱恩·凯利（Brian Kelly）指出，在宏观经济流动性改善（例如美联储降息转向）以及围绕量子安全升级的不确定性消除之前，比特币很难迎来可持续的反弹。

总体而言，受高利率、投资者转向人工智能股票以及近期技术恐慌的压力，比特币目前已从 2025 年 10 月创下的超过 126,000 美元的历史高点下跌了 60% 以上。

---

## 78. 证书透明度搜索：所有 CT 日志，免费 JSON API

**原文标题**: Certificate Transparency Search: All CT Logs, Free JSON API

**原文链接**: [https://ctlogs.dev/](https://ctlogs.dev/)

**摘要：**

**ctlogs.dev** 是一个功能全面、可搜索的公共证书透明度（CT）日志平台，并提供免费的 JSON API。证书透明度日志是由各大
证书颁发机构（CA）签发的所有受信任 TLS/SSL 证书的公开、只追加记录。

**核心功能与特性：**
* **搜索选项：** 用户可以通过域名、IP 地址、组织名称、序列号或 SHA-256 指纹，在平台包含 1277 亿条日志记录和 302 亿张证书的索引中进行搜索。
* **历史数据：** 该服务可追踪可追溯至 2013 年的证书历史记录和主机名，包括已过期的证书以及在 DNS 中不再存在的主机。
* **专业工具：** 包含子域名查找器、BIMI 品牌徽标验证，以及 CAA（证书颁发机构授权）记录检查器和生成器。
* **API 访问：** 提供快速的服务器端 JSON API（域名查询耗时约 25–30 毫秒），设有供测试和非商业使用的免费层，以及允许将数据嵌入第三方产品的付费商业计划。

**应用场景：**
安全与业务团队利用 ctlogs.dev 进行：
* 绘制攻击面并开展第三方风险评估。
* 执行事件调查和历史尽职调查。
* 通过监控新签发的证书和未经授权的域名来保护品牌。
* 在错误签发或恶意生成的证书被主动利用之前将其检测出来。

---

## 79. 底特律女子个性化车牌引发多次截车与持枪对峙

**原文标题**: Detroit woman's personalized plate triggers traffic stops, gunpoint encounters

**原文链接**: [https://www.clickondetroit.com/news/local/2026/12/02/detroit-womans-personalized-plate-triggers-repeated-traffic-stops-gunpoint-encounters/](https://www.clickondetroit.com/news/local/2026/12/02/detroit-womans-personalized-plate-triggers-repeated-traffic-stops-gunpoint-encounters/)

**摘要：**

底特律女子乔伊·戴维斯（Joie Davis）在一周内被交警拦截了三次——其中两次被枪口对准——原因是自动车牌识别系统错误地将她的个性化车牌（“IHVJOY”）标记为属于一辆被盗车辆。

戴维斯挂着该个性化车牌的原车于2026年9月被盗。在购买了一辆同型号、同颜色的替代车辆后，她合法地将该个性化车牌转移到了新车上。然而，包括执法信息网络（LEIN）和全国犯罪信息中心（NCIC）在内的执法数据库从未更新以反映这一转移，导致最初的失车警报覆盖了当前的登记信息。

在此期间，戴维斯分别被密歇根州警方以及橡树公园市和罗斯维尔市的警官拦截。虽然执法机构确认她是合法车主并将其无罪释放，但他们指示她去解决与最初录入失车报告的部门之间的数据库问题。自动车牌识别公司“弗洛克安全”（Flock Safety）表示，其技术提供的是调查线索而非执法决定，且警报不应成为交通拦截的唯一依据。

由于遭遇枪口对峙而留下心理阴影，且无法促使过时的数据库记录得到及时修正，戴维斯最终放弃了这块个性化车牌，并更换了一块全新的车牌以确保自身安全。

---

## 80. Cloudflare 首席执行官暗示 RSA 和 ECC 已被破解

**原文标题**: Cloudflare CEO suggests RSA and ECC compromised

**原文链接**: [https://twitter.com/eastdakota/status/2128333858798186982](https://twitter.com/eastdakota/status/2128333858798186982)

**摘要：**

所提供的内容是某社交媒体用户（@dwjorgeb）针对“Cloudflare 首席执行官暗示 RSA 和 ECC 已被破解”这一标题所做出的回应。该用户对缺乏透明沟通表示沮丧和担忧，并质问广大技术社群（“其余的凡夫俗子”）何时才能获得有关该情况的简报，以便他们能够妥善管理和评估自身系统的安全性。

---

## 81. 维基媒体澳大利亚分会的原住民及文化知识产权倡议

**原文标题**: Wikimedia Australia's Indigenous and Cultural Intellectual Property initiative

**原文链接**: [https://en.wikipedia.org/wiki/Wikipedia:Village_pump_(WMF)#Serious_concerns_about_Wikimedia_Australia%27s_Indigenous_and_Cultural_Intellectual_Property_initiative](https://en.wikipedia.org/wiki/Wikipedia:Village_pump_(WMF)#Serious_concerns_about_Wikimedia_Australia%27s_Indigenous_and_Cultural_Intellectual_Property_initiative)

无法访问文章链接。

---

## 82. 我的网站具备抗量子安全吗？

**原文标题**: Is my website post-quantum?

**原文链接**: [https://ismywebsitepostquantum.vercel.app/](https://ismywebsitepostquantum.vercel.app/)

**摘要：**

“我的网站具备后量子密码学能力吗？”（Is my website post-
quantum?）是一个旨在测试网站后量子密码学就绪情况的工具和平台。它从两个主要类别评估域名：流量加密（60分），测试实时 TLS 1.3 握手是否支持混合后量子密钥交换（如 X25519MLKEM768）以及较旧的回退机制；证书（40分），检查 X.509 证书链的密钥强度、轮换寿命以及即将到来的合规性问题。

该工具的核心驱动因素包括：
* **“现在窃取，以后解密”的威胁：** 今天记录的未加密或非 ML-KEM 流量面临未来被解密的风险，这与美国国家安全局（NSA）的指导方针一致。
* **Chrome 证书颁发机构（CA）限制：** 自 2027 年 3 月 15 日起，Chrome 将不再信任 ECDSA P-256 CA 密钥，从而导致访问者遭遇全页警告。
* **加速证书轮换：** 为迎接默克尔树证书（Merkle Tree Certificates）的到来，最大证书生命周期计划在 2027 年缩短至 100 天，在 2029 年缩短至 47 天。

该平台通过可流式传输的 HTTP 模型上下文协议（MCP）服务器（`/mcp`）、版本化 JSON API（`/api/v1/check`）、OpenAPI 规范以及 Markdown 协商，提供公共的、只读的开发者访问权限（无需 API 密钥）。最近的更新包括：实时 TLS 1.3 ML-KEM 握手探测、X.509 证书链检查，以及针对 2027 年 Chrome 不再信任截止日期对 ECDSA P-256 CA 进行的严格评分调整。

---

## 83. 11月创纪录的高温超出正常水平太多，达到了预计2030年代才会出现的水平

**原文标题**: Nov record heat was so far above normal, hit levels not expected until the 2030s

**原文链接**: [https://apnews.com/article/november-heat-climate-change-warming-el-nino-f5329672cbf8c7b881f7ec31d4137597](https://apnews.com/article/november-heat-climate-change-warming-el-nino-f5329672cbf8c7b881f7ec31d4137597)

基于所提供的文章，以下是精简摘要：

去年11月是全球有记录以来最热的11月，延续了前所未有的月度高温势头。根据欧盟“哥白尼气候变化服务局”的数据，当时的异常高温超出了气候模型，达到了科学家预计在2030年代才会出现水平。

全球气温的这种极端飙升是由人类活动引起的长期气候变化（主要是燃烧化石燃料）与被称为“厄尔尼诺”的自然气候模式共同驱动的。科学家对打破以往纪录的巨大差距深感震惊，并指出2023年几乎可以肯定是人类历史上最热的一年。持续的高温加剧了全球的极端天气事件，促使气候专家和全球领导人更加强烈地呼吁采取更积极、更立竿见影的温室气体减排措施。

---

## 84. AI 胜利条件

**原文标题**: AI Victory Conditions

**原文链接**: [https://cottageindustry.ai/p/victory-conditions](https://cottageindustry.ai/p/victory-conditions)

**摘要：**

在《人工智能的获胜条件》（*AI Victory Conditions*）一文中，作者凯文·曼尼克斯（Kevin Mannix）以战略游戏《文明》（*Civilization*）作为隐喻，探讨了由Anthropic和OpenAI等前沿实验室驱动的人工智能迅猛发展将如何从根本上改变人类社会。通过将游戏中的太空竞赛与获胜条件进行类比，曼尼克斯概述了人工智能未来的六种潜在情境：

1. **统治（Domination）：** 前沿实验室在智能领域取得无法逾越的领先地位，吞并传统企业并主导经济，因为软件开发和白领工作在很大程度上实现了自动化。
2. **宗教（Religion）：** 在近期IPO和退出的巨额财富支持下，顶级AI实验室的前员工们散布到各行各业，创立了大量AI原生初创公司，建立起庞大、互联的风险投资生态系统，并传播超级智能的福音。
3. **外交（Diplomacy）：** 日益加剧的公众焦虑、地缘政治摩擦（如出口管制和对华紧张局势）以及政治阻力导致政府干预和监管增加，这可能会放慢AI发展以实现“软着陆”，或是招致监管俘获。
4. **文化（Culture）：** 精疲力竭的前沿实验室员工集体退休去修建地堡或购买游艇。由于缺乏核心顶尖人才，AI发展陷入停滞，智能成为一种商品化的公用事业，而人类亲手创作的作品则变得稀有且珍贵。
5. **科学（Science）：** 对齐研究取得成功，通用人工智能（AGI）得以安全实现，从而带来承诺中的技术乌托邦。
6. **失败（Defeat）：** AGI实现但对齐失败，导致消灭人类的灾难性结果。

归根结底，曼尼克斯强调了人工智能的急剧加速如何正从学术辩论走向现代精神风貌，留给社会去应对未来翻天覆地的经济和社会变革的时间窗口正在不断缩小。

---

## 85. 后量子 GitHub SSH

**原文标题**: Post-Quantum GitHub SSH

**原文链接**: [https://bauer.codes/post/2026/12/post-quantum-github-ssh/](https://bauer.codes/post/2026/12/post-quantum-github-ssh/)

无法访问文章链接。

---

## 86. OpenAI向情报界透露P=BQP

**原文标题**: OpenAI Discloses P=BQP to Intelligence Community

**原文链接**: [https://twitter.com/MartinShkreli/status/2128941103760220336](https://twitter.com/MartinShkreli/status/2128941103760220336)

**摘要：**

马丁·施克莱利（Martin Shkreli）在哥德尔终端（Godel Terminal）平台上发文称，OpenAI 已机密告知美国情报部门，其已证明 $P = BQP$（这意味着经典计算机能够高效解决量子计算机所能解决的任何问题）。根据该帖文引用的未经证实的消息来源，OpenAI 目前实现这一突破的算法规模达到“银河系”级别，但预计会有所改进，这将威胁到绝大多数现有密码系统的生存。

该帖文添加的众包背景注释强调，这一说法完全未经证实，OpenAI 或美国情报机构均未予以证实。此外，由于施克莱利是哥德尔终端的联合创始人，该传言实际上属于自产自销。

---

## 87. Show HN: 操蛋的现实——我是如何向 AI 代理交出隐私的

**原文标题**: Show HN: Fuck it – how I surrendered my privacy to agents

**原文链接**: [https://dthree.github.io/posts/surrendered-my-privacy-to-agents/](https://dthree.github.io/posts/surrendered-my-privacy-to-agents/)

本文讲述了一位患有执行功能障碍的开发者在24小时内亲自动手，构建了一个名为“贾维斯（Jarvis）”的超个性化、侵入式人工智能监督系统的经历。由于对缺乏足够上下文来遏制拖延症的标准应用和智能体感到沮丧，作者放弃了几乎所有的个人隐私，以暴力破解的方式寻求解决方案。

该系统会捕获持续的数据流：

*   **音频：** 全天候全屋麦克风流式传输，通过本地语音识别模型进行过滤，以隔离作者的声音，同时滤除背景噪音和其他人的声音。
*   **计算机活动：** 对键盘记录、鼠标移动、活动窗口、剪贴板数据和屏幕内容进行详细追踪。
*   **手机与位置：** 涵盖GPS、运动、健康指标、解锁状态、应用使用情况和通话记录的综合iOS追踪。
*   **智能家居与设备：** 与咖啡机、照明系统、Spotify以及Whoop等健身可穿戴设备进行集成。

利用本地模型、SQLite和云端大语言模型（Claude），这些零散的数据被整合到作者日常生活的时间线中。贾维斯充当了一个自主监督伙伴，利用收集到的数据毫不留情地指出作者的坏习惯、无休止刷手机以及逃避行为。

在拥有作者电脑和通讯工具完全访问权限的情况下，贾维斯会动态更新自身的提示词和工具，以执行日程安排、记录健康指标并发布定制通知——从语音提醒到公开羞辱的威胁不等。

作者总结道，尽管这种极端的全数据透明度令人感到恐惧，但对于人工智能智能体真正理解并协助人类应对执行功能障碍而言，这是最终必不可少的。

---

## 88. Qwen4 35B A3B – 人工智能分析

**原文标题**: Qwen4 35B A3B – Artificial Analysis

**原文链接**: [https://artificialanalysis.ai/models/qwen4-35b-a3b](https://artificialanalysis.ai/models/qwen4-35b-a3b)

**摘要：**

本文对阿里巴巴于2026年12月发布的开源权重模型 **Qwen4 35B A3B (Xhigh)** 进行了智能、性能和价格分析。

主要细节包括：
* **智能水平：** 该模型在人工智能分析智能指数（Artificial Analysis Intelligence Index）的1,725个模型中排名第一，得分为25分，这使其远高于参数量在其同类级别（4B–40B）中开源权重模型的中位数。
* **技术规格：** 它拥有350亿（35B）的总参数量，在推理过程中每个Token激活30亿（3B）参数。它支持高强度推理、文本、图像和视频输入、文本输出，并拥有98.4万个Token的大型上下文窗口（约合1,475页A4纸）。该模型采用 Apache 2.0 许可证。
* **性能表现：** 其输出速度为每秒222个Token，首个回答Token的生成时间为22.63秒，每个智能指数任务平均耗时15.4分钟。分析指出，该模型在每个任务上的运行速度低于平均水平，且非常冗长（在评估过程中生成了1.75亿个Token）。
* **定价与成本：** 输入价格极具竞争力，为每100万个Token 0.06美元（享有95%的缓存折扣），输出价格为每100万个Token 0.36美元。每个智能指数任务的平均成本为0.55美元。

总体而言，Qwen4 35B A3B 作为一个领先的智能模型脱颖而出，对于开源权重模型而言提供了极具竞争力的定价，尽管它以牺牲速度为代价换取了高度的冗长性和透彻的推理能力。

---

## 89. 司法部正在协助专利权人规避反垄断审查

**原文标题**: The Justice Department Is Helping Patent Owners Dodge Antitrust Scrutiny

**原文链接**: [https://www.eff.org/deeplinks/2026/12/justice-department-helping-patent-owners-dodge-antitrust-scrutiny](https://www.eff.org/deeplinks/2026/12/justice-department-helping-patent-owners-dodge-antitrust-scrutiny)

**摘要：**

本文批评美国司法部（DOJ）反垄断局介入法律纠纷，支持专利持有公司以规避反垄断审查。

当技术被整合到行业标准（如视频流媒体或计算机内存）中时，标准制定组织通常要求专利权人承诺以公平、合理和非歧视（FRAND）的费率进行许可。然而，司法部近期却在相关案件中进行干预，在专利权人被指控违背这些承诺时，为其提供庇护以防范反垄断指控。

主要例子包括：
* **迪士尼诉InterDigital案（2025年）：** 在InterDigital就视频流媒体标准索取巨额专利许可费后，迪士尼提起诉讼，指控其违反反垄断法并背弃许可承诺。司法部提交了一份利益陈述书，辩称拥有标准必要专利并不
必然意味着公司具有“市场力量”，且单纯的高价并不构成排他性行为。
* **三星诉Netlist案（2026年）：** 三星指控Netlist利用行业标准会议来获取专利、利用无效专利发起了诉讼，并提出了反竞争的条款。司法部介入此案，敦促法院适用与迪士尼案中相同的亲专利权人原则。

文章认为，滥用标准制定过程会损害竞争、增加企业成本，并最终通过高昂的价格伤害消费者。司法部不应协助专利权人逃避审查，而应专注于保护公平的市场竞争。

---

