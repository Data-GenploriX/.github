# Data-GenploriX

**研究组织：探索 AGI 架构，推动数据社会化。**  
**A research organization exploring AGI architectures and advancing data socialization.**

---

## 中文

### AGI 架构探索

以元认知服务为核心，探索智能体如何在持续交互中形成自我，并通过外设与移动设备扩展感知和沟通。

- **[metaself-service](https://github.com/Data-GenploriX/metaself-service)**（原计划名 `dsh-metaself`；私有仓库 · v0.4 主体运行时）
  MetaSelf 主体的常驻运行与 DSH 接入：Manager 托管 v0.4 subject runtime，包含元认知评估、L1/L2 人格动力学、按 mode 的持久记忆与事件账本、安静时段自主反思、DSH 工具执行与逐次审批、图片输入。live subject 已迁移到 `engine=v04`，通过 DSH 0.4.0-rc.2 的 `metaself/subject` provider 对话；2026-12-31 全量测试 625/625 通过。旧 `dsh-persona-memory` 作为历史原型保留，旧插件已禁用。

- **dsh-realable**（本地原型 · 尚未单独建仓）
  通过外设把感知与“在场感”接入元认知。已完成场景图、空间记忆、行为、轮次、存储等 v1 设计，以及 YOLO 感知、骨架/agent 循环和仿真 demo。

- **[dsh-common-remote](https://github.com/Data-GenploriX/dsh-common-remote)**（公开仓库 · v1.0.0 稳定版）
  DSH 插件 / 手机端 PWA 桥：在 iOS / Android 上与 DSH、OpenClaw 智能体对话——扫码配对、审批、附件、Web Push、Cloudflare 隧道、可扩展适配器。P7 群聊暂缓，P8 聊天记录待规划。

### 数据社会化

构建数据社会化的基础设施，让数据在个人、组织与企业之间可治理、可流通、可使用。

- **[commonbase](https://github.com/Data-GenploriX/commonbase)**（私有仓库 · v1 收口/硬化中，尚未 GA）
  面向个人、组织和企业的通用数据中台：数据管理与元数据/目录、自助与多维分析、计算引擎接入、任务调度，以及数据产品目录、版本审核、申请审批、授权、API/CSV 交付与审计。Phase 8 已完成、v1 核心能力闭环；当前进行 v1 收口与安全/生产镜像硬化，Phase 9 分布式与多节点未开工。

- **[commoninfra](https://github.com/Data-GenploriX/commoninfra)**（私有仓库 · v0.1.0 已发布，后续版本未发布）
  以插件/可选能力提供场外数据流通服务：文件分享连接器、隐私计算（PSI/PIR）与数据沙箱。v0.1.0 已发布；主分支后续包含隐私 P1 OPRF、沙箱 P0.5 等硬化，尚未作为新版本发布。CR 安全/可靠性加固分支 `fix/cr-hardening` 已完成 W0–W16 并通过最终验证，但尚未合入 main、未发布。

### 项目状态（截至 2026-12-31）

| 项目 | 可见性 | 当前状态 |
|---|---|---|
| [metaself-service](https://github.com/Data-GenploriX/metaself-service) | 组织内私有 | v0.4 主体运行时已 live；live subject 使用 `engine=v04`；全量测试 625/625 |
| [dsh-common-remote](https://github.com/Data-GenploriX/dsh-common-remote) | 公开 | v1.0.0 稳定版；DSH 0.4 兼容；P7/P8 未做 |
| [commonbase](https://github.com/Data-GenploriX/commonbase) | 组织内私有 | Phase 8 完成；v1 收口/硬化中，尚未 GA；Phase 9 未开工 |
| [commoninfra](https://github.com/Data-GenploriX/commoninfra) | 组织内私有 | v0.1.0 已发布；CR 加固分支验证完成，未合入/未发布 |
| dsh-realable | 本地原型 | 设计与原型 demo；尚未单独建仓 |
| [dsh-persona-memory](https://github.com/PaangGaaSam/dsh-persona-memory) | 公开（历史原型） | 旧插件已禁用，由 metaself-service 接替 |

---

## English

### AGI Architecture Exploration

Centered on metacognitive services, we explore how agents can form a persistent self through continuous interaction, and extend their perception and communication through peripherals and mobile devices.

- **[metaself-service](https://github.com/Data-GenploriX/metaself-service)** (formerly planned as `dsh-metaself`; private · v0.4 subject runtime)
  MetaSelf's resident subject runtime and DSH integration: a Manager-hosted v0.4 subject runtime with metacognitive evaluation, L1/L2 persona dynamics, per-mode persistent memory and event ledger, idle reflection, DSH tool execution with per-call approval, and image input. The live subject is on `engine=v04`, running through the `metaself/subject` provider on DSH 0.4.0-rc.2; 625/625 tests passed on 2026-12-31. The former `dsh-persona-memory` remains a historical prototype, with its old plugin disabled.

- **dsh-realable** (local prototype · no standalone repository yet)
  Brings perception and a sense of presence to metacognition through peripherals. The v1 design (scene graph, spatial memory, behavior, turn-taking, storage, etc.) and local prototypes (YOLO perception, skeleton/agent loop, simulation demos) are in place.

- **[dsh-common-remote](https://github.com/Data-GenploriX/dsh-common-remote)** (public · v1.0.0 stable)
  A DSH plugin / mobile PWA bridge for chatting with DSH and OpenClaw agents on iOS and Android — QR pairing, approvals, attachments, Web Push, Cloudflare tunnel, and pluggable adapters. P7 group chat is deferred and P8 chat history is planned.

### Data Socialization

Building infrastructure for data socialization: making data governable, circulable, and usable across individuals, organizations, and enterprises.

- **[commonbase](https://github.com/Data-GenploriX/commonbase)** (private · v1 hardening in progress, not yet GA)
  A general-purpose data platform for individuals, organizations, and enterprises: data management and metadata/catalog, self-service and multi-dimensional analytics, compute-engine integration, task scheduling, and data-product catalog, version review, applications/approvals, grants, API/CSV delivery, and audit. Phase 8 is complete and the v1 core loop is closed; v1 hardening is in progress, and Phase 9 (distributed/multi-node) has not started.

- **[commoninfra](https://github.com/Data-GenploriX/commoninfra)** (private · v0.1.0 released; later versions unreleased)
  Off-site data circulation capabilities provided as plugins/optional modules: a file-sharing connector, privacy-preserving computation (PSI/PIR), and data sandbox. v0.1.0 is released; main contains post-release hardening (privacy P1 OPRF, sandbox P0.5, etc.) that has not yet been released as a new version. The `fix/cr-hardening` branch completed CR security/reliability hardening W0–W16 and final verification, but is not merged into main or released.

### Project Status (as of 2026-12-31)

| Project | Visibility | Current status |
|---|---|---|
| [metaself-service](https://github.com/Data-GenploriX/metaself-service) | organization-private | v0.4 subject runtime live; live subject on `engine=v04`; 625/625 tests |
| [dsh-common-remote](https://github.com/Data-GenploriX/dsh-common-remote) | public | v1.0.0 stable; DSH 0.4 compatible; P7/P8 not implemented |
| [commonbase](https://github.com/Data-GenploriX/commonbase) | organization-private | Phase 8 complete; v1 hardening, not yet GA; Phase 9 not started |
| [commoninfra](https://github.com/Data-GenploriX/commoninfra) | organization-private | v0.1.0 released; CR hardening verified on branch, not merged/released |
| dsh-realable | local prototype | Design and prototype demos; no standalone repository yet |
| [dsh-persona-memory](https://github.com/PaangGaaSam/dsh-persona-memory) | public (historical prototype) | Old plugin disabled; superseded by metaself-service |
