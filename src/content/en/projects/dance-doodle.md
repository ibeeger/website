# Dance Doodle

Browser-based doodle animation tool: upload a hand-drawn character or sketch one on the built-in canvas, auto-cutout and rig its joints, and make it dance to preset moves or extracted video poses.

Automatically detects body joints with drag-to-adjust refinement, builds a 2D character mesh, and drives real-time mesh deformation via WebGL2. Supports preset routines as well as custom pose extraction from mp4 / webm dance videos (YOLOPose with One-Euro smoothing), exporting pose JSON or recorded WebM video locally in the browser.

- Live: https://doodle.xiaohan.dev
- Stack: TypeScript, WebGL2, YOLOPose
