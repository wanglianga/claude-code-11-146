# 整数平移拼接台 · Integer Translation Stitch Console

一个**纯浏览器端**的两张同平面图像整数平移拼接工具：React + TypeScript 交互，Canvas 负责像素预览，
配准算法全部用 TypeScript 实现，工程（图像身份、参数、候选评分、确认合成、导出记录）落入浏览器 **IndexedDB**。
不调用任何外部识别服务，不发起任何网络请求（除加载自身静态资源外）。

> 坐标约定：像素方格左上角为整数锚点；图 A 原点固定在世界坐标 `(0,0)`；
> 图 B 左上角的候选位置为用户给定有限整数矩形内的 `(dx,dy)`。

---

## 1. 一键启动

### 方式 A：Docker / Compose（推荐交付方式）

```bash
docker compose up --build
# 打开 http://localhost:8080
```

镜像为多阶段构建：`node:22-alpine` 安装依赖并 `npm run build`，产物由 `nginx:1.27-alpine` 托管
（`Dockerfile`、`docker-compose.yml`、`nginx.conf` 已随仓库提供）。

### 方式 B：本地开发（Node 22）

```bash
npm install          # 若 /home/node/.npm 缓存目录有权限问题，可：
                     # npm_config_cache=/tmp/npm-cache npm install
npm run dev          # http://localhost:5173 （--host 0.0.0.0）
```

### 方式 C：生产构建 + 本地预览

```bash
npm run build        # tsc --noEmit 类型检查 + vite build，产物在 dist/
npm run preview      # http://localhost:4173
```

## 2. 测试账号 / 入口说明

本工程是**无后端、无登录、无账号体系**的本地浏览器工具，因此**没有测试账号或密码**；
打开页面即进入工作台，首屏会自动载入内置「主纹理对」并执行一次完整自动对齐。

功能验证入口：

- 左侧「内置代码纹理与已知裁片」提供 4 对确定性样本：
  - **主纹理对（真值 +37, −23）**：A 460×320 / B 380×280，默认每轴 −80..80 全范围；
  - **负位移对（真值 −41, +29）**；
  - **不同尺寸对（真值 +15, +12）**（小 B 完全位于大 A 内）；
  - **纯色多解对**（同色纯灰，所有合格偏移 SSD=0，按平局规则裁决到 `(0,0)`）。
- 也可把自己的**不透明 PNG** 拖入 A/B 槽位（或点「导入 PNG」）。

## 3. 验证方式与已执行的验证结论

所有结论均来自本仓库实际执行的命令（容器内 Node v22.14.0）。

### 3.1 自动化算法测试（30 项全部通过）

```bash
npm test             # vitest run，约 13 s
# 或 npm run verify （verbose 输出）
```

`tests/core.test.ts` 覆盖题目要求的全部判定场景：

| 类别 | 用例 |
| --- | --- |
| 灰度口径 | `round((R+G+B)/3)` 逐像素取值；alpha 不参与 |
| 坐标几何 | 正/负 dx、dy 的交叠矩形、双方局部起点、并集包围盒与世界原点；范围/配置校验；签名随源/范围变化 |
| 精确裁决 | BigInt 交叉乘比较 `S_a·n_b` vs `S_b·n_a`（含乘积超过 2^53 的用例）；平局链：重叠更大 → `|dx|+|dy|` 更小 → dx 升序 → dy 升序 |
| FFT | 小矩阵卷积索引映射精确到 `(dx,dy)` 乘积和；主样本填充长度 `Lx=Ly=1024`、1D 调用数、驻留数组字节数、计时与残差诊断完整 |
| 样本端到端 | 主纹理 `(37,-23)`、负位移 `(-41,+29)`、异尺寸 `(15,12)` 均被 FFT 与直接搜索命中且真值 SSD=0；主样本 5×5 窄窗 25 候选 |
| 引擎一致性 | 小型裁剪对 ±30 全范围（3721 位置）与主样本 ±8 窗口：**每个合格候选的 SSD 与排序与逐像素直接扫描完全一致** |
| 边界/无解 | `minOverlap` 恰等于真值重叠数 84 时入选、85 时出局；范围无任何合格候选时 `best=null` 且给出含最小重叠数值的原因 |
| 单像素巧合 | 构造全图唯一匹配对恰为 `(3,3)` 的 1×1 巧合：`minOverlap=2` 排除它；`minOverlap=1` 时它凭 SSD=0 胜出（证明门槛必要） |
| 取消 | 预取消的直接/FFT 搜索抛出 `SearchCancelledError`；取消后源像素字节不变 |
| 合成与导出 | 平均四舍五入（奇数和向上）、非重叠原样拷贝、空洞 alpha=0；主样本重叠/A-only/B-only 抽样像素核对；**pngjs 编码→解码往返后 460×343=157,820 像素 RGBA 与规则合成逐像素一致**；透明空洞 PNG 往返保留 alpha |

最近一次执行结果：`Test Files 1 passed (1)` / `Tests 30 passed (30)`。

