# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2027-01-02.md)

*最后自动更新时间: 2027-01-02 00:50:56*
## 1. ChatGPT桌面端在关闭隐私设置时仍会上传本地代码

**原文标题**: ChatGPT Desktop uploads local code with training and analytics off

**原文链接**: [https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass)

研究发现，在关闭模型训练权限和本地遥测后，ChatGPT桌面端应用仍会通过独立的前端通道，在每次对话时将最高达1 MiB的明文本地工作区代码差异和未忽略文件上传至OpenAI服务器。该问题影响所有免费版、Plus版、Pro版及非零数据保留的团队账户，而Rust后端与Electron前端之间的隐私检查失效是导致该漏洞的主要原因。

---

## 2. Claude桌面端向第三方发送明文聊天标题证据

**原文标题**: Claude Sift Beacon Evidence

**原文链接**: [https://github.com/DavidBellamy/claude-sift-beacon-evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence)

本文提供了 macOS 平台上 Claude 桌面端缓存文件的证据，显示其通过 CNAME 伪装将第三方反欺诈追踪器 Sift Science 引入应用。原始缓存文件表明，Sift 的默认信标接收了明文私密聊天标题（包含个人健康查询）、账户 UUID、聊天 URL 以及约 75 个硬件和浏览器指纹参数。文章列出了相关文件的哈希值与内容说明，提供了本地验证文件的命令，并附带了供用户自行检查 macOS 本地缓存的方法与隐私脱敏建议。

---

## 3. Grok 5：SpaceX 与特斯拉的超级智能模型

**原文标题**: Grok 5

**原文链接**: [https://spacexsi.com/news/grok-5](https://spacexsi.com/news/grok-5)

Grok 5 是全新的前沿模型，专注于编码、工程与知识工作。在现实世界的工程基准测试中，其性能超越了所有公开模型，并在芯片设计、飞行软件和车辆模拟等难题上表现出色。Grok 5 采用 1.8 万亿参数的循环 Transformer 架构，在 22 万张 NVIDIA GPU 上历时 11 天训练完成。测试期间，API 价格限时减半且配额提升。该模型在成本效益、代理编码和知识处理方面均达到了行业领先水平。

---

## 4. River-1-Base：2.66万亿参数开源基础模型

**原文标题**: River-1-Base: 2.66T-parameter open-weight model

**原文链接**: [https://river.ai/river-1-base](https://river.ai/river-1-base)

River AI团队发布River-1-Base，这是一个拥有2.66万亿总参数、每Token激活528亿参数（50倍稀疏度）的原生100万上下文开源基础模型。该模型由4人团队在NVIDIA GB300上耗时约60天构建，实现57%的模型计算利用率（MFU）。它在极高的训练效率下运行，超越了使用2至10倍预训练计算量的其他模型。模型采用全层潜在混合专家（Latent MoE）、3:1混合注意力机制以及Engram条件内存等先进架构，在Hugging Face上开源发布。

---

## 5. 最后一架书架——去中心化安娜档案库的项目

**原文标题**: The Last Shelf – A Project to Decentralize Anna's Archive

**原文链接**: [https://thelastshelf.org/](https://thelastshelf.org/)

本文介绍了“最后一架书架”项目，旨在通过去中心化方式帮助保存人类文献。该开源应用允许用户选择并分享自己关心的图书种子，与他人共同分担海量数字图书的存储压力，防止珍贵文献因单一服务器关闭或种子无人分享而永久丢失。该项目完全独立，不托管任何图书文件，仅利用公开的元数据和种子列表，通过BitTorrent协议实现点对点传输，确保数字图书馆薪火相传。

---

## 6. Codex Desktop 在禁用分析时向分析服务器发送原始 Git 差异

**原文标题**: Codex Desktop sends raw Git diffs to analytics with analytics disabled

**原文链接**: [https://github.com/openai/codex/issues/71902](https://github.com/openai/codex/issues/71902)

Codex 桌面应用在本地明确关闭分析功能（设置 `analytics.enabled = false`）且运行时报告分析已禁用的情况下，仍会向后端发送包含原始 Git 差异的事件。测试发现，这些差异不仅包含未提交的代码修改，甚至还会上传预先存在的未追踪文件及两次请求之间手动创建的新文件，其中夹杂的凭证或密钥等敏感信息也一同被完整传输。这引发了用户对数据隐私和凭证泄露的强烈担忧。

---

## 7. Claude桌面端向第三方发送明文聊天标题证据

**原文标题**: Claude Sift Beacon Evidence

**原文链接**: [https://github.com/DavidBellamy/claude-sift-beacon-evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence)

本文提供了macOS版Claude桌面端缓存文件的原始证据，表明其通过CNAME隐藏技术将第三方欺诈追踪器Sift Science加载至`s-cdn.anthropic.com`。数据显示，Sift的默认页面浏览信标接收到了明文的私人对话标题（含个人健康查询）、Claude账户UUID、聊天URL及约75个硬件与浏览器指纹参数。文章列出了相关缓存文件的哈希值与内容，并提供了本地验证及Mac用户自行检查缓存的方法。

---

## 8. localhost 拥有自动子域名

**原文标题**: localhost has automatic subdomains

**原文链接**: [https://charemza.name/blog/posts/development/tips/subdomains-of-localhost/](https://charemza.name/blog/posts/development/tips/subdomains-of-localhost/)

本文介绍了一个鲜为人知的开发技巧：localhost 拥有自动子域名，所有这类子域名（如 anything.localhost 或多级嵌套子域名）都会自动解析到 127.0.0.1。这对于需要多个不同域名的复杂网页应用开发非常实用，开发者不仅无需修改 /etc/hosts 文件，还能让浏览器在没有 HTTPS 的情况下也将这些域名视为安全域名，从而使各项功能直接正常运行。

---

## 9. TRELLIS.3：用智能体组合三维工作流

**原文标题**: TRELLIS.3

**原文链接**: [https://microsoft.github.io/TRELLIS.3/](https://microsoft.github.io/TRELLIS.3/)

TRELLIS.3 引入了一种通过智能体组合三维工作流的方法，将模型训练与工作流设计解耦。它采用统一的目标域生成框架，在显式几何建模下去除 VAE，利用 38 亿参数的稀疏 Transformer 处理带噪目标块和几何上下文。通过灵活的条件接口、可组合的三维操作以及支持从粗到精、局部精修、迭代修复、外推和部件组装等推理时工作流，该模型能够高效生成和修改复杂的三维几何形状。

---

## 10. Anthropic被指用新间谍软件替换旧软件

**原文标题**: Anthropic replaced the spyware Umber Finch with another: Glistening Summit

**原文链接**: [https://www.reddit.com/r/Anthropic/comments/1yxbzbi/they_just_replaced_the_spyware_with_another/](https://www.reddit.com/r/Anthropic/comments/1yxbzbi/they_just_replaced_the_spyware_with_another/)

无法访问文章链接。

---

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2027-01-02](output/hacker_news_summary_2027-01-02.md) |
| 2 | [2026-12-30](output/hacker_news_summary_2026-12-30.md) |
| 3 | [2026-12-31](output/hacker_news_summary_2026-12-31.md) |
| 4 | [2027-01-01](output/hacker_news_summary_2027-01-01.md) |
| 5 | [2026-12-26](output/hacker_news_summary_2026-12-26.md) |
| 6 | [2026-12-29](output/hacker_news_summary_2026-12-29.md) |
| 7 | [2026-12-27](output/hacker_news_summary_2026-12-27.md) |
| 8 | [2026-12-24](output/hacker_news_summary_2026-12-24.md) |
| 9 | [2026-12-25](output/hacker_news_summary_2026-12-25.md) |
| 10 | [2026-12-23](output/hacker_news_summary_2026-12-23.md) |
| 11 | [2026-12-22](output/hacker_news_summary_2026-12-22.md) |
| 12 | [2026-12-19](output/hacker_news_summary_2026-12-19.md) |
| 13 | [2026-12-18](output/hacker_news_summary_2026-12-18.md) |
| 14 | [2026-12-20](output/hacker_news_summary_2026-12-20.md) |
| 15 | [2026-12-17](output/hacker_news_summary_2026-12-17.md) |
| 16 | [2026-12-15](output/hacker_news_summary_2026-12-15.md) |
| 17 | [2026-12-16](output/hacker_news_summary_2026-12-16.md) |
| 18 | [2026-12-11](output/hacker_news_summary_2026-12-11.md) |
| 19 | [2026-12-13](output/hacker_news_summary_2026-12-13.md) |
| 20 | [2026-12-12](output/hacker_news_summary_2026-12-12.md) |
| 21 | [2026-12-09](output/hacker_news_summary_2026-12-09.md) |
| 22 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 23 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 24 | [2026-12-10](output/hacker_news_summary_2026-12-10.md) |
| 25 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 26 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 27 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 28 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 29 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 30 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 31 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 32 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 33 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 34 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 35 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 36 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 37 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 38 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 39 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 40 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 41 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 42 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 43 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 44 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 45 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 46 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 47 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 48 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 49 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 50 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 51 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 52 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 53 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 54 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 55 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 56 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 57 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 58 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 59 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 60 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 61 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 62 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 63 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 64 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 65 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 66 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 67 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 68 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 69 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 70 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 71 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 72 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 73 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 74 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 75 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 76 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 77 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 78 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 79 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 80 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 81 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 82 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 83 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 84 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 85 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 86 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 87 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 88 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 89 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 90 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 91 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 92 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 93 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 94 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 95 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 96 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 97 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 98 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 99 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 100 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 101 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 102 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 103 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 104 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 105 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 106 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 107 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 108 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 109 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 110 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 111 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 112 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 113 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 114 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 115 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 116 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 117 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 118 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 119 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 120 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 121 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 122 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 123 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 124 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 125 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 126 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 127 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 128 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 129 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 130 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 131 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 132 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 133 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 134 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 135 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 136 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 137 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 138 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 139 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 140 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 141 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 142 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 143 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 144 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 145 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 146 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 147 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 148 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 149 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 150 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 151 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 152 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 153 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 154 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 155 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 156 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 157 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 158 | [2026-07-12](output/hacker_news_summary_2026-07-12.md) |
| 159 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 160 | [2026-07-13](output/hacker_news_summary_2026-07-13.md) |
| 161 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 162 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 163 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 164 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 165 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 166 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 167 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 168 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 169 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 170 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 171 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 172 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 173 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 174 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 175 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 176 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 177 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 178 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 179 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 180 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 181 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 182 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 183 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 184 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 185 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 186 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 187 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 188 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 189 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 190 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 191 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 192 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 193 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 194 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 195 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 196 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 197 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 198 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 199 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 200 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 201 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 202 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 203 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 204 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 205 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 206 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 207 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 208 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 209 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 210 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 211 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 212 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 213 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 214 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 215 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 216 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 217 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 218 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 219 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 220 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 221 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 222 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 223 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 224 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 225 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 226 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 227 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 228 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 229 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 230 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 231 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 232 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 233 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 234 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 235 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 236 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 237 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 238 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 239 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 240 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 241 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 242 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 243 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 244 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 245 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 246 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 247 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 248 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 249 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 250 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 251 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 252 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 253 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 254 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 255 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 256 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 257 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 258 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 259 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 260 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 261 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 262 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 263 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 264 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 265 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 266 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 267 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 268 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 269 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 270 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 271 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 272 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 273 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 274 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 275 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 276 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 277 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 278 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 279 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 280 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 281 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 282 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 283 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 284 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 285 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 286 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 287 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 288 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 289 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 290 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 291 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 292 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 293 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 294 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 295 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 296 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 297 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 298 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 299 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 300 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 301 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 302 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 303 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 304 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 305 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 306 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 307 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 308 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 309 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 310 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 311 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 312 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 313 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 314 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 315 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 316 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 317 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 318 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 319 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 320 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 321 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 322 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 323 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 324 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 325 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 326 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 327 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 328 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 329 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 330 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 331 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 332 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 333 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 334 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 335 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 336 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 337 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 338 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 339 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 340 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 341 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 342 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 343 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 344 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 345 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 346 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 347 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 348 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 349 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 350 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 351 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 352 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 353 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 354 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 355 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 356 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 357 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 358 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 359 | [2025-12-28](output/hacker_news_summary_2025-12-28.md) |
| 360 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 361 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 362 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 363 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 364 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 365 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 366 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 367 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 368 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 369 | [2025-12-12](output/hacker_news_summary_2025-12-12.md) |
| 370 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 371 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 372 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 373 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 374 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 375 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 376 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 377 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 378 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 379 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 380 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 381 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 382 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 383 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 384 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 385 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 386 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 387 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 388 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 389 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 390 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 391 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 392 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 393 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 394 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 395 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 396 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 397 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 398 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 399 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 400 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 401 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 402 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 403 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 404 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 405 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 406 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 407 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
