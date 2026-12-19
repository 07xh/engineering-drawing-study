<div align="center">
  <img src="favicon.svg" alt="DraftAI 图标" width="80" height="80" />
  <h1>DraftAI · 工程制图自动解题与动态作图系统</h1>
  <p><strong>面向个人学习的 AI 工程制图条件审核、独立数学求解与 V5 逐笔动态作图系统</strong></p>
  <p>
    <a href="DEPLOY.md">部署与发布手册</a> ·
    <a href="public-use.html">公开使用与隐私说明</a> ·
    <a href="docs/architecture/DA-OPEN-SOURCE-ACCELERATION-REUSE-20261025.md">整题交付策略</a> ·
    <a href="docs/architecture/DA-V9-GEOMETRY-LOGIC-PLAN-20261029.md">V9 推理规范</a> ·
    <a href="https://github.com/07xh/engineering-drawing-study/issues/377">验收总单 #377</a>
  </p>
  <p>
    <a href="https://github.com/07xh/engineering-drawing-study/actions/workflows/check.yml">
      <img src="https://github.com/07xh/engineering-drawing-study/actions/workflows/check.yml/badge.svg" alt="Validate study site" />
    </a>
    <a href="https://github.com/07xh/engineering-drawing-study/actions/workflows/core-math.yml">
      <img src="https://github.com/07xh/engineering-drawing-study/actions/workflows/core-math.yml/badge.svg" alt="Core Math" />
    </a>
    <a href="https://github.com/07xh/engineering-drawing-study/actions/workflows/workbench.yml">
      <img src="https://github.com/07xh/engineering-drawing-study/actions/workflows/workbench.yml/badge.svg" alt="Workbench" />
    </a>
    <img src="https://img.shields.io/badge/Node.js-22-339933.svg" alt="Node.js: 22" />
    <img src="https://img.shields.io/badge/Runtime-Cloudflare%20Workers%20Assets-f38020.svg" alt="Cloudflare Workers Assets" />
  </p>
</div>

---

## 项目简介

**DraftAI（`engineering-drawing-study`）** 是一款供学生个人学习使用的 **AI 工程制图自动解题与动态作图系统**。陌生题图经人工审核条件后，由独立几何与数学求解内核完成计算和验证，并通过唯一 **V5 时间轴**逐笔动态作图；二维第一角法投影（V/H/W）与三维视图共享同一 `Geometry Scene` 数学结果。

> **定位边界**：本项目不是教师课程网站、固定题库、预制动画播放器或完整 CAD 软件。对未识别、条件冲突、数学欠约束或当前不支持的题型，系统遵循 **fail-closed** 原则明确提示，不生成伪装为标准答案的动画。

---

## 核心使用流程与功能模块

**题图输入 → AI 识别候选 → 人工确认/修正 → 数学求解与验证 → 自动构造作图步骤 → V5 动态逐笔绘制**

| 阶段 | 模块 / 目录 | 核心能力与约束 |
| --- | --- | --- |
| **条件识别与审核** | `recognition/` · `project/` | 提取点、有限线段、圆、圆弧、R/Φ 尺寸、角度与尺寸线，保留原图坐标与来源信息，允许用户直接修正不确定候选 |
| **核心数学内核（M0–M3）** | `core/` · `engines/` | 单位与数值精度（M0）、拓扑与约束结构（M1）、残差/分支/局部自由度与证据（M2）、解析与构造求解（M3），区分唯一解、多解、无解、欠约束与不支持 |
| **V9 逻辑推理与全局签收** | `workbench/` · `integration/` | 从已确认点线面/尺寸/投影对应建立关系约束，前向/反向推导并保留多分支与可审计证据，经 M4/M5 全局认证后签发正式 V5 |
| **动态图工作台（V5）** | `labs/` · `ui-next/` | V5 逐笔绘图、暂停/继续、调速、进度拖动、步骤回退、辅助线开关、黑白图纸、线段点选与自动聚焦；条件修订后旧结果与步骤自动失效 |
| **复核与导出** | `export/` · `benchmark/` | 区分确认结果与待确认分支，支持已验证题型的 SVG / 分步图纸 ZIP 导出与独立基准校验 |

