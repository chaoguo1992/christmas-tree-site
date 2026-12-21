# Aurora Noël 圣诞树 · 静态部署

本仓库只托管构建后的静态站点，不包含源码工程或原始照片。

访问地址：<https://chaoguo1992.github.io/christmas-tree-site/>

- 源码仓库保持私有：`chaoguo1992/christmas-tree`
- 部署内容：Vite 构建产物、压缩后的 WebP 照片和本地音乐
- 照片采用渐进加载：首张就绪后立即开播，其余照片按顺序在后台加载，未加载完成时不会切换
- 适配：桌面浏览器与 MacBook Air M1 / 手机 Safari、Chrome

视觉与 Three.js 场景基于 [`wdaaaa/aurora-noel`](https://github.com/wdaaaa/aurora-noel)（MIT License），完整许可保留在仓库根目录的 `LICENSE`。
