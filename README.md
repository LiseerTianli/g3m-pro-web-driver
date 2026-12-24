# 🖱️ 漫步者 G3M Pro 网页驱动（非官方实验版）

![WebHID](https://img.shields.io/badge/API-WebHID-blue)
![Browser](https://img.shields.io/badge/Browser-Chrome%20%7C%20Edge-success)
![Status](https://img.shields.io/badge/Status-Experimental%20%2F%20AI%20Reverse-orange)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

这是一个针对 **漫步者 HECATE G3M Pro** 三模鼠标开发的**非官方网页版驱动**，基于 WebHID 技术在浏览器中直接与鼠标通信，无需安装官方桌面客户端（如 HECATE Connect），理论上也可跨平台在 macOS / Linux 下使用。

> ⚠️ **使用前必读（实验性项目声明）**
> 1. 本项目协议基于官方驱动经 **AI 辅助逆向**实现，**并非官方软件**，可能存在未知 Bug 或兼容问题。
> 2. 界面布局、默认值与交互逻辑中包含大量**作者个人使用偏好**，不一定符合所有人的习惯。
> 3. 涉及鼠标板载参数写入，请谨慎操作；如有异常，可随时打开官方 **HECATE Connect** 驱动执行「恢复出厂设置」。

---

## 🌐 在线使用

- **在线地址**：👉 [点击打开 G3M Pro 网页驱动](https://liseertianli.github.io/g3m-pro-web-driver/)
- **离线备用版**：可在右侧 [Releases](https://github.com/LiseerTianli/g3m-pro-web-driver/releases) 下载单文件 `index.html`，双击用 Chrome / Edge 打开使用。

---

## 📦 适配设备与连接说明

- **目标型号**：漫步者 HECATE G3M Pro（请按需注明：标准版 / 升级版，目前仅在作者自持设备上实测通过）
- **连接方式**：支持 2.4G 接收器 / 有线连接（蓝牙模式下通常无法通过 WebHID 读取配置，如识别失败请优先使用**有线模式**或 **2.4G 接收器**）
- **功能状态**（*请根据实际代码自行增删*）：
  - [x] 读取 / 修改 DPI 档位
  - [x] 回报率切换
  - [x] 按键自定义 / 宏 / 其他参数（按实际情况修改）
  - [ ] 完整覆盖官方驱动所有细节

---

## 💻 运行环境与注意事项

1. **浏览器要求**：必须使用 **Chromium 内核浏览器**（如 Google Chrome、Microsoft Edge、Brave、Opera 等）。*Safari 与 Firefox 不支持 WebHID 接口。*
2. **关闭官方驱动**：连接前请先**完全退出**后台运行的官方 HECATE Connect 或其他鼠标管理软件，避免出现设备被占用 / `Access Denied` 报错。
3. **Linux 用户提示**：若无法识别设备，通常需要为鼠标的 Vendor ID / Product ID 配置 `udev` 规则以授予 `/dev/hidraw*` 读写权限。
4. **隐私与安全**：纯前端单文件网页，所有指令仅在你的本地浏览器与鼠标之间传输，**不上传任何数据到服务器**。

---

## 🐛 已知问题与反馈

由于是 AI 逆向 + 个人自用向项目，可能出现部分功能无效、UI 显示差异或参数写入异常。欢迎通过 [Issues](https://github.com/LiseerTianli/g3m-pro-web-driver/issues) 反馈，提交时建议附上：

- 你的鼠标具体版本（标准版 / 升级版）
- 连接方式（有线 / 2.4G）
- 操作系统与浏览器版本
- 复现步骤及浏览器按 `F12` 后 Console（控制台）里的红色报错截图

如果你也喜欢这个项目，欢迎 Fork 后按自己的偏好修改，或提交 PR 一起完善！

---

## ⚖️ 免责声明

- 本项目为个人学习与交流目的开发的开源工具，与 **EDIFIER（漫步者）** 及 **HECATE** 官方无任何关联，所有相关商标归原权利人所有。
- 使用本项目修改设备参数的风险由使用者自行承担。作者不对因使用本项目导致的任何设备故障、配置丢失或数据损失负责。

## 📄 开源协议

本项目基于 [MIT License](LICENSE) 开源。
