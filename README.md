# 🏃 Temple Runner - 神庙跑酷

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Canvas](https://img.shields.io/badge/Canvas-000000?logo=html5&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

**A lightweight 3D endless runner game inspired by Temple Run**

一个轻量级的3D无尽跑酷游戏，灵感来自神庙逃亡

[在线体验](https://jgzuo.github.io/temple-runner/) · [关于本项目](#关于) · [报告问题](../../issues)

</div>

---

## 语言 / Language

[🇨🇳 中文](#中文) | [🇬🇧 English](#english)

---

## 中文

### ✨ 特性

- **🎮 经典跑酷玩法**：三车道跑酷机制，躲避障碍，收集金币
- **🎨 精美画面**：淡雅配色，伪3D透视效果，流畅动画
- **🎵 完整音效**：背景音乐 + 动作音效（跳跃、滑行、收集、碰撞）
- **📱 响应式设计**：支持键盘和触摸控制，PC和移动端均可游玩
- **💾 本地存档**：自动保存最高分记录
- **⚡ 轻量级**：单文件实现，无需依赖，即开即玩

### 🎮 游戏操作

| 操作 | 键盘 | 触摸 |
|------|------|------|
| 左移 | ← / A | 左滑 |
| 右移 | → / D | 右滑 |
| 跳跃 | ↑ / W / 空格 | 上滑 |
| 滑行 | ↓ / S | 下滑 |
| 暂停 | ESC | - |

### 🎯 游戏玩法

1. **障碍物类型**：
   - 路障 🔴 - 需要跳跃躲避
   - 横梁 🟡 - 需要滑行通过
   - 坑洞 ⚫ - 需要左右躲闪

2. **收集要素**：
   - 金币 🪙 - 每枚加10分
   - 距离分 - 自动累积

3. **难度递增**：
   - 速度逐渐加快
   - 障碍物密度提升
   - 挑战你的反应极限！

### 🚀 快速开始

#### 在线体验
访问 [GitHub Pages](https://jgzuo.github.io/temple-runner/) 即可立即游玩，无需下载。

#### 本地运行
```bash
# 克隆仓库
git clone https://github.com/jgzuo/temple-runner.git

# 进入项目目录
cd temple-runner

# 用浏览器打开 index.html
# 或使用本地服务器
python -m http.server 8000
# 然后访问 http://localhost:8000
```

### 🛠️ 技术栈

- **HTML5 Canvas** - 游戏渲染引擎
- **Vanilla JavaScript (ES6+)** - 现代JavaScript实现
- **Web Audio API** - 音效和背景音乐
- **CSS3** - 精美界面和动画
- **LocalStorage** - 本地数据存储

### 📦 项目结构

```
temple-runner/
├── index.html          # 主游戏文件（包含完整代码）
├── README.md           # 项目文档（本文件）
├── about.html          # 关于页面
├── assets/             # 资源文件夹
│   └── sounds/         # 音效文件（使用程序生成）
└── .gitignore          # Git忽略文件
```

### 🎨 设计特点

1. **视觉设计**
   - 白色外框容器，居中显示
   - 游戏内淡雅背景（蓝绿渐变）
   - 伪3D透视效果
   - 圆润的UI元素和阴影

2. **游戏机制**
   - 透视投影实现3D效果
   - 碰撞检测（AABB包围盒）
   - 对象池技术优化性能
   - 60FPS流畅动画

3. **音频系统**
   - Web Audio API程序生成音效
   - 无需外部音频文件
   - 循环背景旋律
   - 可一键静音

### 📊 性能优化

- `requestAnimationFrame` 同步刷新率
- 视锥剔除（不渲染屏幕外物体）
- 对象重用机制
- 平滑的动画过渡

### 📝 开发日志

- **v1.0.0** (2026-01-22)
  - 初始版本发布
  - 核心游戏功能实现
  - 音频系统集成
  - GitHub Pages部署

### 🤝 贡献

欢迎提交 Issue 和 Pull Request！

### 📄 许可证

本项目采用 [MIT License](LICENSE) 开源协议。

### 🙏 致谢

- 灵感来源于经典游戏 [Temple Run](https://www.imangistudios.com/games/temple-run)
- 使用 HTML5 Canvas 和 Web Audio API 开发
- 部署在 GitHub Pages

---

## English

### ✨ Features

- **🎮 Classic Runner Gameplay**: Three-lane running mechanics, dodge obstacles, collect coins
- **🎨 Beautiful Graphics**: Elegant color scheme, pseudo-3D perspective, smooth animations
- **🎵 Complete Audio**: Background music + action sound effects (jump, slide, collect, crash)
- **📱 Responsive Design**: Supports keyboard and touch controls, playable on PC and mobile
- **💾 Local Storage**: Automatically saves high score records
- **⚡ Lightweight**: Single-file implementation, no dependencies, ready to play

### 🎮 Controls

| Action | Keyboard | Touch |
|--------|----------|-------|
| Move Left | ← / A | Swipe Left |
| Move Right | → / D | Swipe Right |
| Jump | ↑ / W / Space | Swipe Up |
| Slide | ↓ / S | Swipe Down |
| Pause | ESC | - |

### 🎯 Gameplay

1. **Obstacle Types**:
   - Barrier 🔴 - Jump to avoid
   - Beam 🟡 - Slide under
   - Pit ⚫ - Dodge left/right

2. **Collectibles**:
   - Coins 🪙 - +10 points each
   - Distance points - Auto accumulate

3. **Progressive Difficulty**:
   - Speed increases over time
   - Obstacle density rises
   - Challenge your reaction limits!

### 🚀 Quick Start

#### Play Online
Visit [GitHub Pages](https://jgzuo.github.io/temple-runner/) to play instantly, no download required.

#### Run Locally
```bash
# Clone repository
git clone https://github.com/jgzuo/temple-runner.git

# Enter project directory
cd temple-runner

# Open index.html in browser
# Or use local server
python -m http.server 8000
# Then visit http://localhost:8000
```

### 🛠️ Tech Stack

- **HTML5 Canvas** - Game rendering engine
- **Vanilla JavaScript (ES6+)** - Modern JavaScript implementation
- **Web Audio API** - Sound effects and background music
- **CSS3** - Beautiful UI and animations
- **LocalStorage** - Local data storage

### 📦 Project Structure

```
temple-runner/
├── index.html          # Main game file (contains complete code)
├── README.md           # Project documentation (this file)
├── about.html          # About page
├── assets/             # Assets folder
│   └── sounds/         # Sound effects (programmatically generated)
└── .gitignore          # Git ignore file
```

### 🎨 Design Highlights

1. **Visual Design**
   - White container with centered display
   - Elegant in-game background (blue-green gradient)
   - Pseudo-3D perspective effect
   - Rounded UI elements with shadows

2. **Game Mechanics**
   - Perspective projection for 3D effect
   - Collision detection (AABB bounding boxes)
   - Object pooling for performance
   - Smooth 60FPS animations

3. **Audio System**
   - Web Audio API programmatically generates sound effects
   - No external audio files needed
   - Looping background melody
   - One-click mute toggle

### 📊 Performance Optimization

- `requestAnimationFrame` for synchronized refresh rate
- Frustum culling (don't render off-screen objects)
- Object reuse mechanism
- Smooth animation transitions

### 📝 Changelog

- **v1.0.0** (2026-01-22)
  - Initial release
  - Core gameplay implemented
  - Audio system integrated
  - GitHub Pages deployment

### 🤝 Contributing

Issues and Pull Requests are welcome!

### 📄 License

This project is licensed under the [MIT License](LICENSE).

### 🙏 Acknowledgments

- Inspired by the classic game [Temple Run](https://www.imangistudios.com/games/temple-run)
- Built with HTML5 Canvas and Web Audio API
- Hosted on GitHub Pages

---

<div align="center">

**如果喜欢这个项目，请给一个 ⭐️ Star！**

**If you like this project, please give it a ⭐️ Star!**

Made with ❤️ by [jgzuo](https://github.com/jgzuo)

</div>
