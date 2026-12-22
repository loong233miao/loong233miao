<p align="center">
  <img src="assets/hero-banner.svg" alt="Li ShangLong · 李尚龙 GitHub Profile Banner" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Role-Full--Stack_%26_AI_App-0ea5e9?style=flat-square" alt="Role" />
  <img src="https://img.shields.io/badge/ECJTU-IoT_Engineering_(2025--2029)-1e293b?style=flat-square" alt="ECJTU" />
  <img src="https://img.shields.io/badge/ACM-School_Team_Member-6366f1?style=flat-square" alt="ACM" />
  <img src="https://img.shields.io/badge/Base-Nanchang_%7C_Remote_OK-10b981?style=flat-square" alt="Location" />
  <a href="mailto:llynla233@163.com"><img src="https://img.shields.io/badge/Email-llynla233%40163.com-ea580c?style=flat-square&logo=maildotru&logoColor=white" alt="Email" /></a>
</p>

## 👋 关于我

我是 **李尚龙（Li ShangLong）**，**华东交通大学 · 物联网工程** 本科生（2025–2029），**校队 ACM 成员**，也是一名热衷折腾工程工具、AI 应用与开源工作流的科技爱好者。

平时习惯把 GitHub 当作自己的工程档案库——从需求拆解、架构设计、分支管理、自动化测试到验收文档，尽量让每一个项目都能**跑得起来、对得上账、经得起复查**。擅长结合 Codex、Qoder 等 AI 辅助编程工具加速原型验证与复杂迭代，同时始终坚持**确定性校验、数据溯源、边界兜底与可验证交付**。

- 🔭 **当前重点**：AI 应用工程化（「规则引擎 + 大模型」双轨架构、防幻觉校验）、全栈 Web / 小程序交付、三维交互可视化
- 🧩 **工程日常**：Python / FastAPI / SQLite · JavaScript / Node.js · 微信小程序 / CloudBase · Three.js / WebGL
- 🏆 **近期荣誉**：**阿里云天池 2026 Qoder 高校创造力大赛**总决赛赛道 **第 8 名、三等奖**（代表作：格物课堂）
- 💼 **求职意向**：互联网 **全栈开发 / AI 应用开发**（实习 / 远程协作 / 期望城市：南昌，异地可远程办公）

---

## ⚙️ 我的工程习惯

<p align="center">
  <img src="assets/engineering-principles.svg" alt="我的 AI 协作与工程工作流" width="100%" />
</p>

- **先确认需求，再动手开发**：开工前先对齐目标场景、核心流程、数据结构与验收标准，把模糊需求拆成边界清晰的小任务，避免边写边跑偏。
- **AI 辅助小步迭代，步步测试 + Git 留痕**：借助 Codex、Qoder 等 AI 编程工具分步推进实现；每完成一个小模块就立刻运行对应测试验证，确认无误后及时 `git commit` 保存快照（按功能与验证阶段切分分支，保留清晰变更记录与 PR 检查模板，仓库严格排除密钥、运行库与本地私有数据），确保每一步都可追溯、可回滚。
- **AI 编码期间，并行做全局审查**：不当「甩手掌柜」——在 AI 推进当前任务的同时，同步回头审视整个项目的目录结构、模块耦合、安全边界、性能与交互体验，主动发现不合理设计、潜在隐患或冗余复杂度并及时纠偏。
- **收尾做全量「大测试」，如实记录边界**：全部功能完成后，集中跑通 `unittest`、`node --test`、静态结构检查与 Playwright 浏览器端到端回归测试，并在文档中如实区分「已验证」「合成演示」与「待验证边界」，同时沉淀技术取舍与踩坑复盘。

---

## 🚀 精选项目

### 公开仓库（点击直达源码与图文演示）

