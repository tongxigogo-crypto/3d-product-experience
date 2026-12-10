# Three.js 电影级单文件交互与竖屏展示规范（Cinematic Single-File Recipe）

> 规范版本：v1.0.0 · 适用场景：Route 1（直接使用 Three.js 在网页程序化构建场景 / 粒子 / 光影特效 / 竖屏短视频录屏页面）与高保真离线单文件产品交付

---

## 1. 两种单文件交付模式选型（Online `importmap` vs Offline `IIFE`）

根据使用环境在动工前二选一，不可混用：

| 维度 | 模式 A：在线多 CDN `importmap` 单文件 | 模式 B：完全离线 Base64 IIFE 单文件 |
| --- | --- | --- |
| **典型场景** | 纯代码程序化场景、节日/概念视觉展示、9:16 竖屏短视频录制页、联网预览 | 客户微信/邮件直发、外贸离线样册、无网环境内网大屏、固定产品 GLB 交付 |
| **依赖加载** | `<script type="importmap">` + 多源 CDN 回退（`jsdelivr` → `esm.sh` → `unpkg`） | `esbuild --bundle --format=iife` 将 `three` 与加载器直接内联进 HTML |
| **资源体积** | 极轻量（几十 KB HTML），可使用完整后期管线与标准库模块 | 含 Base64 GLB（通常 2~7 MB），零网络请求 |
| **`file://` 兼容性** | 双击打开受 ESM CORS 限制，需走本地静态服务（如 `npx serve` / `npm run demo`） | **原生支持 `file://` 双击即开**（详见 `single-file-bundle-guide.md`） |

### 多源 CDN 探测回退要点（模式 A）
当使用在线 ESM 构建视觉展示页时，避免绑定单一 CDN 节点；可在入口用受控顺序探测（`jsdelivr` → `esm.sh` → `unpkg`）或统一通过稳定版本的 `importmap` 引入 `three` 与 `three/addons/`，并在加载失败时提供清晰的人类可读提示面板与 WebGL 上下文兜底。

---

## 2. 电影级画质与后期管线铁律

直接在网页用 Three.js 做出电影感，核心不在“堆面数”，而在**色彩管理、高阈值泛光、物理反射环境与图层灯光隔离**：

### 2.1 ACES 电影级色调映射 + 半浮点后期管线
```javascript
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.02;
renderer.outputColorSpace = THREE.SRGBColorSpace;
// 注意：Three.js r185+ 应使用 THREE.PCFShadowMap，避免已弃用的 PCFSoftShadowMap
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFShadowMap;
```
启用 `EffectComposer` 时，**务必使用 `THREE.HalfFloatType` 渲染目标**（而非默认 8-bit 整数缓冲），否则 HDR 高光细节（>1.0）会在传入 Bloom 前被截断，导致发光层级丢失。

### 2.2 高阈值 Bloom（`threshold > 1.0`）防白雾法则
- **常见事故**：将 `UnrealBloomPass` 的 `threshold` 设成 `0.0`~`0.8`，导致普通白色/浅灰物体全部泛白起雾，产品失去质感。
- **正确做法**：将 `threshold` 设为 **`> 1.0`（推荐 `1.05 ~ 1.20`）**，仅对真正需要自发光的元素设置 `emissiveIntensity > 1.0` 或 HDR 颜色倍增，确保非发光产品主体锐利干净。

### 2.3 `RoomEnvironment` IBL 环境反射
对金属、玻璃、丝光织物或带粒子材质的对象，使用 `PMREMGenerator` 烘焙 `RoomEnvironment`（或轻量化影棚渐变 Canvas IBL）作为 `scene.environment`，让暗部有柔和反光、边缘有金属过渡，避免死黑。

---

## 3. `layer 1` 轮廓光隔离与相机层开启铁律

- **为什么要分层照明**：在表现气氛感的场景中，强力轮廓光/逆光（Rim Light）若照亮所有背景粒子或地板，会破坏前景主体聚焦；将专属轮廓光分配到 `layer 1` 可实现定向提亮。
- **必避大坑**：如果开启了图层隔离，**必须同时在主相机和所有受光前景对象上显式调用 `.layers.enable(1)`**：
```javascript
rimLight.layers.set(1);
heroMesh.layers.enable(1);
camera.layers.enable(1); // 遗漏此行会导致轮廓光在主渲染通道中看似“神秘失效”
```
- 同样地，若使用独立 HUD/合成相机，确认其 `layers` 与渲染目标一致。

---

## 4. 几何预算与性能纪律（InstancedMesh 与阴影边界）

1. **大量重复小元素必须用 `THREE.InstancedMesh`**：例如数百/数千颗装饰灯珠、雪花、粒子或铆钉，严禁创建数百个独立 `THREE.Mesh`（Draw Call 爆炸会导致移动端掉帧或浏览器崩溃）。
2. **窄边/薄壁壳体关闭 `receiveShadow`**：薄片网格（如单层布料、衣领内侧）保持 `castShadow = true` 向地面投射接触阴影，但设置 `receiveShadow = false`，可彻底消除领口内侧、袖窿等薄壳折叠处的灰黑自阴影噪点。
3. **缩放与居中顺序不可颠倒**：始终**先完成缩放（`model.scale.setScalar(scale)` + `updateMatrixWorld(true)`），再计算 `Box3` 居中与地面接触阴影高度（`finalBox.min.y - offset`）**，杜绝“先居中后缩放”导致物体下摆插进地面的穿透 bug。

---

## 5. 响应式竖屏构图（`ResizeObserver` 与窄屏距离补偿）

产品展示页和竖屏短视频（如 9:16 手机端 `390×844`）常出现桌面端正常、手机端左右裁切或底部被操作栏遮挡的问题：

1. **容器绑定 `ResizeObserver`**：由包裹 Canvas 的容器尺寸驱动 `camera.aspect` 与 `renderer.setSize`，兼容分屏、全屏、内嵌卡片与固定 9:16 录屏画布。
2. **竖屏距离与垂直偏置自动补偿**：当画幅比 `aspect = width / height < 0.85` 时，在默认观察视角按比例拉远相机并微调中心，保住产品左右完整轮廓（如 T 恤双袖不裁边、下摆不被底部控制条遮挡）：
```javascript
const aspect = width / Math.max(height, 1);
const portraitBoost = aspect < 0.85 ? Math.min(1.75, 0.74 / Math.max(aspect, 0.42)) : 1.0;
const portraitOffsetY = (aspect < 0.85 && state.zoom > 0.8) ? -0.10 : 0.0;
const dist = baseDist * state.zoom * portraitBoost;
```

---

## 6. 短视频录屏与逐帧确定性导出规范

当页面需要直接产出宣传视频或无闪烁逐帧图序列时：

1. **实时交互录屏**：通过 `canvas.captureStream(fps)` + `MediaRecorder` 导出浏览体验短视频，录制前锁定固定像素比（如 `1080×1920`）并隐藏无关调试 HUD。
2. **确定性逐帧钩子（`window.__CAPTURE__(t)`）**：为 Playwright / 无头浏览器导出高码率帧序列预留统一时间步进接口，确保无论渲染机器算力快慢，每一帧动画角度、粒子相位与转盘旋转角度完全可复现：
```javascript
window.__CAPTURE__ = (tSeconds) => {
  // 按确定性时间 tSeconds 更新转盘/灯光/动画相位并同步渲染一帧
  updateDeterministicState(tSeconds);
  composer ? composer.render() : renderer.render(scene, camera);
};
```
