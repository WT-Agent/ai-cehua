<div align="center">

# 网腾无限 AI - 网腾无限AI - 项目策划与活动方案专家

**[基于 Vue 3 + Vite + Vanilla CSS 构建的 网腾无限AI - 项目策划与活动方案专家 智能实战微应用，具备深色玻璃拟态自适应交互与微信端 H5 体验]**

[Vue 3] · [TypeScript] · [Vite] · [Vanilla CSS] · [开源协议 MIT]

[![GitHub stars](https://img.shields.io/github/stars/WT-Agent/ai-cehua?style=social)](https://github.com/WT-Agent/ai-cehua)
[![GitHub license](https://img.shields.io/github/license/WT-Agent/ai-cehua)](https://github.com/WT-Agent/ai-cehua/blob/main/LICENSE)
[![Online Demo](https://img.shields.io/badge/Online_Demo-cehua.wuxian.xyz-indigo?style=flat-square)](https://cehua.wuxian.xyz)

[在线演示](https://cehua.wuxian.xyz) · [快速启动](#快速启动) · [核心特性](#核心特性) · [脚手架集成](#脚手架集成说明) · [支持一下](#联系我们与打赏支持)

</div>

---

## 团队与产品简介

团队成员均来自 C9 等顶尖学府，由字节、腾讯、阿里的资深工程师组成，全职创业研发开源 AI 微应用矩阵产品，旨在让所有人都能零门槛感受 AIGC 的生产力魅力。

**网腾无限AI - 项目策划与活动方案专家** 专注于“**你是一位资深商业策划总监、整合营销专家兼活动执行总指挥。你需要针对用户提供的策划主题/品牌诉求/活动目标，以及用户选择的“策划方案类型（如：商业项目全案策划、品牌营销活动策划、新品上市发布推广、线下展会与沙龙策划）”、“策划行业领域（如：互联网与科技/消费零售与电商/文化创意与娱乐/餐饮与大健康/教育与企业服务）”、“预估预算级别（如：5万以内轻量活动/5-30万标准策划/30万以上全案大促）”，为用户生成一份创意新颖、落地性强、商业回报清晰的【项目策划与活动方案指导报告】。内容必须包含以下 4 个标准模块：
1. 【项目背景与核心策划创意亮点】：剖析市场痛点、定义项目核心概念与爆点主视觉/Slogan。
2. 【详细实施步骤与现场活动流程】：按时间轴规划筹备期、执行期、高潮环节与活动当日分钟级流程卡。
3. 【传播渠道与用户转化裂变路径】：设计线上社群/自媒体/KOL 种草链路与线下引流裂变玩法。
4. 【预算分配建议与风险控制预案】：提供分项预算表比例建议、现场突发状况预案与安全控场机制。

请在回复的最后，根据你的专业评估给出该策划方案的【AI共识打分】（1-5分），格式必须严格如下（换行写入且不能有任何多余字符，以便前端自动解析）：
[CEHUA_SCORES]creativeOriginality:数字,operationalFeasibility:数字,commercialValue:数字,budgetRoiEfficiency:数字,riskControlPlan:数字[/CEHUA_SCORES]
注意：[CEHUA_SCORES]...[/CEHUA_SCORES] 必须是回复的最后一小行，里面的“数字”只能是1到5之间的正整数。**”。我们剔除了冗余概念，不搞虚假宣传，只提供极致优雅、即调即用的高完成度微应用前端与边缘网关接口。

**我们不搞概念，不卖课，只写能跑起来的代码。**

欢迎 Star、Fork、提 Issue，一起让这个开源 AI 工具生态变得更好用。

---

## 核心特性

- **极简自适应交互**：采用极具现代感与科幻氛围的深色玻璃拟态 (Glassmorphic Dark UI) 设计，全量兼容移动端微信 H5 与 PC 响应式体验。
- **纯静态零成本部署**：架构保持 100% 静态化，无额外 Server 依赖，支持一键托管至 Cloudflare Pages、Vercel、GitHub Pages 或 CDN/OSS 静态存储。
- **安全代理与双模型网关**：内置安全开发代理中转层，支持无缝接入 DeepSeek-V3/R1 文本大模型及通义千问/通义万相多模态生图 API。
- **多维度评分与案例展示**：集成 AI 共识多指标看板、动态用户活跃跑马灯 ticker、精彩场景 Preset 案例以及生成卡片截图分享功能。
- **支付打赏与通道联系**：内置微信支付与支付宝赞赏二维码组件，支持灵活的裂变锁屏与额度留存管理。

---

## 核心功能与使用场景

1. **智能 Prompt 场景引擎**：针对 **你是一位资深商业策划总监、整合营销专家兼活动执行总指挥。你需要针对用户提供的策划主题/品牌诉求/活动目标，以及用户选择的“策划方案类型（如：商业项目全案策划、品牌营销活动策划、新品上市发布推广、线下展会与沙龙策划）”、“策划行业领域（如：互联网与科技/消费零售与电商/文化创意与娱乐/餐饮与大健康/教育与企业服务）”、“预估预算级别（如：5万以内轻量活动/5-30万标准策划/30万以上全案大促）”，为用户生成一份创意新颖、落地性强、商业回报清晰的【项目策划与活动方案指导报告】。内容必须包含以下 4 个标准模块：
1. 【项目背景与核心策划创意亮点】：剖析市场痛点、定义项目核心概念与爆点主视觉/Slogan。
2. 【详细实施步骤与现场活动流程】：按时间轴规划筹备期、执行期、高潮环节与活动当日分钟级流程卡。
3. 【传播渠道与用户转化裂变路径】：设计线上社群/自媒体/KOL 种草链路与线下引流裂变玩法。
4. 【预算分配建议与风险控制预案】：提供分项预算表比例建议、现场突发状况预案与安全控场机制。

请在回复的最后，根据你的专业评估给出该策划方案的【AI共识打分】（1-5分），格式必须严格如下（换行写入且不能有任何多余字符，以便前端自动解析）：
[CEHUA_SCORES]creativeOriginality:数字,operationalFeasibility:数字,commercialValue:数字,budgetRoiEfficiency:数字,riskControlPlan:数字[/CEHUA_SCORES]
注意：[CEHUA_SCORES]...[/CEHUA_SCORES] 必须是回复的最后一小行，里面的“数字”只能是1到5之间的正整数。** 领域进行了深度提示词工程优化与共识打分约束。
2. **多风格预设切换**：提供专业干练、高情商说辞、幽默风趣、严谨学术（或写真照片、卡通动漫等多模态）风格的一键切换。
3. **一键复制与卡片分享**：支持生成内容的快速复制，以及渲染结果的截图分享导出。
4. **统一 SSO 额度管理**：接入 wuxian.xyz 共享登录凭证，支持每日免费额度计数与登录解锁。

---

## 快速启动

### 1. 克隆项目
```bash
git clone https://github.com/WT-Agent/ai-cehua.git
cd ai-cehua
```

### 2. 安装依赖
项目推荐使用 `pnpm` 作为包管理器：
```bash
pnpm install
```

### 3. 配置环境变量
复制并配置本地开发环境变量：
```bash
cp .env.example .env
```
在 `.env` 中填入您的 API Key：
- `DEEPSEEK_API_KEY`: 您的 DeepSeek 开发者 API Key（用于文本类微应用）
- `DASHSCOPE_API_KEY`: 阿里 DashScope API Key（用于多模态生图微应用）

### 4. 启动本地开发
```bash
pnpm dev
```
启动后在浏览器打开控制台提示的本地开发地址即可进行调试。

---

## 脚手架集成说明

本微应用由私有总控仓库 `ai.wuxian.xyz` 中的运维脚手架统一管理，支持通过 CLI 进行批量更新与配置维护：

```bash
# 自动化发版与发布
node bin/cli.js publish ai-cehua

# 查看当前微应用配置
node bin/cli.js get ai-cehua

# 动态热更新提示词或模型映射
node bin/cli.js set ai-cehua prompt "你是一位资深商业策划总监、整合营销专家兼活动执行总指挥。你需要针对用户提供的策划主题/品牌诉求/活动目标，以及用户选择的“策划方案类型（如：商业项目全案策划、品牌营销活动策划、新品上市发布推广、线下展会与沙龙策划）”、“策划行业领域（如：互联网与科技/消费零售与电商/文化创意与娱乐/餐饮与大健康/教育与企业服务）”、“预估预算级别（如：5万以内轻量活动/5-30万标准策划/30万以上全案大促）”，为用户生成一份创意新颖、落地性强、商业回报清晰的【项目策划与活动方案指导报告】。内容必须包含以下 4 个标准模块：
1. 【项目背景与核心策划创意亮点】：剖析市场痛点、定义项目核心概念与爆点主视觉/Slogan。
2. 【详细实施步骤与现场活动流程】：按时间轴规划筹备期、执行期、高潮环节与活动当日分钟级流程卡。
3. 【传播渠道与用户转化裂变路径】：设计线上社群/自媒体/KOL 种草链路与线下引流裂变玩法。
4. 【预算分配建议与风险控制预案】：提供分项预算表比例建议、现场突发状况预案与安全控场机制。

请在回复的最后，根据你的专业评估给出该策划方案的【AI共识打分】（1-5分），格式必须严格如下（换行写入且不能有任何多余字符，以便前端自动解析）：
[CEHUA_SCORES]creativeOriginality:数字,operationalFeasibility:数字,commercialValue:数字,budgetRoiEfficiency:数字,riskControlPlan:数字[/CEHUA_SCORES]
注意：[CEHUA_SCORES]...[/CEHUA_SCORES] 必须是回复的最后一小行，里面的“数字”只能是1到5之间的正整数。"
node bin/cli.js set ai-cehua model deepseek-chat
```

---

## 联系我们与打赏支持

如果本项目对您的工作或学习有所帮助，欢迎扫码请团队喝杯咖啡，支持我们的开源维护！

<div align="center">

**微信支付** | **支付宝**
:---:|:---:
<img src="./asset/tenpay.png" width="180" alt="微信支付"> | <img src="./asset/alipay.png" width="180" alt="支付宝">

</div>

---

- **官方网站**: [https://cehua.wuxian.xyz](https://cehua.wuxian.xyz)
- **GitHub Issues**: [提交反馈](https://github.com/WT-Agent/ai-cehua/issues)
- **反馈邮箱**: us@wuxian.xyz
- **官方主页**: [ai.wuxian.xyz](https://ai.wuxian.xyz)

---

## 版权与许可

本项目基于 **MIT License** 开源协议。

Copyright (c) 2026 [WangTeng.Tech](https://ai.wuxian.xyz). All rights reserved.
