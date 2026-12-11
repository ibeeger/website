# Bitmap to Vector

浏览器本地位图转 SVG 矢量化工具：将 PNG / JPEG / GIF / WebP 图片转换为干净的全彩 SVG 矢量路径，不上传、无账号、无水印且支持离线使用。

将 Rust 编写的 VTracer 彩色聚类追踪引擎编译为 WebAssembly，在 Web Worker 中本地解码与矢量化；提供多种预设与实时参数调节（最大边长、噪点过滤、色彩精度等），支持原图、矢量图、SVG 代码与轮廓线多视图对比并导出。

- 在线：https://svg.xiaohan.dev
- 技术：Rust / WebAssembly (VTracer), Web Worker
