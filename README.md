<div align="center">

# 网腾无限AI - 项目策划与活动方案专家

**基于 Vue 3 + Vite + Vanilla CSS 构建的高效项目策划与活动方案生成微应用，内置 4 大核心模块与 5 大 AI 评估打分系统**

Vue 3 · TypeScript · Vite · Vanilla CSS · 开源协议 MIT

[![GitHub stars](https://img.shields.io/github/stars/WT-Agent/ai-cehua?style=social)](https://github.com/WT-Agent/ai-cehua)
[![GitHub license](https://img.shields.io/github/license/WT-Agent/ai-cehua)](https://github.com/WT-Agent/ai-cehua/blob/main/LICENSE)

[在线演示](#在线演示) · [快速启动](#快速启动) · [参与贡献](#参与贡献) · [支持一下](#支持一下)

</div>

## 关于我们

团队成员均来自 C9 等顶尖学府，由在字节、腾讯、阿里的工程师组成，全职创业研发开源 AI 应用产品，让所有人感受 AI 的魅力。

本项目是网腾无限 AI 系列微应用，专为商业项目全案策划、品牌营销活动、新品发布与线下展会设计。内置毛玻璃深色主题样式系统、移动端与 PC 端自适应响应式框架、API 中转代理配置与流量裂变逻辑。

**我们不搞概念，不卖课，只写能跑起来的代码。**

欢迎 Star、Fork、提 Issue，一起让这个项目变得更好用。

### 4 大核心功能模块

- **项目背景与核心策划创意亮点**：深入剖析市场痛点与行业竞争现状，定义项目核心概念、爆点主视觉与 Slogan。
- **详细实施步骤与现场活动流程**：按筹备期、执行期、高潮环节等时间轴科学划分，提供活动当日分钟级现场流程卡。
- **传播渠道与用户转化裂变路径**：精心设计线上社群、自媒体及 KOL 种草链路与线下引流裂变玩法，提升活动曝光与转化率。
- **预算分配建议与风险控制预案**：提供合理的分项预算分配比例图谱，建立现场突发状况预案与安全控场机制。

### 5 大 AI 评估指标

- **创意独特性 (creativeOriginality)**：评估策划方案的立意创新度与视觉爆点吸引力。
- **可操作可行性 (operationalFeasibility)**：评估时间轴安排、团队分工与现场流程的具体落地难度。
- **商业价值 (commercialValue)**：评估方案对品牌声量提升、用户留存与商业转化的实际效果。
- **预算 ROI 效率 (budgetRoiEfficiency)**：评估预算分配比例的合理性及资金使用投产比。
- **风险控制预案 (riskControlPlan)**：评估针对突发状况的防范应急措施及安全控场能力。

核心特性：
- **极简自适应交互**：提供毛玻璃质感的深色玻璃拟态自适应 Web 界面，高度适配移动端 H5 微信浏览器与 PC 体验。
- **一键零成本部署**：纯静态前端结构，支持零成本部署于 Vercel、GitHub Pages 或 CDN/OSS 静态托管服务。
- **安全开发代理**：本地开发支持使用个人 API 密钥发起代理请求，密钥由 Vite 服务器中转，无需担心前端泄露。
- **裂变解锁与留存**：内置微信朋友圈扫码分享拦截与额度重置机制，提升流量转化与留存。

## 快速启动

### 1. 克隆项目
```bash
git clone https://github.com/WT-Agent/ai-cehua.git
cd ai-cehua
```

### 2. 安装依赖
项目强制使用 pnpm 作为包管理器：
```bash
pnpm install
```

### 3. 配置本地开发环境变量
复制并修改环境变量配置文件：
```bash
cp .env.example .env
```
根据微应用的功能类型，在 `.env` 中配置您的开发者密钥：
- `DEEPSEEK_API_KEY`: 您的 DeepSeek 开发者 API 密钥（用于文本生成任务）
- `DASHSCOPE_API_KEY`: 您的通义千问/通义万相开发者 API 密钥（用于多模态与生图任务）

### 4. 启动本地开发服务
```bash
pnpm dev
```
启动成功后在浏览器访问控制台输出的地址即可。

### 5. 生产构建打包
```bash
pnpm build
```
打包后生成的 `dist` 目录即为纯静态网页资源，可直接上传部署。

## 脚手架集成说明

本模板由私有总控仓库 `ai.wuxian.xyz` 中的 `@wuxian/cli` 脚手架统一管理，支持以下批量运维操作：

### 初始化或更新单个子项目

```bash
node bin/cli.js ai-cehua
```

脚手架将自动：
1. 读取子仓库的 `README.md` 首行作为 Prompt 主题。
2. 注入 Vue 3 静态页面结构及标准配置文件。
3. 保留原有的 `.git` 配置与 `README.md`，不覆盖个性化内容。

### 批量同步所有子项目

```bash
node bin/cli.js all
```

将模板的最新变更（如 SSO 逻辑、额度控制）一键同步至全部子项目。

### Agent 配置维护接口

```bash
# 读取子项目配置
node bin/cli.js get ai-cehua

# 写入/更新配置（支持热更新 prompt、model、title、temperature 等）
node bin/cli.js set ai-cehua prompt "你是一名资深商业策划总监..."
node bin/cli.js set ai-cehua model deepseek-chat
```

## 联系方式

- GitHub Issues: [提交反馈](https://github.com/WT-Agent/ai-cehua/issues)
- 邮箱: us@wuxian.xyz

## 打赏支持

如果本项目对您有帮助，欢迎请作者喝杯咖啡。您的支持是持续维护与更新的动力。

<div align="center">

**微信支付** | **支付宝**
:---:|:---:
<img src="https://ai.wuxian.xyz/assets/tenpay.png" width="200" alt="微信支付"> | <img src="https://ai.wuxian.xyz/assets/alipay.png" width="200" alt="支付宝">

</div>

## 版权与许可

本项目基于 MIT License 开源协议。

Copyright (c) 2026. All rights reserved.
