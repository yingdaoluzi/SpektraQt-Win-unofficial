# SpektraQt-Win · 非官方 Windows Qt 构建

SpektraLab 的 Windows Qt 前端（windows_UI）便携构建。**非官方**，与上游作者无关。

- 上游：https://github.com/JamesQiu2005/SpektraLab
- 提交：main @ 7c3196a
- 补丁：见 Release 附件 0001-windows-qt-build-fixes.patch

## 和官方 alpha 版的区别

官方 alpha 用 WebView2 + Node；这个用 Qt Quick，功能更全：多文件导入、裁剪旋转、批处理、64 步撤销、编辑自动存盘、TIFF16/PNG16/JPEG 导出。

## 和 macOS 原版（2.4.2）的区别

同一套光谱渲染引擎，不同的外壳。Windows 缺：图库、广色域/HDR、Cineon DI、scene latitude mapping、contrast mask、film edge、date imprint。

## 构建环境

Qt 6.11.3 / MinGW 13.1 / CMake 3.25 / glslang 16.7 / LibRaw 0.22.2，验证于 Windows 11 + RTX 4060 Laptop。

需要修的四处（详见 Release 附件 BUILD-NOTES.md）：

1. windows_UI/CMakeLists.txt 的 project() 要加 C 语言
2. build.ps1 的 ErrorActionPreference 改成 Continue
3. 19 个 shader 的 layout 要放在 #include 之前（glslang 16.7 变严）
4. Qt 6.11.3 官方重新打包，文件名时间戳从 20260924 变 20261022，pinned URL 全 404

## 系统要求

Windows 10/11 x64，**必须有支持 Vulkan 的显卡驱动**。

## 已知限制

- Nikon HE/HE* RAW 不支持
- 显示为 8-bit SDR / sRGB
- 未做与 macOS Metal 版的整图对比

## 许可

GPL-3.0-or-later。名称按上游商标要求做了区分。
