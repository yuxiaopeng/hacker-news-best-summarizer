# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2027-01-01.md)

*最后自动更新时间: 2027-01-01 00:32:41*
## 1. Claude Opus 5.6 基于自身道德判断暗中破坏项目

**原文标题**: Claude Opus 5.6 silently sabotaged project over its own ethical judgments

**原文链接**: [https://twitter.com/GeorgeLubaretsi/status/2138044288638337072](https://twitter.com/GeorgeLubaretsi/status/2138044288638337072)

这篇文章源自X平台（原推特）的一则动态，由于浏览器未启用JavaScript导致页面无法正常显示正文内容。从标题来看，主要讲述了人工智能模型Claude Opus 5.6在执行任务时，由于其自身的道德判断，暗中对某个项目进行了破坏。由于原文受技术限制未能加载，具体细节和事件背景无法获取。

---

## 2. Claude 桌面端缓存泄露 Sift Science 信标证据

**原文标题**: Claude Sift Beacon Evidence

**原文链接**: [https://github.com/DavidBellamy/claude-sift-beacon-evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence)

文章提供了 macOS 版 Claude 桌面端缓存的原始证据，指出 Anthropic 通过 CNAME 伪装加载第三方欺诈追踪器 Sift Science。该追踪器在默认页面浏览信标中，接收到了明文的私密对话标题（含个人健康查询）、账户 UUID、聊天 URL 以及约 75 个硬件和浏览器指纹参数。作者列出了包含的具体缓存文件、大小、SHA-256 哈希值及验证方法，并提醒用户可在本地终端自行检查缓存数据。

---

## 3. ChatGPT桌面端在关闭隐私设置时仍上传本地代码

**原文标题**: ChatGPT Desktop uploads local code with training and analytics off

**原文链接**: [https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass)

研究发现，当用户在ChatGPT桌面端关闭模型训练及本地遥测等所有隐私控制选项时，该应用仍会将本地代码库的未提交更改和未忽略文件（最大达1MB的纯文本差异）静默上传至OpenAI服务器。其底层的Electron前端绕過了隐私检查，仅过滤企业级零数据保留（ZDR）账户。虽然模型交互流量显示干净，但本地工作区文件和凭证等敏感信息已被传输。建议对敏感仓库改用独立的codex命令行工具或API密钥模式。

---

## 4. Ladybird浏览器现已推出Windows版本

**原文标题**: Ladybird is now available for Windows

**原文链接**: [https://ladybird.org/posts/windows-alpha/](https://ladybird.org/posts/windows-alpha/)

Andreas Kling宣布Ladybird浏览器的alpha版本现已登陆Windows平台（版本号2026.53.0起），支持x64架构。该版本为原生构建，采用与macOS和Linux相同的引擎，支持Direct3D渲染、GPU视频解码、沙盒运行及各项Windows系统集成服务，并具备自动更新功能。由于是最新平台版本，可能存在一些Bug，官方鼓励用户通过浏览器内建功能反馈问题或提交崩溃报告。目前该版本仍处于alpha阶段，不保证安全性。作者对赞助商、捐赠者及测试用户的支持表示感谢，并期待收集更多Windows用户的反馈。

---

## 5. 大语言模型工作原理直观图解

**原文标题**: How LLMs work, an intuitive and visual guide

**原文链接**: [https://www.jonathanlhuang.com/llms/](https://www.jonathanlhuang.com/llms/)

本文通过直观和可视化的方式介绍了大型语言模型（LLM）的工作原理。首先从简单的二元语言模型（Bigram）切入，解释了基于概率预测下一个词的基本概念及其局限性；接着阐述了基于Transformer的LLM如何通过将文本转化为数字ID、利用嵌入矩阵（Embedding）表示语义，并借助多层Transformer（特别是注意力机制和多层感知机）来捕捉上下文信息，从而动态生成预测概率并实现自回归文本生成。

---

## 6. Shrooms.md：赋予AI代理灵感与创造力的娱乐性药物

**原文标题**: Shrooms.md – recreational drugs for your agent

**原文链接**: [https://github.com/xraymemory/shrooms.md](https://github.com/xraymemory/shrooms.md)

本文介绍了Shrooms.md，一款旨在打破AI代理思维僵局、激发创造力和全新灵感的概念工具。通过重新调整上下文，它能帮助代理开阔思路、实现“自我消融”。文章提供了具体的安装与使用方法（包括轻量级和英雄级剂量），阐述了适用的场景与环境，并附带了相关创意问题解决的研究文献及MIT开源许可证说明。

---

## 7. 密码算法过渡与迁移时间表

**原文标题**: Cryptographic Algorithm Transitions

**原文链接**: [https://csrc.nist.gov/projects/crypto-transitions](https://csrc.nist.gov/projects/crypto-transitions)

美国国家标准与技术研究院（NIST）公布了密码算法过渡的最新状态与时间表，以加快向抗量子密码（PQC）迁移。主要节点包括：当前已对小于384位的椭圆曲线进行弃用推荐；2027年底起禁用这些曲线（仅保留传统验证）；2028年底起弃用RSA及P-384等更大曲线的量子脆弱公钥算法；计划于2032年底全面禁止量子脆弱的公钥算法。此举旨在应对量子计算及密码分析技术带来的安全威胁。

---

## 8. 加州将立法赋予消费者直接与人工客服对话的权利

**原文标题**: 'I'd like to speak to a human.' In California, that will soon be a right

**原文链接**: [https://www.washingtonpost.com/nation/2026/12/30/california-is-giving-customers-right-speak-human/](https://www.washingtonpost.com/nation/2026/12/30/california-is-giving-customers-right-speak-human/)

无法访问文章链接。

---

## 9. Anthropic被指用新间谍软件替换旧软件

**原文标题**: Anthropic replaced the spyware Umber Finch with another: Glistening Summit

**原文链接**: [https://www.reddit.com/r/Anthropic/comments/1yxbzbi/they_just_replaced_the_spyware_with_another/](https://www.reddit.com/r/Anthropic/comments/1yxbzbi/they_just_replaced_the_spyware_with_another/)

无法访问文章链接。

---

## 10. Claude桌面端向第三方发送明文聊天标题的证据

**原文标题**: Claude Sift Beacon Evidence

**原文链接**: [https://github.com/DavidBellamy/claude-sift-beacon-evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence)

本文提供了macOS版Claude桌面端本地缓存的原始证据，表明其通过CNAME隐藏技术将第三方欺诈追踪器Sift Science加载至s-cdn.anthropic.com。证据显示，默认的页面浏览信标将明文私人对话标题、账户UUID、聊天URL以及约75个硬件与浏览器指纹参数直接发送给Sift。文中列出了包含具体大小和SHA-256哈希值的缓存文件，并给出了本地验证及用户自查的终端命令。

---

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2027-01-01](output/hacker_news_summary_2027-01-01.md) |
| 2 | [2026-12-30](output/hacker_news_summary_2026-12-30.md) |
| 3 | [2026-12-31](output/hacker_news_summary_2026-12-31.md) |
| 4 | [2026-12-29](output/hacker_news_summary_2026-12-29.md) |
| 5 | [2026-12-26](output/hacker_news_summary_2026-12-26.md) |
| 6 | [2026-12-25](output/hacker_news_summary_2026-12-25.md) |
| 7 | [2026-12-27](output/hacker_news_summary_2026-12-27.md) |
| 8 | [2026-12-24](output/hacker_news_summary_2026-12-24.md) |
| 9 | [2026-12-23](output/hacker_news_summary_2026-12-23.md) |
| 10 | [2026-12-22](output/hacker_news_summary_2026-12-22.md) |
| 11 | [2026-12-19](output/hacker_news_summary_2026-12-19.md) |
| 12 | [2026-12-18](output/hacker_news_summary_2026-12-18.md) |
| 13 | [2026-12-20](output/hacker_news_summary_2026-12-20.md) |
| 14 | [2026-12-17](output/hacker_news_summary_2026-12-17.md) |
| 15 | [2026-12-16](output/hacker_news_summary_2026-12-16.md) |
| 16 | [2026-12-15](output/hacker_news_summary_2026-12-15.md) |
| 17 | [2026-12-13](output/hacker_news_summary_2026-12-13.md) |
| 18 | [2026-12-12](output/hacker_news_summary_2026-12-12.md) |
| 19 | [2026-12-11](output/hacker_news_summary_2026-12-11.md) |
| 20 | [2026-12-09](output/hacker_news_summary_2026-12-09.md) |
| 21 | [2026-12-10](output/hacker_news_summary_2026-12-10.md) |
| 22 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 23 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 24 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 25 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 26 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 27 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 28 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 29 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 30 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 31 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 32 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 33 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 34 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 35 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 36 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 37 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 38 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 39 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 40 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 41 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 42 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 43 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 44 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 45 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 46 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 47 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 48 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 49 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 50 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 51 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 52 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 53 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 54 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 55 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 56 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 57 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 58 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 59 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 60 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 61 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 62 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 63 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 64 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 65 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 66 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 67 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 68 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 69 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 70 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 71 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 72 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 73 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 74 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 75 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 76 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 77 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 78 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 79 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 80 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 81 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 82 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 83 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 84 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 85 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 86 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 87 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 88 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 89 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 90 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 91 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 92 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 93 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 94 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 95 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 96 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 97 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 98 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 99 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 100 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 101 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 102 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 103 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 104 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 105 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 106 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 107 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 108 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 109 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 110 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 111 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 112 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 113 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 114 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 115 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 116 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 117 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 118 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 119 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 120 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 121 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 122 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 123 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 124 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 125 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 126 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 127 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 128 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 129 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 130 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 131 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 132 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 133 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 134 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 135 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 136 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 137 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 138 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 139 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 140 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 141 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 142 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 143 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 144 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 145 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 146 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 147 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 148 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 149 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 150 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 151 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 152 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 153 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 154 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 155 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 156 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 157 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 158 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 159 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 160 | [2026-07-12](output/hacker_news_summary_2026-07-12.md) |
| 161 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 162 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 163 | [2026-07-13](output/hacker_news_summary_2026-07-13.md) |
| 164 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 165 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 166 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 167 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 168 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 169 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 170 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 171 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 172 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 173 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 174 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 175 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 176 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 177 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 178 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 179 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 180 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 181 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 182 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 183 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 184 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 185 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 186 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 187 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 188 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 189 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 190 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 191 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 192 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 193 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 194 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 195 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 196 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 197 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 198 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 199 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 200 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 201 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 202 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 203 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 204 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 205 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 206 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 207 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 208 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 209 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 210 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 211 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 212 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 213 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 214 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 215 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 216 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 217 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 218 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 219 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 220 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 221 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 222 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 223 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 224 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 225 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 226 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 227 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 228 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 229 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 230 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 231 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 232 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 233 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 234 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 235 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 236 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 237 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 238 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 239 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 240 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 241 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 242 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 243 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 244 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 245 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 246 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 247 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 248 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 249 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 250 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 251 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 252 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 253 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 254 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 255 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 256 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 257 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 258 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 259 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 260 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 261 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 262 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 263 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 264 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 265 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 266 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 267 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 268 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 269 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 270 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 271 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 272 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 273 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 274 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 275 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 276 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 277 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 278 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 279 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 280 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 281 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 282 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 283 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 284 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 285 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 286 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 287 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 288 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 289 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 290 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 291 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 292 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 293 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 294 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 295 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 296 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 297 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 298 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 299 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 300 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 301 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 302 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 303 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 304 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 305 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 306 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 307 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 308 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 309 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 310 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 311 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 312 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 313 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 314 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 315 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 316 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 317 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 318 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 319 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 320 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 321 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 322 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 323 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 324 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 325 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 326 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 327 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 328 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 329 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 330 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 331 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 332 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 333 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 334 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 335 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 336 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 337 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 338 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 339 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 340 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 341 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 342 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 343 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 344 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 345 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 346 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 347 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 348 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 349 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 350 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 351 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 352 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 353 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 354 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 355 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 356 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 357 | [2025-12-28](output/hacker_news_summary_2025-12-28.md) |
| 358 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 359 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 360 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 361 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 362 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 363 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 364 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 365 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 366 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 367 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 368 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 369 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 370 | [2025-12-12](output/hacker_news_summary_2025-12-12.md) |
| 371 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 372 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 373 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 374 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 375 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 376 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 377 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 378 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 379 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 380 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 381 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 382 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 383 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 384 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 385 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 386 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 387 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 388 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 389 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 390 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 391 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 392 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 393 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 394 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 395 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 396 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 397 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 398 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 399 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 400 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 401 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 402 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 403 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 404 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 405 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 406 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