| 项目 | 定位与解决的问题 | 核心技术栈 | 工程亮点 / 进展 |
| --- | --- | --- | --- |
| [**火眼 HUOYAN**](https://github.com/loong233miao/huoyan) | A 股财报确定性核查与深度研究工作台：算清利润/现金/产销存并钉回 PDF 原页，支持 AgentArts 观点验真 | `Python` `FastAPI` `SQLite` `Decimal` `pypdfium2` `RapidOCR` `AgentArts` `Docker` | 最新 `codex/research-preview` 分支 59 个后端模块 · 90 个测试文件（491+ Python 用例）· 4 份真实年报残差 `0.00` 元 · 华为 ICT 大赛创新赛参赛项目 |
| [**AI直谈**](https://github.com/loong233miao/aizhitan) | 微信小程序 × CloudBase 全栈平台：串起定制需求、双向匹配、富媒体沟通、试做交付与运营风控 | `微信小程序` `JavaScript` `Node.js 24` `CloudBase` `腾讯云语音转写` `node --test` | 三套环境隔离（试点 / 双机 / 多人内测 0.4.2）· 22 页静态检查 0 错 · 142 项自动化测试通过 · 金种子杯参赛项目 |
| [**Zhihu-Spider**](https://github.com/loong233miao/Zhihu-Spider) | Agent 友好型知乎内容批量采集与离线检索归档工具（CLI + 离线阅读器） | `Python 3.10+` `PowerShell 7` `Edge 自动化` `JSONL` `HTML / Markdown` | 支持 `doctor` / `--dry-run` 安全预览 · 遇验证人工接管 · 5 种离线导出 · 17/17 单元测试通过 |

### 竞赛在研 / 待开源整理项目

> 以下项目已完成可运行演示版本交付并进入评审或获奖阶段，源码整理与脱敏后将陆续同步至 GitHub：

| 项目 | 简介与技术栈 | 竞赛进展 |
| --- | --- | --- |
| [**格物课堂**](https://tianchi.aliyun.com/forum/post/1114257) | 高中理化三维交互式工业场景教学平台（化学拜耳法 7 工段 + 物理聚变实验工厂《环心》）；`Three.js` `WebGL / ShaderMaterial` `ECharts` `SVG` `纯静态零 CDN 打包` | **阿里云天池 2026 Qoder 高校创造力大赛 · 总决赛赛道第 8 名、三等奖** · [展示帖](https://tianchi.aliyun.com/forum/post/1114257) |
| **几何视界** | 智能数学学习平台，打通三维几何展示、交互操作与 AI 辅助解题闭环 | 已提交 **TRAE AI 大赛** 评审 |

---

## 🧰 技术栈

| 领域 | 常用技术与工具 |
| --- | --- |
| **后端与数据工程** | Python (3.10–3.14) · FastAPI · Uvicorn · SQLite · `Decimal` 精确计算 · `pypdf` / `pypdfium2` / `pdfplumber` / Pillow / RapidOCR |
| **前端、三维与小程序** | JavaScript · 原生 HTML/CSS/JS（零构建交付）· Three.js (`WebGL` / `ShaderMaterial`) · ECharts · SVG · Node.js 24 · 微信小程序 · 微信云开发 (CloudBase) |
| **AI 应用工程化** | OpenAI 兼容协议 (`Responses` / `Chat Completions`) · 华为云 AgentArts · 「规则引擎 + AI 研判」双轨架构 · 数字防火墙防幻觉校验 · Agent 友好型 CLI |
| **测试、自动化与部署** | `unittest` · `node --test` · Playwright 浏览器自动化验收 · PowerShell / Windows Batch · Git 分支与变更留痕 · Docker Compose / Caddy |

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
</p>

---

## 📅 成长与项目时间线

- **2025.09 – 至今**：就读华东交通大学物联网工程本科，加入**校队 ACM**，持续进行算法训练与竞赛实践。
- **2026.11**：集中推进 **火眼 HUOYAN**（财报核查引擎 + AI 双轨 + 三维年报经营坐标）、[**格物课堂**](https://tianchi.aliyun.com/forum/post/1114257)（Three.js 理化工业 3D 课件）、**AI直谈**（小程序与 CloudBase 云开发）全栈落地；格物课堂获阿里云天池 2026 Qoder 高校创造力大赛第 8 名、三等奖。
- **2026.12**：开源 **Zhihu-Spider v1.1.0**（Agent 友好型知乎归档 CLI），迭代 **AI直谈多人内测版 0.4.2** 与 B1/B2 运营后台，启动 **几何视界**（TRAE AI 大赛），完善各仓库架构文档、目录说明与实机演示截图。

---

## 📫 联系我

- **GitHub**：[@loong233miao](https://github.com/loong233miao)（[查看全部仓库](https://github.com/loong233miao?tab=repositories)）
- **Email**：[llynla233@163.com](mailto:llynla233@163.com)
- **期待交流**：全栈工程实习、AI 应用落地、开源工具共建、算法竞赛与产品打磨

<p align="center">
  <sub>Made with curiosity, guardrails, and clean commits · © 2026 Li ShangLong</sub>
</p>
