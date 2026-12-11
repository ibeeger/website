# Dance Doodle

浏览器端手绘人物舞蹈动画工具：上传手绘图或直接在画板上画一个人物，自动抠图识别关节，驱动涂鸦跟着内置动作或任意舞蹈视频跳起来。

支持自动识别关键点并手动拖动微调关节位置，生成二维人物网格后通过 WebGL2 实时变形求解器驱动动画；除了原地踏步、开合跳、摇摆舞等内置动作，还可以导入 mp4 / webm 舞蹈视频提取姿态（YOLOPose + One-Euro 平滑滤波），导出姿态 JSON 或直接录制导出 WebM 视频。

- 在线：https://doodle.xiaohan.dev
- 技术：TypeScript, WebGL2, YOLOPose