### 3.2 类型检查与生产构建

```bash
npm run typecheck    # tsc --noEmit，strict + noUnusedLocals，通过（exit 0）
npm run build        # tsc + vite build，通过；产物 index js ≈ 207 KiB（gzip ≈ 71 KiB）、css ≈ 13.3 KiB
```

### 3.3 真实浏览器端到端冒烟（26 项断言全部通过）

```bash
npm run smoke        # 用 playwright-core 驱动本机 Chromium 访问 http://127.0.0.1:4173
```

> 本隔离容器无系统 Chromium、无 root apt，冒烟使用 `playwright-core` 下载的 Chromium 131，
> 并通过 `scripts/setup-chromium-deps.sh` 以 `apt-get download` + 本地解压 + `LD_LIBRARY_PATH`
> 补齐 41 个依赖库；该脚本仅为离线验证用途，**Docker 交付镜像不需要浏览器**。

`scripts/browser-smoke.ts` 实际执行并通过：

1. 首屏从 IndexedDB/样本启动，自动完成「FFT −80..80 全范围 + 5×5 直接复核」，DOM 裁决为 `(37,-23)`；
2. 诊断面板展示 `Lx=1024 × Ly=1024`、驻留数组清单、实际像素对求值；
3. 画布聚焦后方向键整数微调 `37→40→37`（Shift 步进 10，另有 ± 按钮与步进输入）；
4. 「差值 / 闪烁对比 / 重叠平均」三种预览切换无错误；
5. 点击 5×5 迷你热图最佳格，画布与详情同步到 `(37,-23)`；
6. 点击导出后**立即按方向键把画布拖到 (38)**：导出使用点击瞬间快照 `(37,-23)`（JSON 中 offset 仍为 37），
   界面拖动生效且不被导出流程覆盖；浏览器实际下载 PNG + JSON 两个文件；
7. 应用内「重读成品」报告 `重读 157,780 px 一致`；冒烟脚本再用 pngjs + 核心合成逻辑在 Node 侧
   **独立重读下载的 PNG**：尺寸 460×343、全部 157,820 个 RGBA 像素与规则合成 `mismatches=0`、
   左上角空洞 `alpha=0`；JSON 的 `worldOrigin={x:0,y:-23}`、`offset=(37,-23)`、
   两源 SHA-256 身份、灰度/合成规则、`exportVerify.ok=true` 全部断言通过；
8. 刷新页面：导出历史（IndexedDB Blob/记录）、拖动位置 `dx=38`、候选热图（backing 宽 1338）均恢复；
9. 全程无未捕获 `pageerror`、无 console error。

冒烟产物（截图、下载的 PNG/JSON）保存在容器 `/tmp/stitch-smoke/`。

## 4. 操作指南

1. **准备图像**：载入内置样本，或分别导入 A/B 两张不透明 PNG（也可拖拽到槽位）。
   导入后自动按 `gray = round((R+G+B)/3)` 生成 8 位灰度；原始 PNG 以 Blob 存入 IndexedDB，源文件只读不改。
2. **设置范围**：填写 dx/dy 的有限整数闭区间与「最小重叠像素数」，可点 `每轴 −80..80` 等预设，或「应用范围」。
   改源或改范围会使旧候选签名失效（热图加遮罩、不可点选，状态条提示），旧搜索结果不会覆盖当前拖动位置。
3. **自动对齐**：点「① 自动对齐：FFT 全范围 + 5×5 直接复核」。
   - FFT 路径：零填充长度 `Lx=nextPow2(Aw+Bw-1)`、`Ly=nextPow2(Ah+Bh-1)`，A 与双向翻转的 B 做 2D FFT 卷积；
     `S(dx,dy)=ΣA²重叠+ΣB²重叠−2·C(dx,dy)`，平方项走二维前缀和；
   - FFT 相关值四舍五入到最近整数并核对残差（阈值 0.25），不可信候选自动回退逐像素直接复核；
   - 随后围绕 FFT 最佳做 exactly 5×5 的**逐像素直接重算**，最终采用窄窗直接裁决；界面显示两者是否一致。
   - 也可单独运行「仅 FFT 全范围」「直接全范围参考扫描」（后者是权威基准，分块让出事件循环、可取消、带进度）。
4. **检查与微调**：
   - 候选热图：颜色为归一化 `S/n`（绿好红差，灰格=重叠不足），白框=最佳、紫框=选中；悬停看 n/SSD，点击移动画布；
   - 候选详情：重叠世界矩形、重叠尺寸、像素对分母 n、SSD 分子 S、`S/n`、RMS、双方局部起点、引擎/残差/名次；
   - 画布：指针拖拽（按缩放换算为整数像素）、聚焦后方向键（Shift×10）、± 按钮、归零；
   - 预览模式：**重叠平均**（=导出规则）、**闪烁对比**（300ms 交替 A/B 原 RGB）、**差值**（重叠区原 RGB 通道绝对差 ×4 放大）；
     画布上叠加 A/B 边界与黄色虚线真实交叠框。所有预览均来自原 RGB。
