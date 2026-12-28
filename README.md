# Orion Deep Space Theme for Antigravity

一套灵感源自猎户座星云（M42）天文摄影作品的 Google Antigravity 深色 UI 主题插件，内含**电影感 AI 绘画风**与 **16-bit 动态像素风**两套可随时切换对比的主题。

## 包含主题

### 1. Orion Pixel Space（16-bit 复古像素动画版）

- **配置**：`themes/orion-pixel-space.json`
- **壁纸**：`assets/orion-pixel-orbit.svg`（`448×252` 原生像素画，`pixelated` 最近邻渲染，内嵌无损 base64 PNG + 纯 CSS `@keyframes` 动画）
- **动态细节**：
  - 像素深空探索飞船沿猎户座星云缓慢飞行（**96 秒循环**），从左上角前景向右下方航行并逐渐缩小淡出，飞出屏幕后在视野外干净掉头，再从右上角以远景小尺寸返回左上角，全程等比缩放无变形
  - 双联青蓝 → 紫粉离子尾焰脉冲闪烁、引擎火花飘散、舰顶与腹翼航行灯交替闪动
  - 10 颗带光晕的十字主星错落呼吸闪烁
  - 支持 `@media (prefers-reduced-motion: reduce)` 减弱动态效果
- **壁纸透明度**：Home `0.94` / Chat `0.28`

![Orion Pixel Space 动态像素壁纸](assets/orion-pixel-orbit.svg)

### 2. Orion Deep Space（电影感 AI 绘画版）

- **配置**：`themes/orion-deep-space.json`
- **壁纸**：`assets/orion-nebula-ai.jpg`（`1344×756` 宽屏概念艺术风格星云壁纸）
- **风格**：斜向流动的氢 α 玫瑰星云与暗紫尘埃丝带，兼顾 Home 视觉张力与 Chat 阅读舒适度
- **壁纸透明度**：Home `0.92` / Chat `0.24`

![Orion Deep Space 绘画风壁纸](assets/orion-nebula-ai.jpg)

## 核心配色与对比度

两套主题的正文、主按钮、强调色及全部 18 个 Prism 语法高亮 token 均通过 **WCAG AA** 对比度检查（正文与主按钮 `≥ 4.5:1`，强调色与语法色 `≥ 3:1`）。

| 角色 | Orion Deep Space | Orion Pixel Space |
| --- | --- | --- |
| Background | `#0d0a0e` | `#0a080f` |
| Sidebar | `#110d12` | `#100c18` |
| Card | `#181219` | `#171122` |
| Foreground | `#f3eaf0` | `#f8e0f0` |
| Primary | `#e2587e` | `#f06090` |
| Code Foreground | `#decbe8` | `#c8d8f8` |
| Link | `#92bef5` | `#a8caff` |
| Success | `#7dd4b5` | `#7ce8c2` |
| Warning | `#ebb975` | `#f7c978` |
| Error | `#f27988` | `#ff7894` |

## 安装方式

将仓库内容克隆到 Antigravity 的全局插件目录 `~/.gemini/config/plugins/orion-deep-space`：

### Windows (PowerShell)

```powershell
git clone https://github.com/reese1v1/orion-deep-space-theme-for-antigravity.git "$env:USERPROFILE\.gemini\config\plugins\orion-deep-space"
```

### macOS / Linux

```bash
git clone https://github.com/reese1v1/orion-deep-space-theme-for-antigravity.git "$HOME/.gemini/config/plugins/orion-deep-space"
```

## 启用与切换

1. 插件目录加载后，在 Antigravity 中打开 **Plugins / Customizations → Orion Deep Space**
2. 在 **Themes** 下选择 **Orion Deep Space** 或 **Orion Pixel Space**，点击 **Apply**
3. 前往 **New chat**（Home 首页）或任意对话页面即可预览壁纸与动态效果
4. 随时可以在 **Settings → Appearance → Preset** 中切换主题或恢复为 `Default`

## 目录结构

```text
orion-deep-space/
├── plugin.json
├── themes/
│   ├── orion-deep-space.json
│   └── orion-pixel-space.json
└── assets/
    ├── orion-nebula-ai.jpg
    └── orion-pixel-orbit.svg
```