### 当前可用与尚未完成

- **已存在的基础工具与已合并主链**：包含点的三面投影、圆弧连接、几何约束与自由度分析（含本地打包的 Three.js 3D 视图）、辅助作图与专项实验页；以及二维正式意图/V5 主链（`#394`–`#396`）、本机协调/存储/确认 API（`#495`/`#499`/`#502`）、受限圆锥截线分类与无交线展示（`#503`）、共享 Geometry Scene（`#505`）和极大坐标方向与 mm 单位校验（`#506`）。
- **明确尚未完成（不能宣称已交付）**：任意新图片的端到端 AI 自动识别与通用求解、真实公共图像审核与本地项目 UI、完整文件导入导出、单会话二维/三维联动选择及 V5 同步、非椭圆有限圆锥截线、全部虚实线证明、未带答案原题整题盲测、私人题图上传服务，以及完整的 Cloudflare Production Active 与 Android 实机验收。

---

## 技术架构与目录结构

```mermaid
flowchart LR
    IN["人工确认 ProblemDraft<br/>(recognition / project)"]
    M0["M0 数值与单位<br/>(core/numeric)"]
    M1["M1 几何拓扑与约束<br/>(core/topology · constraints)"]
    M2["M2 残差 / 分支 / 局部自由度<br/>(core/results)"]
    M3["M3 解析与构造求解<br/>(engines/planar · projection · spatial)"]
    SCENE["版本化 Geometry Scene<br/>(2D 第一角法 V/H/W 共享 3D)"]
    V5["ConstructionIntent → Step DAG<br/>→ 唯一 V5 时间轴工作台"]
    M5["M5 独立题图 / 数学 / 线上验收<br/>(tests · benchmark)"]

    IN --> M0 --> M1 --> M2 --> M3 --> SCENE --> V5 --> M5
```

```text
engineering-drawing-study/
├── core/               # M0–M2 基础内核：numeric、geometry、topology、constraints、projection、contracts、results、adapters
├── engines/            # M3 专业求解引擎：constraints-2d、planar、projection、spatial
├── recognition/        # 尺寸标注、箭头引线与浏览器端 OCR 候选提取及夹具
├── project/            # 人工审核后的 C1/C2/C3 题图预检与联动场景输入
├── workbench/          # 正式 V5 预览构建、原生 DXF/几何步进证据与工作台测试
├── integration/        # 跨模块确认态到 V5 的端到端集成桥接
├── export/             # 已验证圆弧连接题型的 SVG 与分步图纸 ZIP 导出
├── labs/               # 公开与实验几何工具页面（点投影、DOF 实验室、自由建模、切触约束等）
├── ui-next/            # 隔离迭代的新版工作台 UI 预览层
├── knowledge/          # 教材研究样本与参考资料（不进入公开白名单产物 dist/）
├── benchmark/          # 覆盖度索引、独立对照与验收基准
├── scripts/            # 静态白名单构建（build-static.cjs）与全套数学/UI/公开边界校验脚本
├── tests/              # 数学、平面、投影、属性测试（fast-check）、CAD/OCCT 与 UI 回归测试
├── docs/               # 架构规范、M0–M5 审计证据、QA 报告与第三方声明
├── .github/workflows/  # CI 校验（check/core-math/planar-math/point-projection/workbench 等）与 Wrangler 部署
├── wrangler.jsonc      # Cloudflare Workers Assets 配置（仅发布 ./dist）
├── DEPLOY.md           # 公开白名单构建与 GitHub Actions → Wrangler 部署手册
├── public-use.html     # 公开使用范围与隐私说明页
└── package.json        # Node 22 开发与打包依赖（esbuild / three / fast-check / linkedom）
```

### 架构与开发门禁

