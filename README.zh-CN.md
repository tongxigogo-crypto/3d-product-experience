# 3D 产品经验契约与双路线制作指南（3d-product-experience `v0.4.0`）

[English (README.md)](README.md) | **中文完整说明** | [在线样品：三面料 3D T 恤](https://tongxigogo-crypto.github.io/3d-product-experience/showcase/tshirt-v2.html) | [前后对比画册 Showcase](https://tongxigogo-crypto.github.io/3d-product-experience/showcase/) | [契约演示页](https://tongxigogo-crypto.github.io/3d-product-experience/)

> **许可：CC BY-NC 4.0，禁止商用。** 转载、翻译、摘要、改写都**必须署名并回链**，缺一项就不算合规。细则见 [NOTICE.md](NOTICE.md)。

一套面向 **Three.js / glTF / Blender** 的 3D 产品展示**开发规范、物理材质配方、AI Agent 技能与零依赖校验工具**。

它明确覆盖了实际生产中的**两条核心制作路线**——既支持**直接用 Three.js 在网页程序化出片**，也支持**用混元 3D 等模型先建模，再连接本机 Blender（MCP 实时桥 + 无头命令行脚本）精修、渲染并交付网页/小程序**——并把"我看着还行"变成可核查的工程记录：

1. 阻止展示页在迭代过程中悄悄改掉已经验收过的产品外观；
2. 把基线哈希、来源标注、隐私检查、桌面/手机双端视觉验收变成可执行门槛。

```sh
p3d validate --file manifest.json --strict --strict-privacy
```

---

## 两条核心制作路线（怎么干、何时选哪条）

开工前先按产品形态二选一；无论走哪条路线，都受同一套"冻结基线 + 来源隔离 + 双端视觉验收"契约约束：

| 对比维度 | 路线 1：直接使用 Three.js 在网页制作 | 路线 2：AI 3D（混元 3D 等）先建模 → 连接本机 Blender（MCP + 无头脚本）精修与渲染 → 网页/小程序交付 |
| --- | --- | --- |
| **核心方式** | 纯代码直接在浏览器用 Three.js 编写场景、几何、粒子与光影，无需外部 3D 建模软件 | 先由 **混元 3D / Tripo3D / 参数化脚本**出底模 → 通过 **本机 Blender** 完成拓扑清洗、材质调试与影棚渲染 → 导出轻量化 `.glb`、高清静帧/转盘与单文件网页 |
| **最适合场景** | 程序化几何、节日/气氛场景、`InstancedMesh` 大量重复结构、物理交互课件、9:16 竖屏视觉展示与短视频录屏 | 电商写实商品（T 恤卫衣等服饰、玻璃酒瓶、WPC 塑木型材等），需要自然垂坠褶皱、正反无串色高清印花、多材质一键切换与 Cycles 大片渲染 |
| **核心技术栈** | 在线多 CDN `importmap` 探测 **或** `esbuild` 离线 IIFE 单文件（双击 `file://` 可开）；`ACESFilmic` + `HalfFloat` 高阈值 `Bloom` + `RoomEnvironment` IBL | **实时 Blender MCP**（`get_scene_info` + 多视角 `look` 实时审片）**+** **无头 Blender CLI**（`--factory-startup --python-exit-code 1` 可复现脚本）**+** Cycles / OptiX / Three.js |
| **必读配方** | [`references/threejs-cinematic-single-file-recipe.md`](references/threejs-cinematic-single-file-recipe.md)<br>[`references/single-file-bundle-guide.md`](references/single-file-bundle-guide.md)<br>[`references/state-engine-architecture.md`](references/state-engine-architecture.md) | [`references/blender-mcp-and-headless-workflow.md`](references/blender-mcp-and-headless-workflow.md)<br>[`references/image-to-3d-pipeline.md`](references/image-to-3d-pipeline.md)<br>[`references/fabric-apparel-recipe.md`](references/fabric-apparel-recipe.md) |

```text
路线 1（直接 Three.js 网页制作）：
  设计意图 / 物理或数学规则
    ──► Three.js 场景（程序化几何 / InstancedMesh / ACESFilmic + threshold > 1.0 泛光 + RoomEnvironment）
    ──► 桌面与 9:16 竖屏验收（Console 0 报错 + ResizeObserver + window.__CAPTURE__(t)）
    ──► 交付：联网交互展示页 / 离线单文件 HTML / 录屏短视频

路线 2（混元 3D 等先建模 → 本机 Blender MCP 与无头精修渲染 → 多端交付）：
  实拍图 / 提示词
    ──► 混元 3D / Tripo3D / 参数化脚本生成初始底模（常含百万面或上万碎裂网格岛）
    ──► 连接本机 Blender 双轨协作：
          • 实时 MCP（port 9877 / Lab MCP）：交互式看视口、调灯位与材质表现
          • 无头脚本（--factory-startup --python-exit-code 1）：
            体素水密重构 → 3 材质槽正交 UV 隔离 → 4 视角+线框对抗审片
    ├──► 影棚渲染产出：全贴图打包 `.blend`、Cycles 剧照、可选独立显卡 4K / 360° 转盘渲染包
    └──► 实时网页产出：2~3 MB 干净 `.glb` + 零依赖单文件离线 HTML（桌面端 & 手机端双端实测）
```

### 路线 1 详解：直接使用 Three.js 在网页制作
当你做的是**粒子/灯光特效、程序化树/建筑/几何组装、教学实验课件或竖屏录屏网页**时，直接走路线 1：
- **在线 `importmap` vs 完全离线 IIFE 二选一**：
  - 联网演示/视频录屏页：多 CDN `importmap` 回退，HTML 极轻量；
  - 发给客户/微信/离线大屏：`esbuild` 打成 IIFE 单文件 + Base64 资产，彻底避开浏览器 `file://` 跨域报错。
- **电影级画面四件套**：`ACESFilmic` 色调映射 + `HalfFloatType` 后期缓冲 + `UnrealBloomPass`（**`threshold > 1.0`** 防白雾）+ `RoomEnvironment` IBL，配合 `layer 1` 孤立轮廓光（别忘开 `camera.layers.enable(1)`）和 `InstancedMesh` 降 Draw Call。
- **竖屏自适应**：用 `ResizeObserver` 绑定容器宽高，窄屏（`aspect < 0.85`）自动按比例拉远相机并微调高度，保证左右不被裁切、不与底部按钮撞车。

### 路线 2 详解：AI 3D 先建模 → 连接本机 Blender MCP / 无头渲染 → 网页交付
当你做的是**真实商品（衣服、酒瓶、地板型材、包装盒）**，AI 刚导出的原始模型往往面数虚高、网格碎裂或正反串色：
- **MCP 与无头脚本双轨并行（不互斥）**：
  - 连上本机 Blender MCP 后，Agent 能直接看场景结构与实时视口图，适合快速探索布光和材质；
  - 一旦定型，所有修模、UV 重投影、材质节点与导出必须沉淀到独立 `bpy` 脚本，用 `--factory-startup --python-exit-code 1` 无头运行，确保每次执行结果 100% 一致。
- **四视角 + 线框对抗审片**：每次改完模型与材质，强制出 **3/4 主视角、领口/瓶口特写、底部仰拍、线框图** 四类图逐张排查。
- **本机轻量预览 + 独显工作站大图分流**：不为了迁就轻薄本降低模型面数或贴图分辨率——本机用 Cycles 1080px 快速验模，同时一键打包内含全部贴图的 `.blend` 与 `OPTIX`/`CUDA` 渲染包，随时丢给独显主机跑 `2400px–4K` 商拍图或 360° 转盘序列。

---

## 实测样品展示：狗狗趣味拉链短袖 T 恤 `v2`（路线 2 迭代样品）

> 本样品完整演示 **路线 2** 的落地流程：AI 原始底模（15 万面 / 12,436 块碎片）→ 本机 Blender 无头体素水密重构与 3 槽位材质隔离 → Cycles 三面料影棚渲染 → 单文件离线 Three.js 网页交付。当前 `v2` 版本作为公开示范样品上线，后续视觉细节仍会继续迭代。

- **在线打开交互式 3D 预览页**：[Live 3-Fabric T-Shirt v2 (WebGL)](https://tongxigogo-crypto.github.io/3d-product-experience/showcase/tshirt-v2.html)
- **打开完整前后对比画册**：[Before / After & Cycles Showcase](https://tongxigogo-crypto.github.io/3d-product-experience/showcase/)

### 改造前后实测核心指标（`v1` 原版基线 → `v2` 水密重构版）

| 检查项 | `v1` 原版基线 | `v2` 水密重构版 | 实际视觉与性能变化 |
| --- | --- | --- | --- |
| **三角面数** | `150,000` | `65,000`（`-56.7%`） | 更轻快，同时褶皱过渡更柔和 |
| **独立碎片网格岛** | `12,436` 块碎片 | **`1` 块完整水密网格** | 彻底消除领口、下摆微裂纹与黑点噪面 |
| **开口边界边 / 非流形边** | `166,954` 条开口 | **`0` 开口 / `0` 非流形** | 边缘圆润收口，无破面撕裂 |
| **极端法线翻转（&gt;120°）** | `1,845` 处 | **`1` 处** | 高光连续，不再有一块块折痕暗斑 |
| **材质槽与领口隔离** | 2 槽（领口易发暗发灰） | **3 槽**（正面 / 背面 / 领口与袖口内衬） | 彻底隔绝印花渗色，并关闭薄壳自阴影接收 |
| **GLB / 离线 HTML 体积** | `7.47 MB` / `11.20 MB` | **`2.45 MB`（`-67.3%`） / `6.64 MB`（`-40.7%`）** | 零网络请求，桌面与手机端 `0` 报错/`0` 警告 |
| **面料切换能力** | 单一预设 | **3 套物理面料一键切换** | 纯棉精梳 260g / 水洗复古竹节棉 / 丝光精纺冰丝棉 |

### 1. 改造前后对比（原版穿模 vs 水密影棚重构 vs 拓扑线框）

| `v1` 原版网页（下摆插进灰地板+残留虚线） | `v2` Blender Cycles 3/4 影棚效果 | `v2` 水密重构拓扑线框（65,000 面） |
| :---: | :---: | :---: |
| ![v1 原版网页截图](docs/showcase/images/tshirt-v1-baseline.jpg) | ![v2 Cycles 3/4 渲染](docs/showcase/images/tshirt-v2-cycles-34.jpg) | ![v2 水密重构线框](docs/showcase/images/tshirt-v2-wireframe.jpg) |

*本案例定位并根治的四类典型缺陷：*
1. **下摆插进灰色地面**：原代码"先居中再缩放"，导致下摆往下多移了十几厘米；改为**先缩放再算包围盒居中**，将柔影垫在下摆下方。
2. **领口内部斜向黑灰片**：薄壳布料保持 `castShadow = true` 投射地面影，但必须设置 **`receiveShadow = false`**。
3. **碎裂网格缝隙**：单纯焊接无法消除大量碎片法线翻转；改用 **`0.0028m` 体素重构 → 三角化 → 减面 → 轻度曲率平滑**，一次收口为 1 块完整水密网格。
4. **底图杂线与灰框**：紧凑裁切主图案并做边缘羽化，合成为 `2048×2048` 洁净 `#F6F5F1` 纯棉底布。

### 2. 三种面料物理效果对比（Blender Cycles 影棚实拍）

**1 个水密母版 GLB + 3 张微织纹法线图**（网页端内存预平铺为 `1536×1536` `CanvasTexture`，避开 Three.js 主图与法线共用 `uvTransform` 的冲突）：

| ① `combed` · 260g 纯棉精梳棉 | ② `slub` · 水洗复古竹节棉 | ③ `mercerized` · 丝光精纺冰丝棉 |
| :---: | :---: | :---: |
| ![260g 纯棉精梳棉](docs/showcase/images/tshirt-fabric-combed.jpg) | ![水洗复古竹节棉](docs/showcase/images/tshirt-fabric-slub.jpg) | ![丝光精纺冰丝棉](docs/showcase/images/tshirt-fabric-mercerized.jpg) |
| 细腻柔雾哑光，微绒毛高光适中 | 暖米棉感 + 横纵向粗细竹节纱线肌理 | 冷白高织密 + 轻微丝光 Clearcoat 高光 |

### 3. 单文件离线网页实测截图（Chrome 桌面端 & 手机竖屏 `390×844`）

| 桌面端 `1280×800` | 实时调参面板（支持导出 JSON） | 手机竖屏 `390×844` 自适应构图 |
| :---: | :---: | :---: |
| ![WebGL 桌面端](docs/showcase/images/tshirt-web-desktop.jpg) | ![WebGL 调参面板](docs/showcase/images/tshirt-web-tuner.jpg) | ![WebGL 手机竖屏](docs/showcase/images/tshirt-web-mobile.jpg) |

> 以上所有公开预览图均已通过 `exiftool` 清理定位与元数据，并通过 `node src/cli.mjs privacy` 校验。

---

## 它防的三个真实事故

| 事故 | 现场长什么样 | 这里给什么 |
| --- | --- | --- |
| 资产漂移 | 有人重新导出 GLB，轮廓移了 4%，构建依然绿 | 清单必须携带冻结的 SHA-256，CI 可 diff |
| 演示冒充产品 | AI 生成的网格被当成 1:1 数字孪生，螺纹是编的，开合是猜的 | 强制标注 `demo`、记录 provenance、能力阶梯禁止装载产品没有的资产 |
| 测试绿、画面废 | lint/unit/build 全过，没人用手机打开过页面 | 桌面 + 手机双端视觉验收是独立硬门，自动化测试替代不了 |

---

## 仓库核心内容一览

| 模块 | 位置 | 作用 |
| --- | --- | --- |
| 契约与校验器 | `src/` & `references/product-capability-contract.md` | 零外部 npm 依赖的 `p3d validate` / `p3d privacy` 校验器与统一产品清单契约 |
| 双路线工作流手册 | `SKILL.md`<br>`references/blender-mcp-and-headless-workflow.md`<br>`references/threejs-cinematic-single-file-recipe.md` | 路线 1（Three.js 直出电影级单文件）与路线 2（Blender MCP + 无头脚本双轨流程、4 视角审片、显卡分流渲染） |
| 材质属性与几何配方 | `references/material-attribute-workflow.md`<br>`references/image-to-3d-pipeline.md`<br>`references/fabric-apparel-recipe.md`<br>`references/glass-liquid-optics-recipe.md`<br>`references/single-file-bundle-guide.md`<br>`references/state-engine-architecture.md` | 先查材质属性与可观察特征，再选几何、贴图、着色与布光并在实际交付形态验收；碎裂 AI 网格体素水密重构、三材质槽正交投影、一模三面料运行时架构、玻璃液体光学与离线单文件打包 |
| 无头自动化脚本 | `scripts/decimate_ai_glb.py`<br>`scripts/blender_headless_garment.py`<br>`scripts/blender_headless_lathe.py` | 混元/Tripo 底模重构（`--mode rebuild`）、1 秒/款批量换图（`--mode swap` / `--mode batch`）、参数化服装与酒瓶生成 |
| 在线演示与样品 | `docs/` & `docs/showcase/` | GitHub Pages 契约适配页 + 本文狗狗 T 恤 `v2` 三面料完整对比与交互展示 |

---

## AI Agent 接入与快速使用

1. **挂载 Skill**：将本仓库中的 `SKILL.md`、`references/` 与 `scripts/` 放入你的 Agent 技能目录（支持 Antigravity、Codex、Claude Code 等）；
2. **路线 2 配合本机 Blender 干活**：
   - 配置 Blender MCP（如社区版 `mcp-for-blender` 端口 `9877` 或 Blender 官方 Lab MCP）用于交互调灯与实时审片；
   - 正式重构与导出统一用无头命令行执行：
     ```sh
     blender --factory-startup -b --python-exit-code 1 \
       --python scripts/decimate_ai_glb.py -- \
       --mode rebuild \
       --in_glb ./raw_ai.glb \
       --front ./front.jpg \
       --back ./back.jpg \
       --out_glb ./shirt-final.glb \
       --faces 65000
     ```
3. **本地自检与在线预览**：
   ```sh
   git clone https://github.com/tongxigogo-crypto/3d-product-experience.git
   cd 3d-product-experience
   npm test                    # 18 个契约测试，无需安装依赖
   npm run validate:examples   # 校验两个示例清单
   npm run demo                # http://localhost:4173（含契约演示与 /showcase/）
   ```

---

## 能力阶梯与诚实范围（`0.4.0`）

- 能力阶梯为叠加式，只声明产品真正拥有的能力：`static` → `interactive` → `assembly` → `spatial`；静态开合演示不是编造真实螺纹的许可证。
- 校验器与 18 个契约测试已在 Node 20 / 22 通过 CI 验证。
- 路线 1（Three.js 直出电影级单文件）与路线 2（AI 3D + 本机 Blender MCP/无头重构与 Cycles 三面料渲染）均已形成可复现流程与公开示例（`docs/showcase/`）；商业项目原图与客户私有资产仅保留在本地。
- 色彩一致性（CIEDE2000）目前作为契约规范文档提供，暂未附带独立比色代码。
- 隐私检查依赖系统 `exiftool`；缺失时退出码 `2` 并报告「未验证」，不会假装干净。

---

## 许可与商用限制（License）

本项目采用 **[CC BY-NC 4.0（署名-非商业性使用 4.0 国际许可）](LICENSE)**。

### ⚠️ 严正声明：禁止商业化与第三方平台打包转售

1. **仅限非商业用途**：仅供个人学习、技术研究与内部非商业性测试免费使用。
2. **严禁第三方平台收费转售**：未经原作者书面明确授权，**严禁**任何个人或机构将本项目的任何内容（包括但不限于 3D 产品经验规范、Skill 定义、Three.js/glTF 契约规范、校验脚本及技术文档）打包、二次封装、上架转售至任何第三方智能体平台或应用集市（包括但不限于腾讯 WorkBuddy、Coze、Dify、GPT Store 等）。
3. **保留追责权利**：如发现任何去署名搬运、违规转售或商业化变现行为，原作者将向相关平台提起侵权下架投诉并保留追究法律责任的权利。

### 转载必须署名（这一条以前没写清楚，现在写清楚）

CC BY-NC 4.0 对「分享」和「改编」规定了三项**同时**成立的义务。**缺一项就不算合规**：

| 义务 | 具体做法 |
|---|---|
| 署名 | 写明来源 `tongxigogo-crypto`，并给仓库地址 `https://github.com/tongxigogo-crypto/3d-product-experience` |
| 标明许可 | 给出许可链接 `https://creativecommons.org/licenses/by-nc/4.0/` |
| 标明修改 | 改过、翻译过、删减过、重新排版过，都要写出来 |

翻译、摘要、改写、重新配图——在法律上都算「改编」，**不会因为「我没照抄原文」就免除署名义务**。

只在 SEO 字段里塞作者名、正文里不给署名也不给链接；或者复制时顺手删掉许可声明和禁止商用条款——**这两种都不算署名**，都算违规。

完整的转载要求、已记录的违规案例、以及商业授权申请方式，见 **[NOTICE.md](NOTICE.md)**。
