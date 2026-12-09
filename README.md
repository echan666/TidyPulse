# TidyPulse · 极简菜单栏文件管家

🌐 **简体中文** | [English](./README_EN.md)

> 1/3/7 天胶囊自动归档桌面与下载文件，无用安装包暂留勾选清理 + 拖拽白名单

## 📥 最新版本下载

- **当前版本**：`v1.0.1` · 2.25 MB（Apple Silicon M1–M6 · macOS 14.0+ 纯原生 Swift）
- **国内高速直链（免梯 CDN）**：[TidyPulse v1.0.1 (.dmg)](https://cdn.jsdelivr.net/gh/echan666/ecmacstudio-releases@main/TidyPulse-v1.0.1-macOS.dmg)
- **GitHub Releases 下载**：[TidyPulse v1.0.1 (.dmg)](https://github.com/echan666/TidyPulse/releases/download/v1.0.1/TidyPulse-v1.0.1-macOS.dmg)
- **全部历史版本**：[查看 Releases](https://github.com/echan666/TidyPulse/releases/latest)
- **国内网盘备用**：[夸克网盘下载](https://pan.quark.cn/s/731c3c8f2689)
- **使用反馈与留言**：[前往版本更新与反馈专贴 (#1)](https://github.com/echan666/TidyPulse/issues/1)

## 🎬 实机演示

https://github.com/user-attachments/assets/ce23fc71-5fa0-4e44-8797-e138cfd99bd9

## ✨ 核心特性

### 给Mac桌面做了个v1.0.1自动归档小工具

TidyPulse v1.0.1（仅 2.25 MB，纯原生 Swift）：

• 1 天截图 / 7 天文档按天数规则自动归档（支持子文件夹）
• 无用安装包列清单勾选清理，绝不静默删文件
• 拖入白名单永久保护，全操作支持一键撤销

- **无用文件「暂留待清理」机制**：`.dmg / .pkg / .iso / .tmp` 与 `0 KB` 空文件默认**绝不自动删除**，而是归入「待清理」收件箱暂留原位，由用户过目勾选后再移入系统废纸篓。
- **代码工程与拖拽白名单自动豁免**：递归扫描桌面/下载普通子文件夹时，自动识别并整夹跳过包含 `.git`、`Package.swift`、`package.json`、`.xcodeproj` 的开发工程目录；支持将任意文件/目录拖入白名单，或点选 `重要 / 合同 / 发票 / 置顶` 排除词永久跳过。
- **每一步均可一键撤销**：每次自动归档与移入废纸篓均在本地记录原路径，在「记录」页或菜单栏浮窗随时点一下「撤销」即可恢复原位。
- **悬浮毛玻璃侧边栏岛 + 无横线羽化顶栏**：左侧采用 `R24` 独立悬浮液态玻璃侧边栏（内嵌同心对齐窗口控制圆点、单色线性 SF Symbols、监听文件夹胶囊与底部巡检/授权状态），右侧主区采用顶部滚动边缘渐变羽化，彻底消除生硬分割横线。
- **同心圆角 Bento Grid**：外层大卡 `R24` → 内嵌文件行 `R15` → 按钮与规则下拉选择栏 `999px` 全胶囊；全界面严格执行 **2–4 字极简短词**（`待办 / 规则 / 白名单 / 记录`、`扫描 / 归档 / 全选 / 清理`），零副标题、零括号批注、零说明书文案。

## 🖼️ 界面与功能预览

![TidyPulse 主视觉总览](https://github.com/user-attachments/assets/46e99ab1-8523-42f6-9e06-f3bb2aeeccf5)

![TidyPulse 待办分流主界面（浅色）](https://github.com/user-attachments/assets/a9065501-1f18-41ad-b087-660885add45c)

![TidyPulse 极简天数规则界面](https://github.com/user-attachments/assets/872a4f4d-04ba-4160-be10-897923a711a9)

![TidyPulse 深色无框线界面](https://github.com/user-attachments/assets/d89f90bf-5190-4669-8546-cf7f7342162d)

## 📦 版本更新说明（v1.0.1）

- **版本号**：`v1.0.1`
- **更新说明**：Apple 27 液态玻璃极简悬浮侧边栏界面重构；新增桌面及子文件夹递归扫描；全新下拉式天数规则选择栏与无框线石墨黑深色模式；内置多线路 CDN 免梯静默自动更新。
- **安装包**：`TidyPulse-v1.0.1-macOS.dmg`（2.25 MB）
- **SHA-256**：`568747416b8df3945d4f28fc330837124c016dd21f0212e57f65ecc609cb2c18`

## 💬 使用反馈与更新动态

- **版本更新与反馈专贴**：[点击前往专贴直接评论留言](https://github.com/echan666/TidyPulse/issues/1)
- **问题排查与功能建议**：[提交新 Issue](https://github.com/echan666/TidyPulse/issues)

每次发布新版本都会第一时间上传至本仓库 Releases 并自动同步更新本页与专贴，欢迎 Watch / Star 追踪更新。

---

Made by **ECMacStudio**（[全部应用索引](https://github.com/echan666/ecmacstudio-releases)）