- **禁止一题一开发**：严禁针对单道教材题编写特判、预制答案、独立求解引擎或手写动画播放器；几何与投影能力必须沉淀为可复用数学模块。
- **强制分层边界**：M2 不得反向依赖 M3；可信求解与相机/显示变换严格隔离；纯二维题不得凭空构造三维结果；未证明的遮挡、分支与唯一性必须 fail-closed。
- **状态独立核验**：**提交、CI 通过、合并 `main`、Cloudflare 构建成功、线上实测**属于彼此独立的状态，不得互相代替。

---

## 快速开始与本地验证

### 环境要求

- **Node.js**：22（与 CI 保持一致）

### 安装依赖与构建公开静态站点

```bash
# 安装锁定版本的构建与测试依赖（esbuild、three、fast-check、linkedom）
npm install --no-package-lock --no-audit --no-fund

# 按公开白名单构建 dist/（并本地打包 Three.js，不依赖外部 CDN）
node scripts/build-static.cjs

# 校验静态依赖与白名单产物完整性
node scripts/check-static-site-dependencies.cjs
node scripts/check-three-viewer-bundle.cjs
```

### 运行测试与 UI 预览构建

```bash
# 运行新版隔离 UI 测试与预览构建（输出至 dist-ui-next/）
node --test tests/ui/*.test.cjs
node scripts/build-static.cjs --ui-preview

# 运行基于 fast-check 的独立属性预言测试
node --test tests/property/*.test.cjs
```

完整校验脚本清单见 [`.github/workflows/check.yml`](.github/workflows/check.yml)；Cloudflare Worker 生产部署与白名单核验流程见 [`DEPLOY.md`](DEPLOY.md)。

---

## 使用环境与安全边界

- **多端可读性**：优先兼容 Android 平板、手机与桌面浏览器，注重手指与手写笔操作及图纸可读性。
- **公开白名单构建**：生产部署**仅发布 `dist/`**，严禁将仓库根目录 `.` 直接作为站点发布；`scripts/build-static.cjs` 仅复制白名单基础工具，教材专属页面与原题审核资料不进入公开产物。
- **隐私与密钥边界**：在建立完整服务端身份认证、私密对象存储与上传配额前，**不开放私人题图上传**；模型密钥、个人作业照片、教材扫描件与私人记录严禁进入公开仓库、`dist/` 或前端脚本。详见 [`public-use.html`](public-use.html) 与 [`DEPLOY.md`](DEPLOY.md)。

---

## 相关文档与权威决议

- [`DEPLOY.md`](DEPLOY.md) — 公开白名单构建与 GitHub Actions + Wrangler 部署操作手册
- [`public-use.html`](public-use.html) — 公开使用范围与隐私边界说明
- [`QA_REPORT.md`](QA_REPORT.md) — 质量验证报告
- [`docs/architecture/DA-OPEN-SOURCE-ACCELERATION-REUSE-20261025.md`](docs/architecture/DA-OPEN-SOURCE-ACCELERATION-REUSE-20261025.md) — 现行整题交付优先策略
- [`docs/architecture/DA-V9-GEOMETRY-LOGIC-PLAN-20261029.md`](docs/architecture/DA-V9-GEOMETRY-LOGIC-PLAN-20261029.md) — V9 几何逻辑推理专项实施规范
- [`docs/third-party-notices/`](docs/third-party-notices) — 第三方开源声明与许可证文件
- 权威 Issue 决议：[产品总纲 #340](https://github.com/07xh/engineering-drawing-study/issues/340) · [数学及证据 #372](https://github.com/07xh/engineering-drawing-study/issues/372) · [开发与发布制度 #152](https://github.com/07xh/engineering-drawing-study/issues/152) · [当前验收总单 #377](https://github.com/07xh/engineering-drawing-study/issues/377) · [共享 Geometry 与统一工作台 #497](https://github.com/07xh/engineering-drawing-study/issues/497) · [圆锥真实缺口 #504](https://github.com/07xh/engineering-drawing-study/issues/504)
