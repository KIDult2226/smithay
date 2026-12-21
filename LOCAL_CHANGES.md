# Smithay 桌面分支

上游：[Smithay/smithay](https://github.com/Smithay/smithay)。本 fork 的 `master` 用于说明，构建请使用 [`integration/desktop`](https://github.com/KIDult2226/smithay/tree/integration/desktop)。[桌面集成清单](https://github.com/KIDult2226/desktop-env-forks/blob/main/stacks/desktop.json) 和配套 niri 的 Cargo 锁文件固定同一版本。Smithay 不单独安装。

## 目标与已实现内容

- 在同一套 niri 渲染路径上支持高动态范围显示和普通 SDR 输出。实际可用性仍取决于连接器、面板和合成器，不通过伪造显示能力启用 HDR。
- `07f9b19d` 修复截图后读取到旧帧；`4d8e9d9a` 修复线性放大中间纹理时另一侧的边缘串色。
- `d57eae74` 修正 winit 嵌套窗口在非方屏上的触摸纵坐标。按下、移动、松手都按高度归一化，避免点中数字键却在另一行松开。此修改不改真机 DRM 的 libinput 坐标。

## 验证与待办

- 在 Y900 的独立 Wayland 会话用配套 niri、Dux 和 GTK 输入框，按 2.5 倍缩放验证分离键盘的十个数字，横竖切换后重新拖动浮窗。输入来自隔离座席，不是物理触屏或传感器测试。
- 仍需核对实体多屏混合缩放、手写笔和外接 HDR 设备；公开上游评审时把 winit 坐标修正与渲染改动分开。
