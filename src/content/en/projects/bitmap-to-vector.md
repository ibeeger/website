# Bitmap to Vector

Browser-based image-to-SVG vectorizer that converts PNG, JPEG, GIF, and WebP bitmaps into clean full-color SVG vector paths — no uploads, no signup, no watermark, and offline-capable.

Runs the Rust VTracer color-clustering engine compiled to WebAssembly inside a Web Worker. Includes presets and live parameter controls (max edge, speckle filtering, color precision) alongside side-by-side Source, SVG, Code, and Outline views.

- Live: https://svg.xiaohan.dev
- Stack: Rust / WebAssembly (VTracer), Web Worker
