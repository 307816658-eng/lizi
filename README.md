# 3D 手势粒子交互系统 (Lizi) — 纯静态本地化版本

本项目基于 [qingqiu66/lizi](https://github.com/qingqiu66/lizi)（MIT License，upstream commit `87fc6ad`）进行全量静态化与依赖本地化改造，适用于 Cloudflare Pages 等纯静态托管平台及国内网络环境。

## 本地化改造说明

- **Three.js `0.160.0`**：已将 `three.module.js` 及 `OrbitControls`、`EffectComposer`、`RenderPass`、`UnrealBloomPass` 等全部关联模块与着色器本地化至 `./vendor/three/0.160.0/`。
- **MediaPipe Hands**：已将 `camera_utils.js`、`control_utils.js`、`drawing_utils.js`、`hands.js` 以及 `locateFile` 动态加载的全部 WASM、TFLite 模型与资源文件本地化至 `./vendor/mediapipe/`。
- **零外链阻塞**：移除所有外部 CDN（`cdn.jsdelivr.net`、`unpkg.com` 等）运行时请求，移除 `CNAME`、`.github/workflows`、`run.py`、`dash.html` 等非静态部署文件。

## 本地预览

```bash
python3 -m http.server 8080
```

浏览器访问 `http://127.0.0.1:8080/`（使用摄像头手势识别需在 `localhost` 或 `HTTPS` 环境下授权）。

## 开源致谢

- 原项目作者：[qingqiu66/lizi](https://github.com/qingqiu66/lizi)
- 开源协议：[MIT License](./LICENSE)
