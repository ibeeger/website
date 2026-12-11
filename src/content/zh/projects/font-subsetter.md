# Font Subsetter

纯浏览器运行的字体子集化工具：将 TTF / OTF / WOFF / WOFF2 字体按实际用到的字符裁剪为最小体积的 WOFF2，实时预览并一键复制 @font-face CSS。

基于 hb-subset WebAssembly 引擎在 Web Worker 中完成本地子集化与压缩，字体文件不会上传到任何服务器，适合中文字体瘦身与网页字体按需裁剪，支持裁剪前后体积对比与字形效果即时预览。

- 在线：https://font.xiaohan.dev
- 技术：React, Vite, WebAssembly (hb-subset), Web Worker
