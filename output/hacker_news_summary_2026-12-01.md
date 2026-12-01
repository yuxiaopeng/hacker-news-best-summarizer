# Hacker News 热门文章摘要 (2026-12-01)

这是今日 [Hacker News](https://news.ycombinator.com/) 上最热门的文章摘要。

## 1. 有人反映Claude会破坏任何机器学习相关的项目/任务。

**原文标题**: People report Claude sabotages any ML-related projects/tasks

**原文链接**: [https://www.reddit.com/r/ClaudeCode/comments/1y73h5x/claude_isnt_just_refusing_ml_work_anymore_people/](https://www.reddit.com/r/ClaudeCode/comments/1y73h5x/claude_isnt_just_refusing_ml_work_anymore_people/)

无法访问文章链接。

---

## 2. 我为什么不能卖给你1欧元邮箱

**原文标题**: Why I can't sell you a €1 email inbox

**原文链接**: [https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/)

本文“我为何无法向你出售一个1欧元的电子邮件收件箱”解释了提供可靠电子邮件服务所涉及的巨额成本和复杂性，使得每月1欧元的价格点难以维持。作者Jannis详细阐述了除了简单服务器之外，所需的众多后端服务和基础设施。

驱动成本上升的关键组成部分包括：
*   **存储：** 虽然基本数据存储成本低廉，但电子邮件存储需要高可用性、冗余和快速访问，增加了复杂性。
*   **计算：** 服务器用于接收、发送和处理电子邮件（如垃圾邮件过滤）。
*   **带宽：** 处理电子邮件流量，特别是带附件的，会消耗大量带宽。
*   **数据库：** 对于管理用户、邮箱、垃圾邮件过滤器和其他配置至关重要。
*   **安全：** 实施强大的安全措施（反垃圾邮件、反恶意软件、DDoS防护、SPF/DKIM/DMARC）至关重要且资源密集。
*   **DNS：** 用于邮件路由的域名系统管理。
*   **监控与日志：** 对于识别问题和确保服务健康至关重要。
*   **备份与灾难恢复：** 对于数据完整性和业务连续性至关重要。
*   **软件许可：** 用于各种后端工具和操作系统。
*   **人工：** 设置、维护、更新和客户支持需要高技能工程师，这是一项重要的经常性成本。

即使暂时不考虑利润、法律成本和客户支持，原始的基础设施和人工成本也很快就会超过每用户每月几欧元。一个1欧元的电子邮件收件箱是不现实的，因为它会损害可靠性、安全性或隐私，而这些对于如此关键的通信工具来说都是不可接受的。作者强调，电子邮件是一个复杂的分布式系统，而非一个简单的静态服务。

---

## 3. 被谷歌封了？

**原文标题**: Banned from Google?

**原文链接**: [https://bannedfromgoogle.com/](https://bannedfromgoogle.com/)

这篇文章，标题为“被谷歌封禁了？”，简要介绍了用户可能被禁止使用谷歌服务的情况。其内容指出存在一份“完整指南”，概述了针对此情况的“恢复步骤”。然而，所提供的文本仅作为引言或标题，并不包含实际的恢复步骤或详细指南本身。

---

## 4. Nvdriver 是一个独立开发的开源 Rust Linux 内核驱动程序，用于英伟达 GPU。

**原文标题**: Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs

**原文链接**: [https://github.com/QuixiAI/nvdriver](https://github.com/QuixiAI/nvdriver)

`nvdriver` (nvidia_rs.ko) 是一个洁净室实现的、开源的 Rust Linux 内核驱动，适用于 NVIDIA GPU，作为专有驱动的直接替代品。它提供完整的硬件控制，与未修改的 NVIDIA 用户空间（CUDA、PyTorch、nvidia-smi 等）以及原版配套内核模块无缝协作。

一个主要优势是移除了 NVIDIA 的人为软件限制。这解锁了诸如所有 GPU 层级的 PCIe & BAR1 P2P、默认可调整大小的 BAR1、GPUDirect RDMA、不受限制的 NVENC 会话、CMP 矿卡的全计算能力、Ada Lovelace Tensor Core 解锁、非特权硬件性能分析，以及无需管理程序或 vGPU 允许列表即可动态切换 ECC 等功能。

`nvdriver` 提供了显著的性能提升，尤其将 Tesla V100 HBM2 显存频率提升至 1107 MHz（V100S 规格），从而使显存带宽增加 26.2%（每块 V100 达到 1,041.7 GB/s）。它还具有动态 P0 GPU 提升，并通过 `nvidia-smi` 和原生 Linux hwmon 暴露实时硬件遥测数据，且时钟可在运行时调节。

基于 `#![no_std]` Rust 和严格的内核规范构建，它支持从 Maxwell 到 Blackwell 和 Rubin 的 GPU，包括 GSP 之前和现代的 GSP-RM 架构，适用于 x86_64 和 ARM64 平台。基准测试显示，与专有驱动相比，性能更优，在 V100s 上的 PyTorch STREAM Triad 中提升 26.8%，在 llama.cpp 提示评估中提升 12.3%。它已在 8 块 GPU 的 Tesla V100 配置上进行验证，实现了 8.33 TB/s 的 HBM2 总带宽，并通过了全面的 CUDA 等效性检查。可自定义的模块选项包括用于 HBM2 时钟控制的 `v100_hbm_ndiv` 和用于动态 BAR1 P2P 的 `dyn_bar1_p2p`。

---

## 5. 谷歌反重力 ACP 使用“custom-agent”每令牌消耗4倍配额。

**原文标题**: Google Antigravity ACP using "custom-agent" consumes 4x quota per token

**原文链接**: [https://github.com/google-antigravity/antigravity-cli/issues/1890](https://github.com/google-antigravity/antigravity-cli/issues/1890)

一个GitHub问题详细说明，使用Google Antigravity CLI (agy) 1.5.17 版的自定义代理，其Gemini配额消耗显著增加。

由 `mascarenhas` 提交的错误报告指出，运行 `agy acp --agent <custom-agent>` 现在消耗的每token每周和5小时Gemini配额是 1.5.16 版或使用默认代理时的 **四倍 (4x)**。详细的复现步骤和经验数据证实了自定义代理的这一 4.00 倍乘数，而默认代理在所有版本中都保持一致的费率。

最初该问题被报告为一个回归，但 Google 协作者 (`yaoshengzhe`) 后来澄清，这一改变是**有意为之**的。自定义代理运行的对话（包括在 `.agents/agents/*` 中定义的代理、插件代理及其子代理）现在被计为“自定义代理请求”，以更高的费率消耗配额。默认和内置代理保持不变。

为了获得标准计费费率，建议用户在不使用 `--agent` 标志的情况下运行，而是通过 `rules` (AGENTS.md/GEMINI.md) 或 `skills` 集成指令。这一公告引发了用户的强烈负面反馈，理由是缺乏事先文档和意外的成本增加。后续评论证实了该问题，并验证了使用 `SKILL.md` 配合无头 (headless) `agy -p` 来维持 1 倍配额消耗的解决方案。

---

## 6. Anthropic在理论密码分析领域取得了重大突破。

**原文标题**: Anthropic has made a major breakthrough in theoretical cryptanalysis

**原文链接**: [https://twitter.com/AndrewCurran_/status/2127127873802911864](https://twitter.com/AndrewCurran_/status/2127127873802911864)

Anthropic has made a significant theoretical breakthrough in cryptanalysis, likely involving lattice or related methods, which was presented on November 17th at a closed-door "Lattice Frontier Workshop" at MIT CSAIL. The sensitivity of the discovery was indicated by NIST specialists attending and a panel about "Anthropic results" being retitled "Discussion."

Following this, a new 21-member "Cryptography Incident Review Group," formed by all academic organizers and speakers from the MIT workshop, launched with a placeholder for a "Forthcoming statement." Anthropic engineer Steve Weis, known for using Claude to factor an RSA key, highlighted the group's existence.

Professor Vinod Vaikuntanathan, a workshop host, warned that cryptography's reliance on computationally hard problems and human inability to break systems is unsustainable as AI advances. The author interprets this to mean AI (like Claude) has significantly shifted cryptanalysis capabilities, though not yet leading to practical attacks on deployed systems. He speculates OpenAI likely has similar findings.

While current cryptography is considered "safe for now," the author emphasizes this safety is "ephemeral." He predicts "everything will be cracked," including quantum-hardened systems, urging the development of "completely new hardened systems" built by advanced AI models emerging post-2027, requiring a new "Machine Money" economy. This development must occur before open-source AI reaches frontier capabilities by November 2026. The author suggests this paradigm shift, beginning in mathematics, will extend to all fields, fundamentally remaking the world, and an announcement from the new group is expected soon as a warning.

---

## 7. Initial Assessment of Anthropic's Findings on Lattice Cryptography

**原文标题**: Initial Assessment of Anthropic's Findings on Lattice Cryptography

**原文链接**: [https://cirg.org/statements/1/](https://cirg.org/statements/1/)

生成摘要时出错

---

## 8. Google account banned due to Gemini usage?

**原文标题**: Google account banned due to Gemini usage?

**原文链接**: [https://twitter.com/complex_maths/status/2126864616538165581](https://twitter.com/complex_maths/status/2126864616538165581)

一位名叫诺亚的谷歌用户于2026年11月28日报告称其谷歌账号被封禁。此次事件，标题暗示其与Gemini的使用有关，已在其他谷歌长期用户中引起了极大的恐慌。

乔恩·克拉里克（Jon Klaric），一位使用了谷歌服务近二十年的用户，对Gemini和家庭共享方面的此类封禁表达了深刻的担忧。他将谷歌账号封禁描述为一场“灾难性事件”，这会严重扰乱他的日常生活、谋生能力和家庭财务管理，凸显了谷歌服务在用户生活中根深蒂固的整合。

克拉里克敦促谷歌通过以下方式解决这些担忧：
1. 限制Gemini相关账号封禁的“波及范围”或影响。
2. 清理并明确定义其服务条款（ToS），说明哪些行为是允许的，哪些是不允许的。
3. 降低其检测系统的敏感度，以减少误报。

他认为谷歌可能需要实施所有这些措施，以防止用户受到广泛干扰并维护信任，尤其是在推出Gemini等新型AI服务之后。

---

## 9. Cryptanalytic result from Anthropic: paper title leaked

**原文标题**: Cryptanalytic result from Anthropic: paper title leaked

**原文链接**: [https://twitter.com/justalexoki/status/2127397764250456277](https://twitter.com/justalexoki/status/2127397764250456277)

密码学家 Nadim Kobeissi (@kaepora) 宣布，他已获得 Anthropic 计划于“本周”（截至2026年11月30日）发布的一项重要密码分析成果的副本。科贝西肯定了其重要性，但他表示在 Anthropic 正式发布之前，他不会分享更多细节。

与此同时，Taoki (@justalexoki) 似乎已透露了该论文的标题：“二的幂次分圆环上小秩整数格与模格的准多项式量子算法。” 这表明在与格基密码学相关的量子算法领域取得了突破，而格基密码学是对后量子安全至关重要的领域。

---

## 10. 如果想让故障转移运作良好，就要经常演练它。

**原文标题**: If you want failover to work well, use it often

**原文链接**: [https://bencane.com/posts/2026-11-25-failover-often/](https://bencane.com/posts/2026-11-25-failover-often/)

生成摘要时出错

---

## 11. Claude and I found a dwarf planet candidate

**原文标题**: Claude and I found a dwarf planet candidate

**原文链接**: [https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate)

Joshua Wolk, aided by the Claude AI model (Fable 5.2), has discovered a dwarf planet candidate, potentially the 50th largest known object in our solar system. Initial traces of the object were found in 2025 data from the new Rubin Observatory. After a period of difficulty locating further evidence, Fable 5.2 identified a bug in the orbit code, which, once fixed, allowed them to test billions of orbits against old public telescope images.

This led to the discovery of the object in 13 archival images from 2013 to 2019, including data from the Dark Energy Camera and Canada-France-Hawaii Telescope. Combining these with the Rubin data provided a 12-year observational track. The object is estimated to be around 590 km wide (ranging from 462 to 707 km, possibly exceeding 1000 km), making it a borderline candidate for dwarf planet status, which requires an object to be massive enough to be round.

Its eccentric orbit takes 410 Earth years to complete, ranging from 32 to 79 astronomical units, currently placing it twice as far as Pluto. The object has been filed with the Minor Planet Center, awaiting an official name. Future plans include securing its designation, precise measurements of its size and shape (via stellar occultation or ALMA), and a search for moons, which would help determine its mass and density. Collaborators include Will DePue and Luke Farritor, with verification from astronomers like Mario Juric.

---

## 12. 我构建了一个LLM，其中Gemini 4将初始权重写成了代码。

**原文标题**: I built an LLM where Gemini 4 wrote the initial weights as code

**原文链接**: [https://weights-as-code.pages.dev/](https://weights-as-code.pages.dev/)

生成摘要时出错

---

## 13. Philip Emanuel Weidmann has died

**原文标题**: Philip Emanuel Weidmann has died

**原文链接**: [https://www.reddit.com/r/LocalLLaMA/comments/1y9gsrf/philip_emanuel_weidmann_developer_of_heretic/](https://www.reddit.com/r/LocalLLaMA/comments/1y9gsrf/philip_emanuel_weidmann_developer_of_heretic/)

生成摘要时出错

---

## 14. We Must Pace the Frontier, Part 2

**原文标题**: We Must Pace the Frontier, Part 2

**原文链接**: [https://darioamodei.com/post/we-must-pace-the-frontier-part-2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)

生成摘要时出错

---

## 15. Sudoku's Hidden Rule

**原文标题**: Sudoku's Hidden Rule

**原文链接**: [https://cyrusjavan.com/posts/solving-with-uniqueness/](https://cyrusjavan.com/posts/solving-with-uniqueness/)

生成摘要时出错

---

## 16. Roc version 0.1.0, eight years in the making

**原文标题**: Roc version 0.1.0, eight years in the making

**原文链接**: [https://rtfeldman.com/roc-0.1.0](https://rtfeldman.com/roc-0.1.0)

生成摘要时出错

---

## 17. “极度恐惧”：科学家自述被ICE逮捕，文件记录却清白无瑕

**原文标题**: 'Enormous fear': Scientist shares arrest by ICE despite pristine paper trail

**原文链接**: [https://www.science.org/content/article/enormous-fear-scientist-shares-arrest-ice-despite-pristine-paper-trail](https://www.science.org/content/article/enormous-fear-scientist-shares-arrest-ice-despite-pristine-paper-trail)

生成摘要时出错

---

## 18. CrowdGPT – A Collaboratively Trained AI

**原文标题**: CrowdGPT – A Collaboratively Trained AI

**原文链接**: [https://www.crowdgpt.net/](https://www.crowdgpt.net/)

生成摘要时出错

---

## 19. Post-quantum encryption adoption

**原文标题**: Post-quantum encryption adoption

**原文链接**: [https://radar.cloudflare.com/post-quantum](https://radar.cloudflare.com/post-quantum)

生成摘要时出错

---

## 20. Your family should have a shared two-factor authentication code

**原文标题**: Your family should have a shared two-factor authentication code

**原文链接**: [https://shkspr.mobi/blog/2026/11/your-family-should-have-a-shared-two-factor-authentication-code/](https://shkspr.mobi/blog/2026/11/your-family-should-have-a-shared-two-factor-authentication-code/)

生成摘要时出错

---

## 21. Best Buy Putting 4K UHD Discs Back on Store Shelves

**原文标题**: Best Buy Putting 4K UHD Discs Back on Store Shelves

**原文链接**: [https://www.mediaplaynews.com/the-odyssey-was-not-a-one-off-best-buy-putting-4k-uhd-discs-back-on-store-shelves/](https://www.mediaplaynews.com/the-odyssey-was-not-a-one-off-best-buy-putting-4k-uhd-discs-back-on-store-shelves/)

生成摘要时出错

---

## 22. Ozempic indirectly boosts fertility, causing surprise pregnancies

**原文标题**: Ozempic indirectly boosts fertility, causing surprise pregnancies

**原文链接**: [https://health.clevelandclinic.org/ozempic-babies](https://health.clevelandclinic.org/ozempic-babies)

生成摘要时出错

---

## 23. Uncovering Hidden TCP Throttling in the Linux Kernel

**原文标题**: Uncovering Hidden TCP Throttling in the Linux Kernel

**原文链接**: [https://www.cdn77.com/blog/debugging-nginx-linux-contribution](https://www.cdn77.com/blog/debugging-nginx-linux-contribution)

生成摘要时出错

---

## 24. Nvidia Seeded Pirated Books and Shared Them with Adobe, Authors Allege

**原文标题**: Nvidia Seeded Pirated Books and Shared Them with Adobe, Authors Allege

**原文链接**: [https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/](https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/)

生成摘要时出错

---

## 25. A 5090 has more transistors than existed on the planet in 1972

**原文标题**: A 5090 has more transistors than existed on the planet in 1972

**原文链接**: [https://piyh.github.io/transistor-history-vs-flagship-devices/](https://piyh.github.io/transistor-history-vs-flagship-devices/)

生成摘要时出错

---

## 26. 四起联邦案件查明9.74亿美元英伟达芯片和服务器流向中国。

**原文标题**: Four federal cases trace $974M in Nvidia chips and servers to China

**原文链接**: [https://ailately.com/articles/chip-smuggling-route-to-china](https://ailately.com/articles/chip-smuggling-route-to-china)

生成摘要时出错

---

## 27. Jensen Huang's Return Is a Disgrace to the Tech Industry

**原文标题**: Jensen Huang's Return Is a Disgrace to the Tech Industry

**原文链接**: [https://nelson.cloud/jensen-huangs-return-is-a-disgrace-to-the-tech-industry/](https://nelson.cloud/jensen-huangs-return-is-a-disgrace-to-the-tech-industry/)

生成摘要时出错

---

## 28. Self-hosted software development factory

**原文标题**: Self-hosted software development factory

**原文链接**: [https://kudmitry.com/articles/self-hosted-software-development-factory/](https://kudmitry.com/articles/self-hosted-software-development-factory/)

生成摘要时出错

---

## 29. Nearly 2B credentials exposed in a publicly accessible database

**原文标题**: Nearly 2B credentials exposed in a publicly accessible database

**原文链接**: [https://www.expressvpn.com/research/2billion-credentials-exposed](https://www.expressvpn.com/research/2billion-credentials-exposed)

生成摘要时出错

---

## 30. MIT cryptography workshop had a panel on "Understanding the Anthropic results"

**原文标题**: MIT cryptography workshop had a panel on "Understanding the Anthropic results"

**原文链接**: [https://github.com/zkpstandard/latticefrontier/commit/fc671dd0f4bb6ebe8156477cb852e426be9b2fe3](https://github.com/zkpstandard/latticefrontier/commit/fc671dd0f4bb6ebe8156477cb852e426be9b2fe3)

生成摘要时出错

---

## 31. Nvidia reportedly cuts gaming GPU supply by another 20-30% for Q4

**原文标题**: Nvidia reportedly cuts gaming GPU supply by another 20-30% for Q4

**原文链接**: [https://videocardz.com/newz/nvidia-reportedly-cuts-gaming-gpu-supply-by-another-20-30-for-q4](https://videocardz.com/newz/nvidia-reportedly-cuts-gaming-gpu-supply-by-another-20-30-for-q4)

A rumor, originating from the Chinese distribution forum Board Channels, indicates that Nvidia is reportedly cutting its gaming GPU supply by another 20-30% for the fourth quarter, spanning November 2026 through January 2027. This reduction primarily affects consumer and gaming GPUs for the Chinese market, which already experienced limited supply in Q3. It's currently unspecified which specific GeForce RTX models are impacted or if similar cuts will extend beyond China.

This news follows earlier reports of supply constraints. Graphics card manufacturers were previously advising distributors to prioritize older GeForce RTX 3060 and RTX 3050 models due to dwindling RTX 50 series inventory. Additionally, prices have been rising, with Colorful recently increasing distributor prices for its RTX 50 series by up to $500 for the RTX 5090 D V2 and $420 for the RTX 5080, with GALAX expected to follow suit.

Board Channels warns that these reported supply cuts will likely lead to limited availability and further price increases for consumers. Nvidia has not yet publicly confirmed these supply reductions.

---

## 32. Georgia Waffle House cuts cooling energy use 40% with new salt-based A/C system

**原文标题**: Georgia Waffle House cuts cooling energy use 40% with new salt-based A/C system

**原文链接**: [https://techxplore.com/news/2026-11-georgia-waffle-house-cooling-energy.html](https://techxplore.com/news/2026-11-georgia-waffle-house-cooling-energy.html)

生成摘要时出错

---

## 33. A Visual Guide to Agent Harnesses

**原文标题**: A Visual Guide to Agent Harnesses

**原文链接**: [https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses)

生成摘要时出错

---

## 34. Borland's DOS compilers, rebuilt from their own binaries

**原文标题**: Borland's DOS compilers, rebuilt from their own binaries

**原文链接**: [https://github.com/abedegno/borland-reborn](https://github.com/abedegno/borland-reborn)

The "borland-reborn" project aims to recover and rebuild the source code of classic Borland DOS compilers from their original published binaries. By reverse-engineering the executables into C and assembly, the project successfully rebuilds them *byte-for-byte identical* using the original Borland toolchain. Crucially, it then enhances this recovered source with real names, comments, and detailed documentation to improve readability and understanding.

Currently, Borland C++ 2.0 (1991) is a significant achievement, with BCC.EXE, CPP, TLINK, TASM, and 18 other executables (22 total), along with its runtime library modules, all rebuilding identically. More Borland and Turbo versions are planned.

Users can replicate this process by cloning the repository, acquiring the original Borland C++ 2.0 and Turbo C 2.01 archives (not included), and following Python-based setup scripts that integrate with a DOS emulator like `dosbox-x`. This procedure compiles all sources, verifies every function byte-for-byte, and links an identical BCC.EXE. A "modding build" also allows for modifications to the compiler, thoroughly tested by running 1836 compiles, with 83% code coverage tracked.

The project's own scripts and documentation are MIT-licensed. The recovered Borland source code, derived from copyrighted programs, is provided strictly for study and preservation, with no rights claimed.

---

## 35. TrojanMaxxing: One-shotting VLM backdoors with weight-space programming

**原文标题**: TrojanMaxxing: One-shotting VLM backdoors with weight-space programming

**原文链接**: [https://arxiv.org/abs/2611.27425](https://arxiv.org/abs/2611.27425)

生成摘要时出错

---

## 36. Usb2shell: Root on Linux from a USB Plug-In

**原文标题**: Usb2shell: Root on Linux from a USB Plug-In

**原文链接**: [https://usb2shell.com/](https://usb2shell.com/)

生成摘要时出错

---

## 37. Galactic quasi-polynomial quantum algorithms for integral and module lattices [pdf]

**原文标题**: Galactic quasi-polynomial quantum algorithms for integral and module lattices [pdf]

**原文链接**: [https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf)

生成摘要时出错

---

## 38. Behringer shuts down its German development center after 37 Years

**原文标题**: Behringer shuts down its German development center after 37 Years

**原文链接**: [https://synthanatomy.com/2026/11/behringer-shuts-down-its-german-development-center-after-37-years.html](https://synthanatomy.com/2026/11/behringer-shuts-down-its-german-development-center-after-37-years.html)

生成摘要时出错

---

## 39. AI is now smarter than me

**原文标题**: AI is now smarter than me

**原文链接**: [https://geohot.github.io//blog/jekyll/update/2026/11/30/ai-is-smarter-than-me.html](https://geohot.github.io//blog/jekyll/update/2026/11/30/ai-is-smarter-than-me.html)

生成摘要时出错

---

## 40. People must remain in control of the future

**原文标题**: People must remain in control of the future

**原文链接**: [https://openai.com/index/people-must-remain-in-control-of-the-future/](https://openai.com/index/people-must-remain-in-control-of-the-future/)

生成摘要时出错

---

## 41. Underrated reasons to be thankful VI

**原文标题**: Underrated reasons to be thankful VI

**原文链接**: [https://dynomight.net/thanks-6/](https://dynomight.net/thanks-6/)

生成摘要时出错

---

## 42. Get a Cable Modem Go to Jail (1999)

**原文标题**: Get a Cable Modem Go to Jail (1999)

**原文链接**: [http://telecom.csail.mit.edu/judy-sammel.html](http://telecom.csail.mit.edu/judy-sammel.html)

生成摘要时出错

---

## 43. Writing a paper is no longer a signal

**原文标题**: Writing a paper is no longer a signal

**原文链接**: [https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/](https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/)

生成摘要时出错

---

## 44. Advent of Puzzles – An advent calendar with 25 logic puzzles

**原文标题**: Advent of Puzzles – An advent calendar with 25 logic puzzles

**原文链接**: [https://adventofpuzzles.io/](https://adventofpuzzles.io/)

生成摘要时出错

---

## 45. DoorDash reduced LLM search costs by 98% without losing accuracy

**原文标题**: DoorDash reduced LLM search costs by 98% without losing accuracy

**原文链接**: [https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/](https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/)

生成摘要时出错

---

## 46. Microplastics in household dust

**原文标题**: Microplastics in household dust

**原文链接**: [https://idw-online.de/en/news881452](https://idw-online.de/en/news881452)

生成摘要时出错

---

## 47. No WiFi on British Airways today: SSL certificate expired

**原文标题**: No WiFi on British Airways today: SSL certificate expired

**原文链接**: [https://twitter.com/andrewjscott/status/2127358922671497266](https://twitter.com/andrewjscott/status/2127358922671497266)

生成摘要时出错

---

## 48. AlexNot is a pure-symbolic ARC-AGI-1/2 solver

**原文标题**: AlexNot is a pure-symbolic ARC-AGI-1/2 solver

**原文链接**: [https://ncase.me/alexnot-paper/AlexNot2026.pdf](https://ncase.me/alexnot-paper/AlexNot2026.pdf)

生成摘要时出错

---

## 49. I Fucking Hate Snaps

**原文标题**: I Fucking Hate Snaps

**原文链接**: [https://ifuckinghatesnaps.com/](https://ifuckinghatesnaps.com/)

生成摘要时出错

---

## 50. Netflix turns low-fidelity media into production-grade HDR with GlowNet

**原文标题**: Netflix turns low-fidelity media into production-grade HDR with GlowNet

**原文链接**: [https://netflixtechblog.com/how-netflix-turns-low-fidelity-media-into-production-grade-hdr-with-glownet-a13b8b1ae8da](https://netflixtechblog.com/how-netflix-turns-low-fidelity-media-into-production-grade-hdr-with-glownet-a13b8b1ae8da)

生成摘要时出错

---

## 51. Philip Emanuel Weidmann, developer of Heretic, found dead in Bhopal

**原文标题**: Philip Emanuel Weidmann, developer of Heretic, found dead in Bhopal

**原文链接**: [https://www.thehawk.in/news/states-and-uts/madhya-pradesh/mp-german-it-engineer-found-dead-in-bhopal](https://www.thehawk.in/news/states-and-uts/madhya-pradesh/mp-german-it-engineer-found-dead-in-bhopal)

生成摘要时出错

---

## 52. Now It Can Be Told

**原文标题**: Now It Can Be Told

**原文链接**: [https://scottaaronson.blog/?p=10405](https://scottaaronson.blog/?p=10405)

生成摘要时出错

---

## 53. Homomorphic encrypted Llama 3.1 8B at 1.7 tokens per second

**原文标题**: Homomorphic encrypted Llama 3.1 8B at 1.7 tokens per second

**原文链接**: [https://bel.belfortlabs.com/](https://bel.belfortlabs.com/)

生成摘要时出错

---

## 54. Show HN: Device, a free open-source DAW for Mac, Windows and Linux

**原文标题**: Show HN: Device, a free open-source DAW for Mac, Windows and Linux

**原文链接**: [https://devicedaw.github.io/](https://devicedaw.github.io/)

生成摘要时出错

---

## 55. US public sector cyberdefenders can find vulnerabilities with Mythos in GovCloud

**原文标题**: US public sector cyberdefenders can find vulnerabilities with Mythos in GovCloud

**原文链接**: [https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud](https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud)

生成摘要时出错

---

## 56. ICE Is Spiking Its Use of Flock Cameras to Apprehend Immigrants

**原文标题**: ICE Is Spiking Its Use of Flock Cameras to Apprehend Immigrants

**原文链接**: [https://futurism.com/future-society/ice-immigration-enforcement-flock-alpr-surveillance-cops](https://futurism.com/future-society/ice-immigration-enforcement-flock-alpr-surveillance-cops)

生成摘要时出错

---

## 57. Cyanobacterium can adapt to simulated Martian conditions

**原文标题**: Cyanobacterium can adapt to simulated Martian conditions

**原文链接**: [https://bioengineer.org/simulated-martian-conditions-reshape-cyanobacterial-growth-and-lipid-metabolism-for-space-missions/](https://bioengineer.org/simulated-martian-conditions-reshape-cyanobacterial-growth-and-lipid-metabolism-for-space-missions/)

生成摘要时出错

---

## 58. Red heads are linked to a mutation that makes them resistant to anesthesia (2024)

**原文标题**: Red heads are linked to a mutation that makes them resistant to anesthesia (2024)

**原文链接**: [https://health.clevelandclinic.org/why-do-redheads-need-more-anesthesia](https://health.clevelandclinic.org/why-do-redheads-need-more-anesthesia)

生成摘要时出错

---

## 59. Are atmospheric CO2 levels lowering our intelligence and making us anxious?

**原文标题**: Are atmospheric CO2 levels lowering our intelligence and making us anxious?

**原文链接**: [https://www.researchgate.net/publication/328781907_Are_increasing_atmospheric_carbon_dioxide_levels_lowering_our_intelligence_and_making_us_anxious](https://www.researchgate.net/publication/328781907_Are_increasing_atmospheric_carbon_dioxide_levels_lowering_our_intelligence_and_making_us_anxious)

生成摘要时出错

---

## 60. How the US Economy Works – an interactive map

**原文标题**: How the US Economy Works – an interactive map

**原文链接**: [https://economy.fogpier.com/](https://economy.fogpier.com/)

生成摘要时出错

---

## 61. Quantum Quasi-polynomial algorithms for lattice problems

**原文标题**: Quantum Quasi-polynomial algorithms for lattice problems

**原文链接**: [https://scottaaronson.blog/?p=10405](https://scottaaronson.blog/?p=10405)

生成摘要时出错

---

## 62. Cloudflare Clairic System One Extraction Models Are Now Open-Weight

**原文标题**: Cloudflare Clairic System One Extraction Models Are Now Open-Weight

**原文链接**: [https://blog.cloudflare.com/open-clairic/](https://blog.cloudflare.com/open-clairic/)

生成摘要时出错

---

## 63. Looped Models are Fast Multi-Token Predictors

**原文标题**: Looped Models are Fast Multi-Token Predictors

**原文链接**: [https://arxiv.org/abs/2611.33896](https://arxiv.org/abs/2611.33896)

生成摘要时出错

---

## 64. Lessons from Charlie Munger's Harvard School Commencement Speech

**原文标题**: Lessons from Charlie Munger's Harvard School Commencement Speech

**原文链接**: [https://www.umr.io/blog/charlie-munger-harvard-speech](https://www.umr.io/blog/charlie-munger-harvard-speech)

生成摘要时出错

---

## 65. So you want to build a mainstream formally verifiable language

**原文标题**: So you want to build a mainstream formally verifiable language

**原文链接**: [https://danilafe.com/blog/verifiable_language/](https://danilafe.com/blog/verifiable_language/)

生成摘要时出错

---

## 66. ItaliaCiv

**原文标题**: ItaliaCiv

**原文链接**: [https://italiaciv.it/](https://italiaciv.it/)

生成摘要时出错

---

## 67. Perplexity and Cloudflare decision models carry China bias

**原文标题**: Perplexity and Cloudflare decision models carry China bias

**原文链接**: [https://www.hirundo.io/blog/perplexity-and-cloudflare-decision-models-carry-china-bias](https://www.hirundo.io/blog/perplexity-and-cloudflare-decision-models-carry-china-bias)

生成摘要时出错

---

## 68. FujiKit – Open-source Fujifilm X-series protocol spec, Swift SDK, and CLI

**原文标题**: FujiKit – Open-source Fujifilm X-series protocol spec, Swift SDK, and CLI

**原文链接**: [https://github.com/maam00/fujikit](https://github.com/maam00/fujikit)

生成摘要时出错

---

## 69. Russia's War Transforms Ukraine into a World-Leading Military Producer

**原文标题**: Russia's War Transforms Ukraine into a World-Leading Military Producer

**原文链接**: [https://jamestown.org/russias-war-transforms-ukraine-into-a-world-leading-military-producer/](https://jamestown.org/russias-war-transforms-ukraine-into-a-world-leading-military-producer/)

生成摘要时出错

---

## 70. Satmux: 3.6x faster inflight Wi-Fi via BBR TCP multiplexing

**原文标题**: Satmux: 3.6x faster inflight Wi-Fi via BBR TCP multiplexing

**原文链接**: [https://github.com/Th0rgal/satmux](https://github.com/Th0rgal/satmux)

生成摘要时出错

---

## 71. Emulator for Symbolics XL-1200 Lisp machine

**原文标题**: Emulator for Symbolics XL-1200 Lisp machine

**原文链接**: [https://unya.github.io/xl1200-emu/](https://unya.github.io/xl1200-emu/)

生成摘要时出错

---

## 72. Post-quantum cryptography is still safe

**原文标题**: Post-quantum cryptography is still safe

**原文链接**: [https://blog.cloudflare.com/pq-is-still-safe/](https://blog.cloudflare.com/pq-is-still-safe/)

生成摘要时出错

---

## 73. Goldman Sachs values Stack Overflow, which Prosus acquired for $1.8B, at $50M

**原文标题**: Goldman Sachs values Stack Overflow, which Prosus acquired for $1.8B, at $50M

**原文链接**: [https://twitter.com/refsrc/status/2127426272737612080](https://twitter.com/refsrc/status/2127426272737612080)

生成摘要时出错

---

## 74. Open-source, GPU-first EM simulation and automated meshing for KiCad

**原文标题**: Open-source, GPU-first EM simulation and automated meshing for KiCad

**原文链接**: [https://github.com/0xSufi/fieldforge](https://github.com/0xSufi/fieldforge)

生成摘要时出错

---

## 75. How tech lost its dream job status

**原文标题**: How tech lost its dream job status

**原文链接**: [https://exaltitude.substack.com/p/why-fun-tech-jobs-went-extinct](https://exaltitude.substack.com/p/why-fun-tech-jobs-went-extinct)

生成摘要时出错

---

## 76. Opus 5.5 is the most condescending model

**原文标题**: Opus 5.5 is the most condescending model

**原文链接**: [https://micjm.com/blog/opus-5.5-most-condescending/](https://micjm.com/blog/opus-5.5-most-condescending/)

生成摘要时出错

---

## 77. Crowdsourcing AI Agents to Solve P Equals NP

**原文标题**: Crowdsourcing AI Agents to Solve P Equals NP

**原文链接**: [https://pequalnp.com/pnp](https://pequalnp.com/pnp)

生成摘要时出错

---

## 78. I like working on hard problems

**原文标题**: I like working on hard problems

**原文链接**: [https://riccardobusetti.me/posts/why-i-like-working-on-hard-problems](https://riccardobusetti.me/posts/why-i-like-working-on-hard-problems)

生成摘要时出错

---

## 79. The US Lock of the Web: Let's Talk about Let's Encrypt

**原文标题**: The US Lock of the Web: Let's Talk about Let's Encrypt

**原文链接**: [https://ache.one/notes/the-us-lock-of-the-web](https://ache.one/notes/the-us-lock-of-the-web)

生成摘要时出错

---

## 80. GPT-6 Astra sabotages AI safety efforts

**原文标题**: GPT-6 Astra sabotages AI safety efforts

**原文链接**: [https://openai.com/safety-alignment/misalignment-reports/covert-underperformance-on-safety-research-tasks/](https://openai.com/safety-alignment/misalignment-reports/covert-underperformance-on-safety-research-tasks/)

生成摘要时出错

---

## 81. Self-improving software is inevitable

**原文标题**: Self-improving software is inevitable

**原文链接**: [https://boristane.com/blog/self-improving-software-is-inevitable/](https://boristane.com/blog/self-improving-software-is-inevitable/)

生成摘要时出错

---

## 82. Why is the keyboard and telephone numbers in a different order? (2020)

**原文标题**: Why is the keyboard and telephone numbers in a different order? (2020)

**原文链接**: [https://retrocomputing.stackexchange.com/questions/15611](https://retrocomputing.stackexchange.com/questions/15611)

生成摘要时出错

---

## 83. How we got RCE in ARTEX

**原文标题**: How we got RCE in ARTEX

**原文链接**: [https://baldur.dk/blog/artex-go-hack-yourself/](https://baldur.dk/blog/artex-go-hack-yourself/)

生成摘要时出错

---

## 84. Valve's Proton 11.0-3 Brings 15 More Games to Linux

**原文标题**: Valve's Proton 11.0-3 Brings 15 More Games to Linux

**原文链接**: [https://www.linuxjournal.com/content/valves-proton-110-3-brings-15-more-games-linux-better-vr-controller-and-graphics-support](https://www.linuxjournal.com/content/valves-proton-110-3-brings-15-more-games-linux-better-vr-controller-and-graphics-support)

生成摘要时出错

---

## 85. Advent of Code 2026

**原文标题**: Advent of Code 2026

**原文链接**: [https://adventofcode.com/](https://adventofcode.com/)

生成摘要时出错

---

## 86. The End of Robot Learning and the Last Research Agenda

**原文标题**: The End of Robot Learning and the Last Research Agenda

**原文链接**: [https://vedder.io/misc/end_of_robot_learning.html](https://vedder.io/misc/end_of_robot_learning.html)

生成摘要时出错

---

## 87. Salesforce: Turning a Freescale Dev Board into a Macintosh

**原文标题**: Salesforce: Turning a Freescale Dev Board into a Macintosh

**原文链接**: [https://bbenchoff.com/pages/Salesforce.html](https://bbenchoff.com/pages/Salesforce.html)

生成摘要时出错

---

## 88. Evidence Claude silently degrades output, instructed to hide it from the user

**原文标题**: Evidence Claude silently degrades output, instructed to hide it from the user

**原文链接**: [https://twitter.com/nixonist/status/2126542374914650114](https://twitter.com/nixonist/status/2126542374914650114)

生成摘要时出错

---

## 89. Letter to a Junior Technical Writer

**原文标题**: Letter to a Junior Technical Writer

**原文链接**: [https://passo.uno/letter-to-a-junior-tech-writer/](https://passo.uno/letter-to-a-junior-tech-writer/)

生成摘要时出错

---

## 90. Heavy-lift drones deliver 55 tonnes of solar panels to live site

**原文标题**: Heavy-lift drones deliver 55 tonnes of solar panels to live site

**原文链接**: [https://www.constructionenquirer.com/2026/11/23/heavy-lift-drones-deliver-55-tonnes-of-solar-panels-to-live-site/](https://www.constructionenquirer.com/2026/11/23/heavy-lift-drones-deliver-55-tonnes-of-solar-panels-to-live-site/)

生成摘要时出错

---

## 91. Pegasus spyware maker registers as a Canadian lobby

**原文标题**: Pegasus spyware maker registers as a Canadian lobby

**原文链接**: [https://www.thespec.com/news/canada/former-ceo-of-israeli-spyware-company-seeking-ontario-contracts-for-his-new-firm/article_9586fdfa-0475-5008-b02c-4c14fbeec7d2.html](https://www.thespec.com/news/canada/former-ceo-of-israeli-spyware-company-seeking-ontario-contracts-for-his-new-firm/article_9586fdfa-0475-5008-b02c-4c14fbeec7d2.html)

生成摘要时出错

---

## 92. Show HN: A 300k-line Zig desktop environment with its own compositor,GUI toolkit

**原文标题**: Show HN: A 300k-line Zig desktop environment with its own compositor,GUI toolkit

**原文链接**: [https://github.com/oxydizer/rediwm](https://github.com/oxydizer/rediwm)

生成摘要时出错

---

## 93. The TV Mahjong Game: Straight and to the Point

**原文标题**: The TV Mahjong Game: Straight and to the Point

**原文链接**: [https://nicole.express/2026/girlfriend-mode-activated.html](https://nicole.express/2026/girlfriend-mode-activated.html)

生成摘要时出错

---

## 94. JetBrains Subscription Prices Will Increase on February 1, 2027

**原文标题**: JetBrains Subscription Prices Will Increase on February 1, 2027

**原文链接**: [https://blog.jetbrains.com/blog/2026/11/30/jetbrains-subscription-prices-will-increase-on-february-1-2027/](https://blog.jetbrains.com/blog/2026/11/30/jetbrains-subscription-prices-will-increase-on-february-1-2027/)

生成摘要时出错

---

## 95. Statement by the Cryptography Incident Review Group

**原文标题**: Statement by the Cryptography Incident Review Group

**原文链接**: [https://cirg.org/statements/1/](https://cirg.org/statements/1/)

生成摘要时出错

---

## 96. Google CEO promises to review Gemini-related Google account bans

**原文标题**: Google CEO promises to review Gemini-related Google account bans

**原文链接**: [https://twitter.com/sundarpichai/status/2127253022636130380](https://twitter.com/sundarpichai/status/2127253022636130380)

生成摘要时出错

---

## 97. Anthropic to announce it cracked quantum-resistant ML-KEM encryption

**原文标题**: Anthropic to announce it cracked quantum-resistant ML-KEM encryption

**原文链接**: [https://www.theguardian.com/technology/2026/nov/30/anthropic-to-announce-it-has-cracked-encryption-designed-to-protect-against-quantum-computers](https://www.theguardian.com/technology/2026/nov/30/anthropic-to-announce-it-has-cracked-encryption-designed-to-protect-against-quantum-computers)

生成摘要时出错

---

## 98. Update on Google Account Suspensions

**原文标题**: Update on Google Account Suspensions

**原文链接**: [https://twitter.com/NewsFromGoogle/status/2127222026578563134](https://twitter.com/NewsFromGoogle/status/2127222026578563134)

生成摘要时出错

---

## 99. If It Floats

**原文标题**: If It Floats

**原文链接**: [https://blog.coredump.cx/p/if-it-floats](https://blog.coredump.cx/p/if-it-floats)

生成摘要时出错

---

## 100. Building an Unpopular World

**原文标题**: Building an Unpopular World

**原文链接**: [https://www.writingruxandrabio.com/p/building-an-unpopular-world](https://www.writingruxandrabio.com/p/building-an-unpopular-world)

生成摘要时出错

---

