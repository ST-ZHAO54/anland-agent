# anland-agent

基于 [SuperTurtleDev/anland](https://github.com/SuperTurtleDev/anland)（`legacy` 分支，基线 commit `502d435`）修改的 Anland v5 Android 客户端，面向在手机上运行 Ubuntu + AI Agent（如 `codex`、`agy`、`orca-ide`）的场景做了交互与刷新率优化。

## 主要改动

全部改动位于 `consumers/anland_v5/android_consumer/app/src/main/java/com/anland/consumer/MainActivity.java`：

- **iPhone 风格可拖动小白点（AssistiveTouch）**
  - 默认仅保留一颗半透明小白点，3 秒不操作后自动降到 `0.30` 透明度，点击或拖动立即恢复。
  - 拖动松手后平滑靠最近左/右边缘停靠（留 `6dp` 边距），并自动保存位置。
  - 点击小白点弹出菜单，点击菜单外空白处自动收起。
  - 菜单包含 4 个入口：
    - `⌨ 安卓键盘`：唤起/收起系统输入法（`SystemIME.toggleSystemKeyboard()`）
    - `▦ 全键盘`：切换内置完整虚拟物理键盘（`VirtualKeyboardView`）
    - `✦ AI 键盘`：显示/隐藏悬浮 AI 快捷键条
    - `↻ 重连桌面`：调用 `reconnectNow()` 快速重连
- **悬浮 AI 快捷键条**
  - 按住左侧 `⋮` 可自由拖动并记忆位置。
  - 提供 `Esc`、`Tab`、`↑`、`↓`、`↵`、`/`、`@`、`^C`、`^V`、`^L`、`^D`、`粘贴`（直接将 Android 剪贴板文本以 UTF-8 发送到 Linux）和 `×` 关闭按钮。
- **非沉浸模式 120 Hz 请求**
  - 在 `onResume()` 和 `onWindowFocusChanged(true)` 中主动选择匹配当前分辨率的 120 Hz `preferredDisplayModeId`。
  - 通过 `Surface.setFrameRate()` 显式投票目标刷新率，并在开启 `oplus_refresh_rate_lock` 时于前台期间申请 `OplusRefreshRateLease`（`onPause()` / `onDestroy()` 释放）。

## 构建方式

```bash
cd consumers/anland_v5/android_consumer
./gradlew assemblePlainDebug --no-daemon
```

产物位于：

`consumers/anland_v5/android_consumer/app/build/outputs/apk/plain/debug/app-plain-debug.apk`

## 许可证与致谢

本项目保留并遵循上游 [LICENSE](LICENSE) 与代码来源声明。上游协议、服务端与客户端核心实现均来自 `SuperTurtleDev/anland`。
