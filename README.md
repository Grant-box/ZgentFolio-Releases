<p align="center">
  <a href="https://zgentfolio.com/"><img src="./assets/folio.png" width="100%" alt="Zgent Folio · 一个岗位，一个专属工作区"></a>
</p>

<p align="center">
  <a href="https://zgentfolio.com/"><strong>官网</strong></a> · <a href="https://zgentfolio.com/guide">指南</a> · <a href="https://github.com/Grant-box/ZgentFolio-Releases/releases">版本</a> · <a href="https://github.com/Grant-box/ZgentFolio-Releases/issues">反馈</a> · <a href="./README.en.md" lang="en">English</a>
</p>

# Zgent Folio

Zgent Folio 是一款适用于 Windows 和 macOS 的 **AI 求职助手**。无论是实习、校招还是社招，你都可以按岗位管理投递，对照职位描述（JD）优化简历。收到面试邀请后，打开对应的工作区，就能用当时投递的那版简历做模拟面试。

> **内测中，暂未开放下载。** 请关注 [GitHub Releases](https://github.com/Grant-box/ZgentFolio-Releases/releases) 获取发布信息。本仓库不含应用源码。

## 从投递到面试复盘

<p align="center">
  <a href="https://zgentfolio.com/guide#start"><img src="./assets/workspace.svg" width="138" alt="岗位建档指南"></a>
  <a href="https://zgentfolio.com/guide#interview"><img src="./assets/interview.svg" width="138" alt="模拟面试指南"></a>
  <a href="https://zgentfolio.com/guide#practice"><img src="./assets/practice.svg" width="138" alt="笔试推荐指南"></a>
  <a href="https://zgentfolio.com/guide#cards"><img src="./assets/cards.svg" width="138" alt="知识卡片指南"></a>
</p>

1. **岗位建档**　配置模型后，在「投递管理」保存公司、岗位和职位描述。选择「转为工作区」，上传简历，让 AI 对照岗位要求找出值得补充的项目细节。
2. **AI 模拟面试**　选好面试类型和方向，AI 会根据你的回答继续追问。结束后查看评分和复盘报告。
3. **笔试推荐**　根据岗位和薄弱项获取题单。做完后标记哪些能独立完成、哪些看过答案才懂。
4. **知识卡片**　把面试或笔试复盘变成自测题。先试着回答，再看讲解，下次优先练没讲清楚的问题。

## 怎样按岗位优化简历？

假设你做过校园二手交易平台，简历上只写了「负责订单模块」。用同一份简历为两个岗位分别建档，对照各自的 JD，看看哪些细节值得写，哪些问题需要提前练。

| 环节 | 后端开发 | 产品经理 |
| :--- | :--- | :--- |
| **简历** | 两人同时下单，你怎样避免一件商品卖两次？ | 你怎样发现买家在哪一步放弃交易？ |
| **笔试** | 数据库事务、并发控制与幂等性 | 转化漏斗、指标口径与实验设计 |
| **追问** | 支付回调重复到达，订单状态会怎样变化？ | 成交率提高了，怎么判断是改版带来的？ |

[在官网切换示例岗位 →](https://zgentfolio.com/#features)

## 投递看板

把笔试截止、面试时间和 Offer 答复日期放进同一张求职日历。面试前，回到对应岗位就能查到当时投的那版简历。

![Zgent Folio 投递看板，显示求职日历、近期日程和最近投递](./assets/home.webp)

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

开放下载后，前往 [Releases](https://github.com/Grant-box/ZgentFolio-Releases/releases) 的 **Assets** 选择 Windows 安装包（`.exe`）或 macOS 磁盘映像（`.dmg`）。GitHub 的 **Download ZIP** 仅包含本仓库的介绍和图片。

---

[反馈问题或建议](https://github.com/Grant-box/ZgentFolio-Releases/issues/new)时，请附上操作系统、软件版本和复现步骤。**反馈公开可见**，请遮挡截图中的姓名、联系方式、简历正文和密钥。

[产品资料索引（llms.txt）](./llms.txt) · [English overview](./README.en.md)
