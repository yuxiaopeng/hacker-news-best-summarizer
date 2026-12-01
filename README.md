# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-01.md)

*最后自动更新时间: 2026-12-01 09:16:58*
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

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 2 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 3 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 4 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 5 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 6 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 7 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 8 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 9 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 10 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 11 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 12 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 13 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 14 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 15 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 16 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 17 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 18 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 19 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 20 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 21 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 22 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 23 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 24 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 25 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 26 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 27 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 28 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 29 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 30 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 31 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 32 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 33 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 34 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 35 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 36 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 37 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 38 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 39 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 40 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 41 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 42 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 43 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 44 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 45 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 46 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 47 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 48 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 49 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 50 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 51 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 52 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 53 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 54 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 55 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 56 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 57 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 58 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 59 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 60 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 61 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 62 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 63 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 64 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 65 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 66 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 67 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 68 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 69 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 70 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 71 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 72 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 73 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 74 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 75 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 76 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 77 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 78 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 79 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 80 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 81 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 82 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 83 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 84 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 85 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 86 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 87 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 88 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 89 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 90 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 91 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 92 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 93 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 94 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 95 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 96 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 97 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 98 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 99 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 100 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 101 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 102 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 103 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 104 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 105 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 106 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 107 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 108 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 109 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 110 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 111 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 112 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 113 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 114 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 115 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 116 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 117 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 118 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 119 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 120 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 121 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 122 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 123 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 124 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 125 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 126 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 127 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 128 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 129 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 130 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 131 | [2026-07-13](output/hacker_news_summary_2026-07-13.md) |
| 132 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 133 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 134 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 135 | [2026-07-12](output/hacker_news_summary_2026-07-12.md) |
| 136 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 137 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 138 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 139 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 140 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 141 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 142 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 143 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 144 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 145 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 146 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 147 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 148 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 149 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 150 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 151 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 152 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 153 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 154 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 155 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 156 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 157 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 158 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 159 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 160 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 161 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 162 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 163 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 164 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 165 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 166 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 167 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 168 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 169 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 170 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 171 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 172 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 173 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 174 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 175 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 176 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 177 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 178 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 179 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 180 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 181 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 182 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 183 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 184 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 185 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 186 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 187 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 188 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 189 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 190 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 191 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 192 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 193 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 194 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 195 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 196 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 197 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 198 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 199 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 200 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 201 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 202 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 203 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 204 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 205 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 206 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 207 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 208 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 209 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 210 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 211 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 212 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 213 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 214 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 215 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 216 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 217 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 218 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 219 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 220 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 221 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 222 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 223 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 224 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 225 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 226 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 227 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 228 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 229 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 230 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 231 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 232 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 233 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 234 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 235 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 236 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 237 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 238 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 239 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 240 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 241 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 242 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 243 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 244 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 245 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 246 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 247 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 248 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 249 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 250 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 251 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 252 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 253 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 254 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 255 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 256 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 257 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 258 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 259 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 260 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 261 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 262 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 263 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 264 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 265 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 266 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 267 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 268 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 269 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 270 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 271 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 272 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 273 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 274 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 275 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 276 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 277 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 278 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 279 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 280 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 281 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 282 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 283 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 284 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 285 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 286 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 287 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 288 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 289 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 290 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 291 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 292 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 293 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 294 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 295 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 296 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 297 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 298 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 299 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 300 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 301 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 302 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 303 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 304 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 305 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 306 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 307 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 308 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 309 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 310 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 311 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 312 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 313 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 314 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 315 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 316 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 317 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 318 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 319 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 320 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 321 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 322 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 323 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 324 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 325 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 326 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 327 | [2025-12-28](output/hacker_news_summary_2025-12-28.md) |
| 328 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 329 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 330 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 331 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 332 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 333 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 334 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 335 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 336 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 337 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 338 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 339 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 340 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 341 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 342 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 343 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 344 | [2025-12-12](output/hacker_news_summary_2025-12-12.md) |
| 345 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 346 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 347 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 348 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 349 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 350 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 351 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 352 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 353 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 354 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 355 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 356 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 357 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 358 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 359 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 360 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 361 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 362 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 363 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 364 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 365 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 366 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 367 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 368 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 369 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 370 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 371 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 372 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 373 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 374 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 375 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 376 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 377 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 378 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 379 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
