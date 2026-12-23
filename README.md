# 坦克大战 · Tank Battle

一个纯 **HTML + Canvas** 实现的经典坦克大战（Battle City）游戏，无需任何依赖，浏览器打开即可游玩。

## 🎮 如何游玩

直接双击打开 `index.html`，或用任意静态服务器托管：

```bash
# 例如用 Python 起一个本地服务器
python -m http.server 8000
# 然后访问 http://localhost:8000
```

> 也可以直接体验 GitHub Pages：`https://<你的用户名>.github.io/tank-battle/`

## 🕹️ 操作

| 按键 | 功能 |
| --- | --- |
| `W A S D` / `方向键` | 移动坦克 |
| `空格` / `J` | 开火 |
| `P` | 暂停 / 继续 |
| `回车` | 开始 / 重新开始 |

## ✨ 特性

- 经典 15×15 地图：砖墙、钢墙、河流、树林、基地（鹰旗）
- 可摧毁的砖墙，高威力子弹可打穿钢墙
- 敌方 AI 坦克会移动、开火并向基地推进
- 生命系统、得分系统与不断变难的关卡
- 道具系统：★ 火力强化、❤ 生命 +1、⛨ 护盾
- 出生保护、粒子爆炸特效与合成音效（Web Audio）
- 响应式布局，深色主题，无外部依赖

## 🗂️ 项目结构

```
tank-battle/
├── index.html   # 游戏全部代码（HTML + CSS + JS）
└── README.md
```

## 🛠️ 技术说明

- 全部逻辑在单个 `index.html` 内，零依赖、零构建。
- 使用 `<canvas>` 绘制，60fps 游戏循环。
- 音效通过 Web Audio API 实时合成，无需音频文件。

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)
