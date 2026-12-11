# Font Subsetter

Client-side web font subsetter that shrinks TTF / OTF / WOFF / WOFF2 fonts down to only the glyphs you ship, exporting minimal WOFF2 files with ready-to-paste @font-face CSS.

Powered by the hb-subset WebAssembly engine inside a Web Worker so font files never leave your browser. Designed especially for CJK and web font optimization, with live glyph preview and before/after file-size comparison.

- Live: https://font.xiaohan.dev
- Stack: React, Vite, WebAssembly (hb-subset), Web Worker
