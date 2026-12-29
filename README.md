<p align="center">
<a href="https://zgentfolio.com/#showcase">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/folio.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-zh-light.png">
    <img src="./assets/folio.png" alt="Zgent Folio · 每一投，都有下文。前往官网体验模拟面试" width="100%">
  </picture>
</a>
</p>

<p align="center">
  <a href="https://zgentfolio.com/">官网</a> · <a href="https://zgentfolio.com/guide">使用指南</a> · <a href="https://github.com/Grant-box/ZgentFolio-Releases/releases">版本发布</a> · <a href="./README.en.md">English</a>
</p>

# Zgent Folio

Zgent Folio 是一款适用于 Windows 和 macOS 的 **AI 求职助手**。找实习、参加校招或社招时，你可以按岗位管理投递，对照职位描述（JD）优化简历，再用投递时的那版简历准备笔试和模拟面试。

**内测版已开放下载。** [下载最新版本](https://github.com/Grant-box/ZgentFolio-Releases/releases/latest) · [在线体验模拟面试 →](https://zgentfolio.com/#showcase)

## 模拟面试，练一次项目追问

简历上写了「负责校园二手平台的订单模块」。面试官接着问「两人同时下单，怎么保证一件商品只卖一次？」你会怎么答？

<p align="center">
<a href="https://zgentfolio.com/#showcase">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/mock-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/mock-light.png">
    <img src="./assets/mock-dark.png" alt="Zgent Folio 官网模拟面试示例，围绕校园二手平台的并发下单和库存一致性提问" width="100%">
  </picture>
</a>
</p>

先[建立岗位工作区](https://zgentfolio.com/guide#start)，把职位描述和简历放在一起。接下来，按你想练的方向继续。

- **[模拟面试](https://zgentfolio.com/guide#interview)**　选好面试类型，AI 会根据你的回答继续追问。结束后查看评分和复盘报告。
- **[笔试推荐](https://zgentfolio.com/guide#practice)**　根据岗位和薄弱项获取题单，标记哪些能独立完成、哪些看过答案才懂。
- **[知识卡片](https://zgentfolio.com/guide#cards)**　把复盘里的问题变成自测题。先试着回答，再看讲解，下次优先练还没讲清楚的问题。

## 同一段经历，两种准备方式

同样是校园二手交易平台，投后端开发和产品经理时，简历要突出哪些细节？面试又会问到什么？

| 环节 | 后端开发 | 产品经理 |
| :--- | :--- | :--- |
| **简历** | 两人同时下单，你怎样避免一件商品卖两次？ | 你怎样发现买家在哪一步放弃交易？ |
| **笔试** | 数据库事务、并发控制与幂等性 | 转化漏斗、指标口径与实验设计 |
| **追问** | 支付回调重复到达，订单状态会怎样变化？ | 成交率提高了，怎么判断是改版带来的？ |

[在官网切换示例岗位 →](https://zgentfolio.com/#features)

## 投递看板

把笔试截止、面试时间和 Offer 答复日期放进同一张求职日历。面试前，回到对应岗位就能查到当时投的那版简历。

<details>
<summary><strong>查看投递看板截图</strong> · 求职日历与近期日程</summary>

![Zgent Folio 投递看板，显示求职日历、近期日程和最近投递](./assets/home.webp)

</details>

<details>
<summary><strong>查看投递管理截图</strong> · 按公司、岗位和状态查找记录</summary>

![投递管理中的岗位、投递状态和跟进安排](./assets/applications.webp)

</details>

<details>
<summary><strong>查看求职回顾截图</strong> · 按时间回看投递、练习和模拟面试</summary>

![按日期排列的求职回顾时间线](./assets/review.webp)

</details>

## 常见问题

### 保存投递后会自动发送简历吗？

不会。「新建投递」只在本机记录岗位信息。向企业提交简历需要你在招聘渠道自行完成。

### AI 功能需要自己配置模型吗？

需要。首次使用时，在「设置 → 模型配置」中填写模型服务商提供的 API Key，或接入本机已安装并登录的 Codex、Claude Code 或 Gemini CLI。详见[首次配置](https://zgentfolio.com/guide#start)。

### 简历和面试记录保存在本地吗？

岗位档案、简历版本和练习记录保存在本机，可以导出工作区备份。**使用在线模型时，分析所需的材料会发送给你选择的模型服务商。** 请先移除不想分享的个人信息。

### 在哪里下载 Windows 或 macOS 客户端？

前往[最新版本](https://github.com/Grant-box/ZgentFolio-Releases/releases/latest) 的 **Assets**。Windows x64 下载 `.exe` 并运行安装程序。搭载 Apple 芯片的 Mac 下载并打开 `.dmg`，将 Zgent Folio 拖入「应用程序」。首次安装不需要下载 ZIP、分块索引或更新清单。

内测安装包没有 Windows 商业代码签名或 Apple 公证，系统可能提示安全警告。请核对来源和文件的 SHA-256。后续可在「设置 → 关于」检查更新，Windows 确认后重启安装，Mac 校验下载后手动替换。

本仓库用于产品介绍和客户端发布，GitHub 的 **Download ZIP** 仅包含说明和图片。

---

[反馈问题或建议](https://github.com/Grant-box/ZgentFolio-Releases/issues/new)时，请附上操作系统、软件版本和复现步骤。**反馈公开可见**，请遮挡截图中的姓名、联系方式、简历正文和密钥。

[产品资料索引（llms.txt）](./llms.txt) · [English overview](./README.en.md)
