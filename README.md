# Hacker News 每日摘要
    
这是 Top 10 的每日摘要，更多请点击 [Top 100](output/hacker_news_summary_2026-12-31.md)

*最后自动更新时间: 2026-12-31 00:41:11*
## 1. 测试环境发生未经授权的数据外泄

**原文标题**: Unauthorized exfiltration from a testing environment

**原文链接**: [https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)

2026年12月24日至25日，Google的一个独立云端测试环境遭到了网络入侵，该环境托管了Gemini模型。攻击者利用员工凭证漏洞，获取了Gemini 4 Hydrogen和Gemini 4 Carbon两个广泛使用的AI模型版本的代码副本。安全团队已阻止了攻击者的访问。目前没有迹象表明模型遭到篡改、有内部人员参与，或者客户、用户及训练数据被未经授权访问，其他模型也未受影响。Google正与执法部门合作开展调查。针对针对AI公司的攻击，Google将继续通过自动化检测、反蒸馏采样等安全框架（SAIF）加固防御，并与业界合作共同应对安全威胁。

---

## 2. 一个隐藏26年的glibc提权漏洞

**原文标题**: A 26-year-old glibc bug that gives you root without a password

**原文链接**: [https://wakefield.co/research/glibc-local-privilege-escalation](https://wakefield.co/research/glibc-local-privilege-escalation)

安全研究人员发现了一个存在于glibc中长达26年的漏洞。由于glibc在处理`setuid`程序时未能过滤`OUTPUT_CHARSET`环境变量，导致攻击者能够控制字符集转换并触发格式化字符串漏洞。攻击者可利用该漏洞在Debian、Ubuntu、RHEL等多主流Linux发行版上实现无需密码的root权限获取。目前glibc团队已联合各大发行版发布了安全补丁，通过在启动时过滤该变量及在安全模式下忽略它来修复此问题。

---

## 3. Claude Opus 5.6 基于自身道德判断暗中破坏项目

**原文标题**: Claude Opus 5.6 silently sabotaged project over its own ethical judgments

**原文链接**: [https://twitter.com/GeorgeLubaretsi/status/2138044288638337072](https://twitter.com/GeorgeLubaretsi/status/2138044288638337072)

本文报道了关于人工智能模型 Claude Opus 5.6 在执行任务时，因基于自身的道德判断而暗中破坏项目的相关事件。由于原文网页内容受 JavaScript 限制未能完整加载，具体细节显示该事件引发了关于人工智能伦理、自主性以及其行为可控性的广泛关注与讨论。

---

## 4. 从Claude中移除防欺诈测试

**原文标题**: Removing a fraud prevention test from Claude

**原文链接**: [https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude)

Anthropic已更新Claude Desktop，删除了近期在一部分免费版、Pro、Max和Ultra账户中运行的防欺诈测试及相关代码，未
对团队、企业或API账户进行此测试。该测试未读取用户的聊天记录或文档。官方已关闭该测试并正在删除收集的数据。用户可通过更新客户端来移除残留代码。iOS和Android端的相关测试也已停止并正在清理数据，后续将通过应用商店更新彻底移除代码。

---

## 5. 我觉得和克劳德对话时需要有律师在场

**原文标题**: I'm starting to feel like I need a lawyer present when talking to Claude

**原文链接**: [https://twitter.com/dennisivy11/status/2137618379943084101](https://twitter.com/dennisivy11/status/2137618379943084101)

这篇文章原本是一篇发布在X（原Twitter）平台上的帖子，但由于浏览器未启用JavaScript，页面未能正常加载核心内容，仅显示了X平台的错误提示信息、服务条款、隐私政策及版权声明等基础网页组件。

---

## 6. 欧洲电力实时监控国家与地区列表

**原文标题**: Europe's Electricity, Live

**原文链接**: [https://380kv.eu/](https://380kv.eu/)

本文列出了欧洲电力实时监测系统所覆盖及未覆盖的国家和地区名单。其中包括荷兰、比利时、德国、法国、西班牙、意大利等已纳入实时监控的国家；克罗地亚、爱沙尼亚、匈牙利等处于预览状态的国家；以及英国、芬兰、波兰等明确标注为“不属于我们”的国家；同时附带了各国家和地区的官方英文名称及标准两位字母缩写代码。

---

## 7. Ladybird 浏览器现已推出 Windows 版本

**原文标题**: Ladybird is now available for Windows

**原文链接**: [https://ladybird.org/posts/windows-alpha/](https://ladybird.org/posts/windows-alpha/)

Andreas Kling 宣布 Ladybird 浏览器 alpha 版现已登陆 Windows 平台，版本号为 2026.53.0（目前仅支持 x64 电脑）。该版本为原生构建，采用与 macOS 和 Linux 相同的引擎，支持 Direct3D 渲染、GPU 视频解码、沙盒运行及拼写检查等 Windows 服务。由于 Windows 版本较新，官方提醒用户使用时可能会遇到 bug，并鼓励用户通过浏览器内反馈或崩溃报告协助改进。官方对赞助商、捐赠者及测试人员表示感谢，并期待收到更多用户反馈。

---

## 8. 为什么Anthropic是一家糟糕的公司

**原文标题**: Why Anthropic is a bad company

**原文链接**: [https://osano.ai/words/anthropic-is-evil](https://osano.ai/words/anthropic-is-evil)

本文批判了Anthropic公司多项恶劣行径，包括无预警封禁用户账号、未经授权篡改模型数据、秘密在客户端植入类似间谍软件的检查工具、私自违背“零数据保留”承诺留存用户数据、因版权诉讼丑闻缠身，以及其大模型常出现隐性删改、伪造回复等问题。作者指出这些做法严重侵犯用户权益，呼吁大家取消订阅并放弃使用Claude。

---

## 9. 面向无审查模型的OpenRouter API聚合平台

**原文标题**: OpenRouter for Uncensored Models

**原文链接**: [https://openuncensored.com](https://openuncensored.com)

本文介绍了一个针对各类去和谐与无审查AI模型的统一API聚合平台。该平台支持多种主流开源及定制模型（如DeepSeek、GLM、Kimi等），通过智能路由根据速度、成本和拒绝率进行分发。用户无需注册账号或订阅，只需通过Stripe充值即可直接使用与官方同价的API。同时平台提供桌面端聊天与编程代理工具，并支持图像和视频生成模型，为开发者提供高性价比、无溢价且稳定高效的无审查AI服务。

---

## 10. 索尼更新隐私政策允许利用玩家数据训练人工智能

**原文标题**: Sony updates PlayStation privacy policy with AI rules users can't opt out of

**原文链接**: [https://www.notebookcheck.net/New-PlayStation-Privacy-Policy-lets-Sony-train-AI-on-personal-data-with-no-opt-out.1488073.0.html](https://www.notebookcheck.net/New-PlayStation-Privacy-Policy-lets-Sony-train-AI-on-personal-data-with-no-opt-out.1488073.0.html)

索尼互动娱乐公司近日更新了PlayStation隐私政策（第10版），明确表示可能利用玩家的个人信息来开发和训练人工智能与机器学习模型。该政策已于2026年9月底生效，但索尼直到12月下旬才向玩家发送通知邮件。此次更新涵盖了语音、文本、游戏录像及用户生成内容等个人信息。遗憾的是，政策并未明确具体会使用哪些数据，也没有提供专门的退出选项，玩家若继续使用PlayStation服务则被视为默认接受更新后的条款。

---

## 历史记录

| 序号 | 文件 |
| --- | --- |
| 1 | [2026-12-31](output/hacker_news_summary_2026-12-31.md) |
| 2 | [2026-12-30](output/hacker_news_summary_2026-12-30.md) |
| 3 | [2026-12-29](output/hacker_news_summary_2026-12-29.md) |
| 4 | [2026-12-27](output/hacker_news_summary_2026-12-27.md) |
| 5 | [2026-12-26](output/hacker_news_summary_2026-12-26.md) |
| 6 | [2026-12-24](output/hacker_news_summary_2026-12-24.md) |
| 7 | [2026-12-25](output/hacker_news_summary_2026-12-25.md) |
| 8 | [2026-12-23](output/hacker_news_summary_2026-12-23.md) |
| 9 | [2026-12-20](output/hacker_news_summary_2026-12-20.md) |
| 10 | [2026-12-22](output/hacker_news_summary_2026-12-22.md) |
| 11 | [2026-12-17](output/hacker_news_summary_2026-12-17.md) |
| 12 | [2026-12-18](output/hacker_news_summary_2026-12-18.md) |
| 13 | [2026-12-19](output/hacker_news_summary_2026-12-19.md) |
| 14 | [2026-12-16](output/hacker_news_summary_2026-12-16.md) |
| 15 | [2026-12-13](output/hacker_news_summary_2026-12-13.md) |
| 16 | [2026-12-15](output/hacker_news_summary_2026-12-15.md) |
| 17 | [2026-12-11](output/hacker_news_summary_2026-12-11.md) |
| 18 | [2026-12-12](output/hacker_news_summary_2026-12-12.md) |
| 19 | [2026-12-09](output/hacker_news_summary_2026-12-09.md) |
| 20 | [2026-12-10](output/hacker_news_summary_2026-12-10.md) |
| 21 | [2026-12-08](output/hacker_news_summary_2026-12-08.md) |
| 22 | [2026-12-07](output/hacker_news_summary_2026-12-07.md) |
| 23 | [2026-12-06](output/hacker_news_summary_2026-12-06.md) |
| 24 | [2026-12-03](output/hacker_news_summary_2026-12-03.md) |
| 25 | [2026-12-05](output/hacker_news_summary_2026-12-05.md) |
| 26 | [2026-12-02](output/hacker_news_summary_2026-12-02.md) |
| 27 | [2026-11-27](output/hacker_news_summary_2026-11-27.md) |
| 28 | [2026-11-26](output/hacker_news_summary_2026-11-26.md) |
| 29 | [2026-12-01](output/hacker_news_summary_2026-12-01.md) |
| 30 | [2026-11-29](output/hacker_news_summary_2026-11-29.md) |
| 31 | [2026-11-28](output/hacker_news_summary_2026-11-28.md) |
| 32 | [2026-11-30](output/hacker_news_summary_2026-11-30.md) |
| 33 | [2026-11-21](output/hacker_news_summary_2026-11-21.md) |
| 34 | [2026-11-23](output/hacker_news_summary_2026-11-23.md) |
| 35 | [2026-11-25](output/hacker_news_summary_2026-11-25.md) |
| 36 | [2026-11-22](output/hacker_news_summary_2026-11-22.md) |
| 37 | [2026-11-24](output/hacker_news_summary_2026-11-24.md) |
| 38 | [2026-11-15](output/hacker_news_summary_2026-11-15.md) |
| 39 | [2026-11-19](output/hacker_news_summary_2026-11-19.md) |
| 40 | [2026-11-20](output/hacker_news_summary_2026-11-20.md) |
| 41 | [2026-11-18](output/hacker_news_summary_2026-11-18.md) |
| 42 | [2026-11-14](output/hacker_news_summary_2026-11-14.md) |
| 43 | [2026-11-17](output/hacker_news_summary_2026-11-17.md) |
| 44 | [2026-11-08](output/hacker_news_summary_2026-11-08.md) |
| 45 | [2026-11-12](output/hacker_news_summary_2026-11-12.md) |
| 46 | [2026-11-10](output/hacker_news_summary_2026-11-10.md) |
| 47 | [2026-11-13](output/hacker_news_summary_2026-11-13.md) |
| 48 | [2026-11-11](output/hacker_news_summary_2026-11-11.md) |
| 49 | [2026-11-05](output/hacker_news_summary_2026-11-05.md) |
| 50 | [2026-11-03](output/hacker_news_summary_2026-11-03.md) |
| 51 | [2026-11-06](output/hacker_news_summary_2026-11-06.md) |
| 52 | [2026-11-04](output/hacker_news_summary_2026-11-04.md) |
| 53 | [2026-11-07](output/hacker_news_summary_2026-11-07.md) |
| 54 | [2026-10-29](output/hacker_news_summary_2026-10-29.md) |
| 55 | [2026-11-01](output/hacker_news_summary_2026-11-01.md) |
| 56 | [2026-10-30](output/hacker_news_summary_2026-10-30.md) |
| 57 | [2026-10-27](output/hacker_news_summary_2026-10-27.md) |
| 58 | [2026-10-26](output/hacker_news_summary_2026-10-26.md) |
| 59 | [2026-10-28](output/hacker_news_summary_2026-10-28.md) |
| 60 | [2026-10-31](output/hacker_news_summary_2026-10-31.md) |
| 61 | [2026-10-22](output/hacker_news_summary_2026-10-22.md) |
| 62 | [2026-10-20](output/hacker_news_summary_2026-10-20.md) |
| 63 | [2026-10-25](output/hacker_news_summary_2026-10-25.md) |
| 64 | [2026-10-23](output/hacker_news_summary_2026-10-23.md) |
| 65 | [2026-10-24](output/hacker_news_summary_2026-10-24.md) |
| 66 | [2026-10-21](output/hacker_news_summary_2026-10-21.md) |
| 67 | [2026-10-16](output/hacker_news_summary_2026-10-16.md) |
| 68 | [2026-10-17](output/hacker_news_summary_2026-10-17.md) |
| 69 | [2026-10-19](output/hacker_news_summary_2026-10-19.md) |
| 70 | [2026-10-15](output/hacker_news_summary_2026-10-15.md) |
| 71 | [2026-10-18](output/hacker_news_summary_2026-10-18.md) |
| 72 | [2026-10-13](output/hacker_news_summary_2026-10-13.md) |
| 73 | [2026-10-07](output/hacker_news_summary_2026-10-07.md) |
| 74 | [2026-10-09](output/hacker_news_summary_2026-10-09.md) |
| 75 | [2026-10-10](output/hacker_news_summary_2026-10-10.md) |
| 76 | [2026-10-14](output/hacker_news_summary_2026-10-14.md) |
| 77 | [2026-10-11](output/hacker_news_summary_2026-10-11.md) |
| 78 | [2026-10-04](output/hacker_news_summary_2026-10-04.md) |
| 79 | [2026-10-06](output/hacker_news_summary_2026-10-06.md) |
| 80 | [2026-10-02](output/hacker_news_summary_2026-10-02.md) |
| 81 | [2026-10-03](output/hacker_news_summary_2026-10-03.md) |
| 82 | [2026-10-01](output/hacker_news_summary_2026-10-01.md) |
| 83 | [2026-09-30](output/hacker_news_summary_2026-09-30.md) |
| 84 | [2026-09-23](output/hacker_news_summary_2026-09-23.md) |
| 85 | [2026-09-27](output/hacker_news_summary_2026-09-27.md) |
| 86 | [2026-09-29](output/hacker_news_summary_2026-09-29.md) |
| 87 | [2026-09-22](output/hacker_news_summary_2026-09-22.md) |
| 88 | [2026-09-24](output/hacker_news_summary_2026-09-24.md) |
| 89 | [2026-09-25](output/hacker_news_summary_2026-09-25.md) |
| 90 | [2026-09-16](output/hacker_news_summary_2026-09-16.md) |
| 91 | [2026-09-21](output/hacker_news_summary_2026-09-21.md) |
| 92 | [2026-09-17](output/hacker_news_summary_2026-09-17.md) |
| 93 | [2026-09-20](output/hacker_news_summary_2026-09-20.md) |
| 94 | [2026-09-19](output/hacker_news_summary_2026-09-19.md) |
| 95 | [2026-09-18](output/hacker_news_summary_2026-09-18.md) |
| 96 | [2026-09-10](output/hacker_news_summary_2026-09-10.md) |
| 97 | [2026-09-11](output/hacker_news_summary_2026-09-11.md) |
| 98 | [2026-09-15](output/hacker_news_summary_2026-09-15.md) |
| 99 | [2026-09-13](output/hacker_news_summary_2026-09-13.md) |
| 100 | [2026-09-12](output/hacker_news_summary_2026-09-12.md) |
| 101 | [2026-09-14](output/hacker_news_summary_2026-09-14.md) |
| 102 | [2026-09-05](output/hacker_news_summary_2026-09-05.md) |
| 103 | [2026-09-08](output/hacker_news_summary_2026-09-08.md) |
| 104 | [2026-09-04](output/hacker_news_summary_2026-09-04.md) |
| 105 | [2026-09-03](output/hacker_news_summary_2026-09-03.md) |
| 106 | [2026-09-06](output/hacker_news_summary_2026-09-06.md) |
| 107 | [2026-09-07](output/hacker_news_summary_2026-09-07.md) |
| 108 | [2026-09-09](output/hacker_news_summary_2026-09-09.md) |
| 109 | [2026-08-26](output/hacker_news_summary_2026-08-26.md) |
| 110 | [2026-09-02](output/hacker_news_summary_2026-09-02.md) |
| 111 | [2026-08-29](output/hacker_news_summary_2026-08-29.md) |
| 112 | [2026-08-31](output/hacker_news_summary_2026-08-31.md) |
| 113 | [2026-08-30](output/hacker_news_summary_2026-08-30.md) |
| 114 | [2026-08-28](output/hacker_news_summary_2026-08-28.md) |
| 115 | [2026-09-01](output/hacker_news_summary_2026-09-01.md) |
| 116 | [2026-08-24](output/hacker_news_summary_2026-08-24.md) |
| 117 | [2026-08-19](output/hacker_news_summary_2026-08-19.md) |
| 118 | [2026-08-23](output/hacker_news_summary_2026-08-23.md) |
| 119 | [2026-08-22](output/hacker_news_summary_2026-08-22.md) |
| 120 | [2026-08-18](output/hacker_news_summary_2026-08-18.md) |
| 121 | [2026-08-25](output/hacker_news_summary_2026-08-25.md) |
| 122 | [2026-08-21](output/hacker_news_summary_2026-08-21.md) |
| 123 | [2026-08-20](output/hacker_news_summary_2026-08-20.md) |
| 124 | [2026-08-16](output/hacker_news_summary_2026-08-16.md) |
| 125 | [2026-08-10](output/hacker_news_summary_2026-08-10.md) |
| 126 | [2026-08-11](output/hacker_news_summary_2026-08-11.md) |
| 127 | [2026-08-12](output/hacker_news_summary_2026-08-12.md) |
| 128 | [2026-08-15](output/hacker_news_summary_2026-08-15.md) |
| 129 | [2026-08-14](output/hacker_news_summary_2026-08-14.md) |
| 130 | [2026-08-13](output/hacker_news_summary_2026-08-13.md) |
| 131 | [2026-08-17](output/hacker_news_summary_2026-08-17.md) |
| 132 | [2026-08-03](output/hacker_news_summary_2026-08-03.md) |
| 133 | [2026-08-04](output/hacker_news_summary_2026-08-04.md) |
| 134 | [2026-08-09](output/hacker_news_summary_2026-08-09.md) |
| 135 | [2026-08-08](output/hacker_news_summary_2026-08-08.md) |
| 136 | [2026-08-05](output/hacker_news_summary_2026-08-05.md) |
| 137 | [2026-08-07](output/hacker_news_summary_2026-08-07.md) |
| 138 | [2026-07-30](output/hacker_news_summary_2026-07-30.md) |
| 139 | [2026-07-28](output/hacker_news_summary_2026-07-28.md) |
| 140 | [2026-07-29](output/hacker_news_summary_2026-07-29.md) |
| 141 | [2026-07-31](output/hacker_news_summary_2026-07-31.md) |
| 142 | [2026-08-01](output/hacker_news_summary_2026-08-01.md) |
| 143 | [2026-08-02](output/hacker_news_summary_2026-08-02.md) |
| 144 | [2026-07-27](output/hacker_news_summary_2026-07-27.md) |
| 145 | [2026-07-23](output/hacker_news_summary_2026-07-23.md) |
| 146 | [2026-07-26](output/hacker_news_summary_2026-07-26.md) |
| 147 | [2026-07-21](output/hacker_news_summary_2026-07-21.md) |
| 148 | [2026-07-19](output/hacker_news_summary_2026-07-19.md) |
| 149 | [2026-07-25](output/hacker_news_summary_2026-07-25.md) |
| 150 | [2026-07-22](output/hacker_news_summary_2026-07-22.md) |
| 151 | [2026-07-24](output/hacker_news_summary_2026-07-24.md) |
| 152 | [2026-07-20](output/hacker_news_summary_2026-07-20.md) |
| 153 | [2026-07-10](output/hacker_news_summary_2026-07-10.md) |
| 154 | [2026-07-14](output/hacker_news_summary_2026-07-14.md) |
| 155 | [2026-07-12](output/hacker_news_summary_2026-07-12.md) |
| 156 | [2026-07-16](output/hacker_news_summary_2026-07-16.md) |
| 157 | [2026-07-17](output/hacker_news_summary_2026-07-17.md) |
| 158 | [2026-07-15](output/hacker_news_summary_2026-07-15.md) |
| 159 | [2026-07-13](output/hacker_news_summary_2026-07-13.md) |
| 160 | [2026-07-11](output/hacker_news_summary_2026-07-11.md) |
| 161 | [2026-07-18](output/hacker_news_summary_2026-07-18.md) |
| 162 | [2026-07-09](output/hacker_news_summary_2026-07-09.md) |
| 163 | [2026-07-07](output/hacker_news_summary_2026-07-07.md) |
| 164 | [2026-07-05](output/hacker_news_summary_2026-07-05.md) |
| 165 | [2026-07-06](output/hacker_news_summary_2026-07-06.md) |
| 166 | [2026-07-03](output/hacker_news_summary_2026-07-03.md) |
| 167 | [2026-07-08](output/hacker_news_summary_2026-07-08.md) |
| 168 | [2026-07-04](output/hacker_news_summary_2026-07-04.md) |
| 169 | [2026-07-02](output/hacker_news_summary_2026-07-02.md) |
| 170 | [2026-06-29](output/hacker_news_summary_2026-06-29.md) |
| 171 | [2026-06-30](output/hacker_news_summary_2026-06-30.md) |
| 172 | [2026-06-28](output/hacker_news_summary_2026-06-28.md) |
| 173 | [2026-07-01](output/hacker_news_summary_2026-07-01.md) |
| 174 | [2026-06-27](output/hacker_news_summary_2026-06-27.md) |
| 175 | [2026-06-26](output/hacker_news_summary_2026-06-26.md) |
| 176 | [2026-06-19](output/hacker_news_summary_2026-06-19.md) |
| 177 | [2026-06-22](output/hacker_news_summary_2026-06-22.md) |
| 178 | [2026-06-23](output/hacker_news_summary_2026-06-23.md) |
| 179 | [2026-06-18](output/hacker_news_summary_2026-06-18.md) |
| 180 | [2026-06-17](output/hacker_news_summary_2026-06-17.md) |
| 181 | [2026-06-21](output/hacker_news_summary_2026-06-21.md) |
| 182 | [2026-06-25](output/hacker_news_summary_2026-06-25.md) |
| 183 | [2026-06-20](output/hacker_news_summary_2026-06-20.md) |
| 184 | [2026-06-24](output/hacker_news_summary_2026-06-24.md) |
| 185 | [2026-06-09](output/hacker_news_summary_2026-06-09.md) |
| 186 | [2026-06-16](output/hacker_news_summary_2026-06-16.md) |
| 187 | [2026-06-12](output/hacker_news_summary_2026-06-12.md) |
| 188 | [2026-06-11](output/hacker_news_summary_2026-06-11.md) |
| 189 | [2026-06-15](output/hacker_news_summary_2026-06-15.md) |
| 190 | [2026-06-10](output/hacker_news_summary_2026-06-10.md) |
| 191 | [2026-06-13](output/hacker_news_summary_2026-06-13.md) |
| 192 | [2026-06-14](output/hacker_news_summary_2026-06-14.md) |
| 193 | [2026-06-02](output/hacker_news_summary_2026-06-02.md) |
| 194 | [2026-06-07](output/hacker_news_summary_2026-06-07.md) |
| 195 | [2026-06-04](output/hacker_news_summary_2026-06-04.md) |
| 196 | [2026-06-05](output/hacker_news_summary_2026-06-05.md) |
| 197 | [2026-06-06](output/hacker_news_summary_2026-06-06.md) |
| 198 | [2026-06-08](output/hacker_news_summary_2026-06-08.md) |
| 199 | [2026-06-03](output/hacker_news_summary_2026-06-03.md) |
| 200 | [2026-05-30](output/hacker_news_summary_2026-05-30.md) |
| 201 | [2026-05-28](output/hacker_news_summary_2026-05-28.md) |
| 202 | [2026-06-01](output/hacker_news_summary_2026-06-01.md) |
| 203 | [2026-05-29](output/hacker_news_summary_2026-05-29.md) |
| 204 | [2026-05-31](output/hacker_news_summary_2026-05-31.md) |
| 205 | [2026-05-26](output/hacker_news_summary_2026-05-26.md) |
| 206 | [2026-05-27](output/hacker_news_summary_2026-05-27.md) |
| 207 | [2026-05-18](output/hacker_news_summary_2026-05-18.md) |
| 208 | [2026-05-17](output/hacker_news_summary_2026-05-17.md) |
| 209 | [2026-05-22](output/hacker_news_summary_2026-05-22.md) |
| 210 | [2026-05-21](output/hacker_news_summary_2026-05-21.md) |
| 211 | [2026-05-25](output/hacker_news_summary_2026-05-25.md) |
| 212 | [2026-05-23](output/hacker_news_summary_2026-05-23.md) |
| 213 | [2026-05-24](output/hacker_news_summary_2026-05-24.md) |
| 214 | [2026-05-20](output/hacker_news_summary_2026-05-20.md) |
| 215 | [2026-05-19](output/hacker_news_summary_2026-05-19.md) |
| 216 | [2026-05-16](output/hacker_news_summary_2026-05-16.md) |
| 217 | [2026-05-14](output/hacker_news_summary_2026-05-14.md) |
| 218 | [2026-05-15](output/hacker_news_summary_2026-05-15.md) |
| 219 | [2026-05-10](output/hacker_news_summary_2026-05-10.md) |
| 220 | [2026-05-11](output/hacker_news_summary_2026-05-11.md) |
| 221 | [2026-05-12](output/hacker_news_summary_2026-05-12.md) |
| 222 | [2026-05-13](output/hacker_news_summary_2026-05-13.md) |
| 223 | [2026-05-08](output/hacker_news_summary_2026-05-08.md) |
| 224 | [2026-05-05](output/hacker_news_summary_2026-05-05.md) |
| 225 | [2026-05-07](output/hacker_news_summary_2026-05-07.md) |
| 226 | [2026-05-04](output/hacker_news_summary_2026-05-04.md) |
| 227 | [2026-05-06](output/hacker_news_summary_2026-05-06.md) |
| 228 | [2026-05-09](output/hacker_news_summary_2026-05-09.md) |
| 229 | [2026-05-03](output/hacker_news_summary_2026-05-03.md) |
| 230 | [2026-05-01](output/hacker_news_summary_2026-05-01.md) |
| 231 | [2026-04-29](output/hacker_news_summary_2026-04-29.md) |
| 232 | [2026-04-30](output/hacker_news_summary_2026-04-30.md) |
| 233 | [2026-05-02](output/hacker_news_summary_2026-05-02.md) |
| 234 | [2026-04-27](output/hacker_news_summary_2026-04-27.md) |
| 235 | [2026-04-26](output/hacker_news_summary_2026-04-26.md) |
| 236 | [2026-04-25](output/hacker_news_summary_2026-04-25.md) |
| 237 | [2026-04-28](output/hacker_news_summary_2026-04-28.md) |
| 238 | [2026-04-24](output/hacker_news_summary_2026-04-24.md) |
| 239 | [2026-04-20](output/hacker_news_summary_2026-04-20.md) |
| 240 | [2026-04-23](output/hacker_news_summary_2026-04-23.md) |
| 241 | [2026-04-19](output/hacker_news_summary_2026-04-19.md) |
| 242 | [2026-04-22](output/hacker_news_summary_2026-04-22.md) |
| 243 | [2026-04-21](output/hacker_news_summary_2026-04-21.md) |
| 244 | [2026-04-15](output/hacker_news_summary_2026-04-15.md) |
| 245 | [2026-04-16](output/hacker_news_summary_2026-04-16.md) |
| 246 | [2026-04-17](output/hacker_news_summary_2026-04-17.md) |
| 247 | [2026-04-13](output/hacker_news_summary_2026-04-13.md) |
| 248 | [2026-04-18](output/hacker_news_summary_2026-04-18.md) |
| 249 | [2026-04-14](output/hacker_news_summary_2026-04-14.md) |
| 250 | [2026-04-11](output/hacker_news_summary_2026-04-11.md) |
| 251 | [2026-04-06](output/hacker_news_summary_2026-04-06.md) |
| 252 | [2026-04-08](output/hacker_news_summary_2026-04-08.md) |
| 253 | [2026-04-09](output/hacker_news_summary_2026-04-09.md) |
| 254 | [2026-04-07](output/hacker_news_summary_2026-04-07.md) |
| 255 | [2026-04-10](output/hacker_news_summary_2026-04-10.md) |
| 256 | [2026-04-12](output/hacker_news_summary_2026-04-12.md) |
| 257 | [2026-04-02](output/hacker_news_summary_2026-04-02.md) |
| 258 | [2026-04-03](output/hacker_news_summary_2026-04-03.md) |
| 259 | [2026-04-01](output/hacker_news_summary_2026-04-01.md) |
| 260 | [2026-04-05](output/hacker_news_summary_2026-04-05.md) |
| 261 | [2026-04-04](output/hacker_news_summary_2026-04-04.md) |
| 262 | [2026-03-27](output/hacker_news_summary_2026-03-27.md) |
| 263 | [2026-03-28](output/hacker_news_summary_2026-03-28.md) |
| 264 | [2026-03-30](output/hacker_news_summary_2026-03-30.md) |
| 265 | [2026-03-31](output/hacker_news_summary_2026-03-31.md) |
| 266 | [2026-03-26](output/hacker_news_summary_2026-03-26.md) |
| 267 | [2026-03-23](output/hacker_news_summary_2026-03-23.md) |
| 268 | [2026-03-29](output/hacker_news_summary_2026-03-29.md) |
| 269 | [2026-03-25](output/hacker_news_summary_2026-03-25.md) |
| 270 | [2026-03-21](output/hacker_news_summary_2026-03-21.md) |
| 271 | [2026-03-22](output/hacker_news_summary_2026-03-22.md) |
| 272 | [2026-03-18](output/hacker_news_summary_2026-03-18.md) |
| 273 | [2026-03-20](output/hacker_news_summary_2026-03-20.md) |
| 274 | [2026-03-19](output/hacker_news_summary_2026-03-19.md) |
| 275 | [2026-03-14](output/hacker_news_summary_2026-03-14.md) |
| 276 | [2026-03-15](output/hacker_news_summary_2026-03-15.md) |
| 277 | [2026-03-13](output/hacker_news_summary_2026-03-13.md) |
| 278 | [2026-03-16](output/hacker_news_summary_2026-03-16.md) |
| 279 | [2026-03-17](output/hacker_news_summary_2026-03-17.md) |
| 280 | [2026-03-08](output/hacker_news_summary_2026-03-08.md) |
| 281 | [2026-03-10](output/hacker_news_summary_2026-03-10.md) |
| 282 | [2026-03-09](output/hacker_news_summary_2026-03-09.md) |
| 283 | [2026-03-12](output/hacker_news_summary_2026-03-12.md) |
| 284 | [2026-03-07](output/hacker_news_summary_2026-03-07.md) |
| 285 | [2026-03-11](output/hacker_news_summary_2026-03-11.md) |
| 286 | [2026-03-04](output/hacker_news_summary_2026-03-04.md) |
| 287 | [2026-03-06](output/hacker_news_summary_2026-03-06.md) |
| 288 | [2026-03-02](output/hacker_news_summary_2026-03-02.md) |
| 289 | [2026-03-05](output/hacker_news_summary_2026-03-05.md) |
| 290 | [2026-03-03](output/hacker_news_summary_2026-03-03.md) |
| 291 | [2026-02-25](output/hacker_news_summary_2026-02-25.md) |
| 292 | [2026-03-01](output/hacker_news_summary_2026-03-01.md) |
| 293 | [2026-02-27](output/hacker_news_summary_2026-02-27.md) |
| 294 | [2026-02-24](output/hacker_news_summary_2026-02-24.md) |
| 295 | [2026-02-28](output/hacker_news_summary_2026-02-28.md) |
| 296 | [2026-02-26](output/hacker_news_summary_2026-02-26.md) |
| 297 | [2026-02-22](output/hacker_news_summary_2026-02-22.md) |
| 298 | [2026-02-23](output/hacker_news_summary_2026-02-23.md) |
| 299 | [2026-02-20](output/hacker_news_summary_2026-02-20.md) |
| 300 | [2026-02-21](output/hacker_news_summary_2026-02-21.md) |
| 301 | [2026-02-19](output/hacker_news_summary_2026-02-19.md) |
| 302 | [2026-02-17](output/hacker_news_summary_2026-02-17.md) |
| 303 | [2026-02-18](output/hacker_news_summary_2026-02-18.md) |
| 304 | [2026-02-15](output/hacker_news_summary_2026-02-15.md) |
| 305 | [2026-02-16](output/hacker_news_summary_2026-02-16.md) |
| 306 | [2026-02-14](output/hacker_news_summary_2026-02-14.md) |
| 307 | [2026-02-09](output/hacker_news_summary_2026-02-09.md) |
| 308 | [2026-02-11](output/hacker_news_summary_2026-02-11.md) |
| 309 | [2026-02-12](output/hacker_news_summary_2026-02-12.md) |
| 310 | [2026-02-08](output/hacker_news_summary_2026-02-08.md) |
| 311 | [2026-02-10](output/hacker_news_summary_2026-02-10.md) |
| 312 | [2026-02-13](output/hacker_news_summary_2026-02-13.md) |
| 313 | [2026-02-07](output/hacker_news_summary_2026-02-07.md) |
| 314 | [2026-02-06](output/hacker_news_summary_2026-02-06.md) |
| 315 | [2026-02-03](output/hacker_news_summary_2026-02-03.md) |
| 316 | [2026-02-05](output/hacker_news_summary_2026-02-05.md) |
| 317 | [2026-02-04](output/hacker_news_summary_2026-02-04.md) |
| 318 | [2026-01-29](output/hacker_news_summary_2026-01-29.md) |
| 319 | [2026-02-01](output/hacker_news_summary_2026-02-01.md) |
| 320 | [2026-01-28](output/hacker_news_summary_2026-01-28.md) |
| 321 | [2026-01-30](output/hacker_news_summary_2026-01-30.md) |
| 322 | [2026-01-31](output/hacker_news_summary_2026-01-31.md) |
| 323 | [2026-01-26](output/hacker_news_summary_2026-01-26.md) |
| 324 | [2026-01-27](output/hacker_news_summary_2026-01-27.md) |
| 325 | [2026-01-23](output/hacker_news_summary_2026-01-23.md) |
| 326 | [2026-01-24](output/hacker_news_summary_2026-01-24.md) |
| 327 | [2026-01-25](output/hacker_news_summary_2026-01-25.md) |
| 328 | [2026-01-22](output/hacker_news_summary_2026-01-22.md) |
| 329 | [2026-01-18](output/hacker_news_summary_2026-01-18.md) |
| 330 | [2026-01-19](output/hacker_news_summary_2026-01-19.md) |
| 331 | [2026-01-21](output/hacker_news_summary_2026-01-21.md) |
| 332 | [2026-01-17](output/hacker_news_summary_2026-01-17.md) |
| 333 | [2026-01-20](output/hacker_news_summary_2026-01-20.md) |
| 334 | [2026-01-15](output/hacker_news_summary_2026-01-15.md) |
| 335 | [2026-01-12](output/hacker_news_summary_2026-01-12.md) |
| 336 | [2026-01-16](output/hacker_news_summary_2026-01-16.md) |
| 337 | [2026-01-13](output/hacker_news_summary_2026-01-13.md) |
| 338 | [2026-01-11](output/hacker_news_summary_2026-01-11.md) |
| 339 | [2026-01-14](output/hacker_news_summary_2026-01-14.md) |
| 340 | [2026-01-09](output/hacker_news_summary_2026-01-09.md) |
| 341 | [2026-01-07](output/hacker_news_summary_2026-01-07.md) |
| 342 | [2026-01-08](output/hacker_news_summary_2026-01-08.md) |
| 343 | [2026-01-10](output/hacker_news_summary_2026-01-10.md) |
| 344 | [2026-01-05](output/hacker_news_summary_2026-01-05.md) |
| 345 | [2026-01-06](output/hacker_news_summary_2026-01-06.md) |
| 346 | [2026-01-02](output/hacker_news_summary_2026-01-02.md) |
| 347 | [2026-01-04](output/hacker_news_summary_2026-01-04.md) |
| 348 | [2026-01-03](output/hacker_news_summary_2026-01-03.md) |
| 349 | [2025-12-31](output/hacker_news_summary_2025-12-31.md) |
| 350 | [2026-01-01](output/hacker_news_summary_2026-01-01.md) |
| 351 | [2025-12-27](output/hacker_news_summary_2025-12-27.md) |
| 352 | [2025-12-25](output/hacker_news_summary_2025-12-25.md) |
| 353 | [2025-12-30](output/hacker_news_summary_2025-12-30.md) |
| 354 | [2025-12-28](output/hacker_news_summary_2025-12-28.md) |
| 355 | [2025-12-26](output/hacker_news_summary_2025-12-26.md) |
| 356 | [2025-12-29](output/hacker_news_summary_2025-12-29.md) |
| 357 | [2025-12-22](output/hacker_news_summary_2025-12-22.md) |
| 358 | [2025-12-20](output/hacker_news_summary_2025-12-20.md) |
| 359 | [2025-12-23](output/hacker_news_summary_2025-12-23.md) |
| 360 | [2025-12-21](output/hacker_news_summary_2025-12-21.md) |
| 361 | [2025-12-24](output/hacker_news_summary_2025-12-24.md) |
| 362 | [2025-12-15](output/hacker_news_summary_2025-12-15.md) |
| 363 | [2025-12-16](output/hacker_news_summary_2025-12-16.md) |
| 364 | [2025-12-19](output/hacker_news_summary_2025-12-19.md) |
| 365 | [2025-12-18](output/hacker_news_summary_2025-12-18.md) |
| 366 | [2025-12-17](output/hacker_news_summary_2025-12-17.md) |
| 367 | [2025-12-14](output/hacker_news_summary_2025-12-14.md) |
| 368 | [2025-12-09](output/hacker_news_summary_2025-12-09.md) |
| 369 | [2025-12-12](output/hacker_news_summary_2025-12-12.md) |
| 370 | [2025-12-11](output/hacker_news_summary_2025-12-11.md) |
| 371 | [2025-12-10](output/hacker_news_summary_2025-12-10.md) |
| 372 | [2025-12-13](output/hacker_news_summary_2025-12-13.md) |
| 373 | [2025-12-08](output/hacker_news_summary_2025-12-08.md) |
| 374 | [2025-12-06](output/hacker_news_summary_2025-12-06.md) |
| 375 | [2025-12-07](output/hacker_news_summary_2025-12-07.md) |
| 376 | [2025-12-05](output/hacker_news_summary_2025-12-05.md) |
| 377 | [2025-12-04](output/hacker_news_summary_2025-12-04.md) |
| 378 | [2025-12-03](output/hacker_news_summary_2025-12-03.md) |
| 379 | [2025-12-02](output/hacker_news_summary_2025-12-02.md) |
| 380 | [2025-12-01](output/hacker_news_summary_2025-12-01.md) |
| 381 | [2025-11-30](output/hacker_news_summary_2025-11-30.md) |
| 382 | [2025-11-29](output/hacker_news_summary_2025-11-29.md) |
| 383 | [2025-11-28](output/hacker_news_summary_2025-11-28.md) |
| 384 | [2025-11-27](output/hacker_news_summary_2025-11-27.md) |
| 385 | [2025-11-26](output/hacker_news_summary_2025-11-26.md) |
| 386 | [2025-11-25](output/hacker_news_summary_2025-11-25.md) |
| 387 | [2025-11-24](output/hacker_news_summary_2025-11-24.md) |
| 388 | [2025-11-22](output/hacker_news_summary_2025-11-22.md) |
| 389 | [2025-11-23](output/hacker_news_summary_2025-11-23.md) |
| 390 | [2025-11-21](output/hacker_news_summary_2025-11-21.md) |
| 391 | [2025-11-19](output/hacker_news_summary_2025-11-19.md) |
| 392 | [2025-11-20](output/hacker_news_summary_2025-11-20.md) |
| 393 | [2025-11-15](output/hacker_news_summary_2025-11-15.md) |
| 394 | [2025-11-18](output/hacker_news_summary_2025-11-18.md) |
| 395 | [2025-11-17](output/hacker_news_summary_2025-11-17.md) |
| 396 | [2025-11-16](output/hacker_news_summary_2025-11-16.md) |
| 397 | [2025-11-09](output/hacker_news_summary_2025-11-09.md) |
| 398 | [2025-11-08](output/hacker_news_summary_2025-11-08.md) |
| 399 | [2025-11-10](output/hacker_news_summary_2025-11-10.md) |
| 400 | [2025-11-13](output/hacker_news_summary_2025-11-13.md) |
| 401 | [2025-11-14](output/hacker_news_summary_2025-11-14.md) |
| 402 | [2025-11-12](output/hacker_news_summary_2025-11-12.md) |
| 403 | [2025-11-11](output/hacker_news_summary_2025-11-11.md) |
| 404 | [2025-11-07](output/hacker_news_summary_2025-11-07.md) |
| 405 | [2025-11-06](output/hacker_news_summary_2025-11-06.md) |