5. **确认与导出**：
   - 「确认采用自动最佳」/「确认采用当前手动位置」写入独立确认版本；
   - 「导出 PNG 与 JSON」以点击瞬间的当前位置为快照：按并集包围盒合成（非重叠沿用原像素、
     重叠逐通道 `round((A+B)/2)`、空洞透明），Canvas 编码无损 PNG；
   - 同时下载 `<名>_dx.._dy...png` 与 `.json`（清单含两源 id/名称/尺寸/像素 SHA-256/原始 PNG SHA-256、
     偏移、世界原点、输出尺寸、放置矩形、灰度口径、合成规则、评分与重读校验结果）；
   - 导出记录与 PNG Blob 写入 IndexedDB，可在「导出历史」重复下载或「重读成品校验」；导出期间可继续拖动。
6. **取消**：搜索中可点「取消搜索」，协作式令牌在候选分块/FFT 让出点生效；取消只停止计算，不删除图像与已有工程。
7. **刷新恢复**：工程文档（源元数据、范围、草稿位置、选中、确认、最近全范围/窄窗候选、导出历史、版本号、预览模式）
   防抖写入 IndexedDB，页面隐藏时兜底写入；导入源的原始 PNG 与导出 PNG 在 Blob 仓库中，样本按确定性种子再生且身份一致。

## 5. 目录结构

```
├── Dockerfile / docker-compose.yml / nginx.conf   # 一键容器化静态部署
├── index.html
├── vite.config.ts                                  # React 插件 + vitest 配置
├── scripts/
│   ├── browser-smoke.ts                           # Playwright 端到端冒烟（npm run smoke）
│   └── setup-chromium-deps.sh                     # 无 root 容器内补 Chromium 依赖（可选）
├── tests/core.test.ts                             # 30 项算法/合成/PNG 往返验证
└── src/
    ├── main.tsx / App.tsx / styles.css
    ├── core/
    │   ├── types.ts            # 全部领域类型
    │   ├── prng.ts             # mulberry32 / FNV / uid
    │   ├── gray.ts             # round((R+G+B)/3) 灰度 + SHA-256
    │   ├── geometry.ts         # 重叠矩形/并集包围盒/范围校验/签名/无解原因
    │   ├── adjudicate.ts       # BigInt 交叉乘 + 平局链（直接/FFT 共用）
    │   ├── directSearch.ts     # 逐候选直接评分、分块异步搜索、取消令牌
    │   ├── fft.ts              # radix-2 2D FFT、互相关映射、平方积分图、诊断数组
    │   ├── fftSearch.ts        # FFT 算分 + 取整残差核对 + 不可信候选直接复核
    │   ├── compose.ts          # 并集合成规则 + RGBA 逐像素比对
    │   ├── preview.ts          # 平均/差值预览像素（原 RGB）
    │   ├── samples.ts          # 4 对代码生成纹理与已知平移裁片
    │   ├── manifest.ts         # 导出 JSON 清单
    │   ├── idb.ts              # IndexedDB kv/blobs 封装
    │   ├── browserMedia.ts     # PNG 解码/编码/下载
    │   └── exportVerify.ts     # 导出 PNG 重读核对
    ├── state/
    │   ├── types.ts
    │   └── useStitchProject.ts # 工程状态编排：版本/世代令牌/取消/持久化/导出快照
    └── components/             # SourcePanel / Stage / PositionBar / SearchPanel
                                # Heatmap(+NarrowGrid) / CandidateInspector
                                # DiagnosticsPanel / ExportPanel / Thumb / Toasts
```

## 6. 关键正确性说明

- **评分与裁决**：分数定义为 `S/n`（`S=Σ(grayA−grayB)²` 为精确整数分子）。排序不使用浮点除法比较，
  而是 `BigInt(Sa)*BigInt(nb)` 与 `BigInt(Sb)*BigInt(na)`；展示用均值仅用于热图配色与详情。
- **FFT 不改变裁决**：FFT 只替代乘积项的算分工作；平方项由精确整数前缀和给出，相关值取整后核残差，
  可疑候选直接用像素循环复核；最终排序函数与直接搜索完全相同；标准流程再以 5×5 直接重算兜底。
  自动化测试逐候选证明两引擎 SSD/排序一致，浏览器冒烟证明端到端裁决一致。
- **真实重叠**：无论直接扫描还是 FFT 公式，计数与像素对都来自 `overlapRect` 的真实交叠；
  FFT 填充长度 ≥ `Aw+Bw-1` / `Ah+Bh-1` 为 2 的幂，线性卷积无循环混叠；零填充区与循环相关区不计入 n。
- **像素级交付**：导出与预览共用 `composeUnion`，浏览器导出后会把 PNG 解码回来逐像素比对；
  CI/本地测试还用 pngjs 独立编解码并核对原点坐标与全部像素，不以「视觉差不多」作为对齐正确的依据。
- **隐私**：所有图像与计算均在本地浏览器完成，无后端、无外部服务、无遥测。
