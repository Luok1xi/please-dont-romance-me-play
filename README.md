# 《请不要攻略我》 · 网页视觉小说浏览器试玩版

> **「一本黑色的手账，和一首歌。」**  
> 一款面向桌面与移动端浏览器打造的原创分支视觉小说，也是送给女朋友的 19 岁生日礼物。

[![Play Online](https://img.shields.io/badge/Play%20Now-在线直接试玩-4A3B69?style=flat-square&logo=googlechrome&logoColor=white)](https://luok1xi.github.io/please-dont-romance-me-play/)
[![PWA Ready](https://img.shields.io/badge/Experience-PWA%20全屏横屏适配-1F2937?style=flat-square)](#作品与体验特色)
[![Distribution](https://img.shields.io/badge/Build-Static%20Browser%20Distribution-6B7280?style=flat-square)](#仓库说明与边界)

---

## 在线直接试玩

无需下载安装或任何后端服务，打开即玩：

- 🎮 **立即开始游玩**：[`https://luok1xi.github.io/please-dont-romance-me-play/`](https://luok1xi.github.io/please-dont-romance-me-play/)
- 📱 **推荐体验方式**：建议开启声音并横屏阅读；在手机浏览器中点击「添加到主屏幕」即可作为全屏横屏 PWA 应用沉浸体验。

---

## 创作背景

这是我策划并打磨的一部原创网页视觉小说。剧情气质与元叙事结构受到 *Doki Doki Literature Club!*（DDLC）的深刻启发——非常感谢这部在我成长过程中带来强烈共鸣的作品。

在制作时，我把精力放在**分支叙事节奏、音画情绪氛围、读档后的场景精准恢复**以及**移动端的流畅阅读手感**上，希望每一位点开链接的人都能零门槛进入这个故事。

---

## 作品与体验特色

- **纯静态零门槛分发**：依托 GitHub Pages 静态托管，点击链接即可直接加载运行。
- **6 层电影感舞台渲染**：前端采用独立图层架构（背景 `#layer-bg` / 立绘 `#layer-sprites` / CG `#layer-cg` / 胶片颗粒 `#layer-grain` / 暗角 `#layer-vignette` / 色调滤镜 `#layer-tint`），配合呼吸感 SVG 启动幕布与转场演出。
- **异步剧情解释器与 36 个独立存档位**：支持多线分支推进、快捷控制菜单以及读档后背景、立绘、色调滤镜与音轨状态的完整还原。
- **双端 PWA 与轻量化资源**：内置全屏横屏 Web App Manifest 及安全区 `viewport-fit=cover` 适配，全部视觉与音频资产均已完成网页轻量化压缩（215 张 WebP 图像与 88 轨音频）。

---

## 仓库说明与边界

- 本仓库仅存放经过压缩构建、可直接运行于浏览器的静态分发产物（`index.html`、`css/`、`js/`、`assets/`）。
- 原始开发工程、未压缩可编辑剧情脚本与 Source Map 文件保持私有，不随本仓库公开。
- 第三方音频、字体与工具许可说明完整保留于 [`licenses/`](licenses/) 目录。

感谢你的游玩。
