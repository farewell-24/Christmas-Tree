# ChristmasTree-可交互版 🎄

一棵为你点亮的粒子圣诞树 —— 纯原生 HTML / CSS / JavaScript 实现，**零依赖、零构建、单文件**，双击 `index.html` 即可运行。

![preview](https://img.shields.io/badge/Christmas-2026-ffd98a?style=flat-square) ![vanilla](https://img.shields.io/badge/vanilla-HTML%20%2F%20CSS%20%2F%20JS-6be8ff?style=flat-square) ![deps](https://img.shields.io/badge/dependencies-0-8affc1?style=flat-square)

## ✨ 亮点

- **开场写名字**：进入页面先出现一张圣诞许愿卡，写下名字后卡片淡出，页面顶部浮现 `Merry Christmas, {你的名字}`，名字保存在本地，下次会自动预填。
- **3D 粒子圣诞树**：约 2000 颗发光粒子组成针叶、双螺旋金色灯串、彩球挂饰与环绕魔法尘，支持透视投影、自动旋转与拖拽惯性旋转。
- **点亮动画**：粒子从四周旋转汇聚成树，同时伴随星光滑过、金色闪光、礼物盒弹出、树顶星弹出与两发开场烟花。
- **极光雪夜**：CSS 极光渐变 + Canvas 闪烁星空、分层飘雪 / 前景光斑、随机流星与自动烟花。
- **点击放烟花**：点击夜空任意位置绽放烟花（5 套配色随机），不同位置对应不同音高的小铃音；烟花带拖尾、重力和冲击波光环。
- **许愿星**：点击「许愿」写下心愿，心愿会化作一颗星沿弧线飞上圣诞树，成为树上一颗带十字星芒的常驻心愿星，并弹出心愿卡片；最多保留 8 颗（本地存储）。
- **音乐盒**：Web Audio 实时合成《Jingle Bells》八音盒版本（旋律 + 低音伴奏 + 泛音钟声），无需任何音频文件，可随时开关。
- **光影互动**：鼠标靠近时粒子会被轻柔推开，移动鼠标场景产生轻微倾斜视差。
- **全端适配**：桌面、平板、手机竖屏与横屏（横屏时问候语自动移到左侧、圣诞树居右），支持 `prefers-reduced-motion`。
- **个性化链接**：`index.html?name=小明` 可直接以该名字点亮圣诞树，适合把专属链接发给朋友。

## 🎮 交互一览

| 操作 | 效果 |
| --- | --- |
| 输入名字 →「点亮圣诞树」 | 粒子汇聚成树、点亮、开场烟花与问候语 |
| 拖动 / 滑动 | 旋转圣诞树（带惯性），松手后恢复自动旋转 |
| 点击夜空 | 绽放烟花 + 随机铃音 |
| 移动鼠标 / 手指 | 粒子被轻推、场景随视角轻微倾斜 |
| 音乐 | 开关八音盒《Jingle Bells》 |
| 雪花 | 开关飘雪 |
| 许愿 | 写心愿 → 飞上圣诞树化作心愿星 |
| 换名字 | 重新打开开场卡片，换名字重新点亮 |

## 🚀 运行方式

```bash
# 方式一：直接双击 index.html

# 方式二：本地起一个静态服务器
python -m http.server 8080
# 打开 http://localhost:8080

# 方式三：部署到 GitHub Pages
# 仓库 Settings → Pages → Source 选择 "Deploy from a branch" → main / (root) → Save
```

## 🧱 技术说明

- 单文件 `index.html`：内联 CSS + 原生 JS（IIFE），无框架、无第三方库、无外部字体和图片。
- 渲染：Canvas 2D + 预渲染辉光/彩球/雪花精灵 + `lighter` 叠加混合；DPR 上限 2，移动端自动降粒子数。
- 3D：自行实现的 Y 轴旋转 + X 轴俯仰 + 透视投影（`fov / (fov + z)`），粒子按深度缩放和衰减。
- 音频：Web Audio API 振荡器 + 增益包络（指数衰减）+ 动态压缩器，全部实时合成。
- 存储：`localStorage` 仅保存名字与心愿列表（`xmas-tree-name-v1`、`xmas-tree-wishes-v1`）。

## 📁 目录

```
.
├── index.html   # 完整页面（HTML + CSS + JS）
└── README.md
```

---

Merry Christmas! 🎄✨
