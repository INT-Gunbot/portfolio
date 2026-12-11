---
title: EX-PAL 帕尔桌宠
cover: cover.png
order: 10
description: 一款会看工作状态、能聊天朗读的 Windows 3D 桌宠：Blender 建模 + C# WPF 桌面程序，把 Agent 会话状态翻译成动作和气泡，对话可接入 OpenAI 兼容接口与本机 WorkBuddy。
category: code
tags: ["C#", "WPF", "Blender", "桌面应用", "AI Agent", "语音合成"]
links:
  repo: https://github.com/INT-Gunbot/EX-PAL
featured: true
date: 2026-12-11
---

### 项目简介

**EX-PAL（帕尔）** 是一款运行在 Windows 上的 3D 桌宠。它会随着音乐做动作、看视频时吃爆米花、检测到游戏就拿起手柄，也能用气泡和你聊天、把回复读出来。

角色原型来自《盖亚奥特曼》中的帕尔，是一个非官方同人作品。整个项目从 3D 建模、动作导出到桌面交互、对话与语音链路独立完成，是一次「从模型文件到能陪伴用户的产品」的完整实践。

![帕尔模型正面](/portfolio/projects/ex-pal/front.png)

---

### ✨ 它能做什么

- 🎭 **有情绪的陪伴**：多套动作与表情随场景切换——听音乐、看视频、打游戏各有对应反馈，不是一只只会待机的静态挂件。
- 🧠 **看得懂你在忙什么**：监听本机 WorkBuddy 的会话事件，把「思考中 / 工作中 / 等你确认 / 完成 / 失败」翻译成不同的动作和气泡；遇到需要确认时会提示「前往确认」。
- 💬 **真的能对话**：中键点击或 Ctrl+N 打开输入框，支持 OpenAI 兼容接口、本机 WorkBuddy 与 DSH 等多种后端，密钥用 Windows DPAPI 加密保存。
- 🔊 **把回复读出来**：本地 Kokoro / Piper、Edge 在线语音与 Windows 系统语音多档可选；常驻 TTS worker 避免每次重新加载模型，首句即播、朗读时气泡不消失。
- 🖱️ **轻量交互**：左键切换动作、拖动移动、滚轮转向、Ctrl+滚轮缩放、右键菜单切换表情与设置，开机自启可选。

![帕尔的表情一览](/portfolio/projects/ex-pal/expressions.png)

---

### 🛠️ 技术与设计

| 层 | 实现 |
| --- | --- |
| 3D 资产 | Blender 建模与动作，导出为桌面端可直接渲染的帧序列 |
| 桌面程序 | C# / WPF，透明置顶窗口、托盘与全局热键 |
| 状态联动 | 解析 WorkBuddy 本地会话日志，事件驱动状态机 |
| 对话后端 | OpenAI 兼容接口 / WorkBuddy CLI / DSH，可切换 |
| 语音 | 常驻 TTS worker（Kokoro、Piper、Edge、Windows），按句合成与流式播放衔接 |
| 数据安全 | API 密钥使用 Windows DPAPI 按当前用户加密，配置存于 `%LOCALAPPDATA%` |

设计上刻意把「确定性动作」和「不确定的模型输出」分开：状态识别、口型同步、气泡计时由本地代码控制，LLM 只负责对话内容，保证桌宠不会因为模型延迟而卡住或错乱。

---

### 🚀 本地运行

项目面向 Windows 10/11 x64，源码附带运行所需模型文件：

```powershell
.\build_desktop.ps1
.\start-pet.cmd
```

修改模型后可用 Blender 5.3+ 运行 `.\build.ps1` 重新导出，Blender 不在 PATH 时可用 `-Blender` 指定完整路径。

---

### 📄 许可

源码采用 MIT 许可证。第三方角色形象、名称、音频与视频的权利归各权利方所有。
