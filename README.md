# Icy Wolf Cursor (v5.1.1) — icyの狼像素风动态鼠标指针

> 救命！家人们谁懂啊😭我直接把绝世小可爱狼堡焊死在鼠标上了！冰蓝狼耳一抖一抖，还会偷偷眨眼、害羞闭眼脸红、露小虎牙狂冒爱心💗！呜呜呜狼堡怎么能这么可爱，每天看桌面都要被萌化了！全套17态动态指针开源自取，快冲👉 https://github.com/HXHndj/icy-wolf-cursor

基于icyの狼角色形象打造的 **Windows 像素风动态鼠标指针套装（v5.1.1）**，包含完整 17 态指针安装包、512×512 主体逐帧 PNG、透明循环 GIF、手工精修三层耳朵与六态面部母版，以及独立表情包 GIF。

<p align="center">
  <img src="emotes/冒爱心.gif" width="150" alt="冒爱心" />
  <img src="emotes/眨眼.gif" width="150" alt="眨眼" />
  <img src="emotes/闭眼脸红.gif" width="150" alt="闭眼脸红" />
</p>

---

## ✨ v5.1.1 套装特色

- **v5.1.1 面部精修**：对全套 6 态面部母版及耳朵前景母版（`head-fg-open`）进行逐像素精修，移除眼部上方多余发丝，额头与刘海过渡更干净自然，并同步重制全套 17 态指针、逐帧素材与独立表情 GIF。
- **手工精修三层耳朵母版 + 20 FPS 丝滑弹性晃耳**：采用手工分层与 3.5× 超采样无穿帮旋转，彻底消除晃耳时的头顶噪点与锯齿；全局加大晃耳幅度并补足 `50~58ms` 弹性缓动过渡（`Link` 冒爱心双耳同步大弹跳特别放大至 `±16.5°`）。
- **新增「微缝眼（`almost-closed`）」六态面部母版**：睁眼 / 半张眼 / 微缝眼 / 闭眼微笑 / 闭眼粉颊 / 弯眼小虎牙，眨眼升级为无重影 4 阶丝滑过渡。
- **符号与角色动效全面精修**：
  - **`Text Select`**：新增 `I .` / `I ..` / `I ...`（2.5× 冰晶打字点）循环输入动效 + 丝滑脸红晃耳。
  - **`Help Select`**：`?` 气泡放大至约 `1.35×` 并加粗像素字形，桌面小尺寸实显更清晰。
  - **`Link`**：3 颗错峰飘起消散的放大像素爱心（`2.56×` 面积）+ 18 FPS 双耳大弹跳。
  - **`Move` 与 4 个 `Resize`（垂直 / 水平 / 对角线×2）**：箭头伸长幅度大幅提升并改为「快伸 → 停 → 快缩 → 停」干脆节拍，全新加入**半张眼专注盯屏 + 低频微缝眼眨眼 + 右耳单独 20 FPS 大幅晃动**动画。
- **全套 17 态完整覆盖**：
  - **11 个动态指针（`.ani`）**：`Normal Select`、`Link`、`Text Select`、`Work`、`Busy`、`Help Select`、`Move`、`Vertical Resize`、`Horizontal Resize`、`Diagonal Resize 1`、`Diagonal Resize 2`（内嵌 `96/64/48/32` 多分辨率无损 32 位 DIB）。
  - **6 个静态指针（`.cur`）**：`Precision Select`、`Handwriting`、`Unavailable`、`Alternate Select`、`Location Select`、`Person Select`（内嵌 `128/96/64/48/32` 全档位多分辨率 DIB）。
- **零跳动 & 零卡顿**：15 个常用态统一等比热点，切换指针时狼头零跳动；所有动态指针单步时长均 `≤ 117ms`（`≤ 7 jiffies`），杜绝 Windows 切换冷启动延迟；透明像素 RGB 归零，杜绝缩放黑边。

---

## 🎬 动态指针预览

| Normal | Link | Text | Work | Busy | Help | Move |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| <img src="frames/normal-select/normal-select.gif" width="96" /> | <img src="frames/link/link.gif" width="96" /> | <img src="frames/text-select/text-select.gif" width="96" /> | <img src="frames/work/work.gif" width="96" /> | <img src="frames/busy/busy.gif" width="96" /> | <img src="frames/help-select/help-select.gif" width="96" /> | <img src="frames/move/move.gif" width="96" /> |

### 全套 17 态总览

![Icy Wolf v5.1.1 17态静态总览](frames/v5.1.1-static-preview.jpg)

### 动态关键帧一览

![Icy Wolf v5.1.1 动态关键帧总览](frames/v5.1.1-frames-sheet.jpg)

---

## 📦 Windows 安装方法

1. 下载并解压 [release/icy-wolf-v5.1.1.zip](release/icy-wolf-v5.1.1.zip)（或直接下载 [release/icy-wolf-v5.1.1/](release/icy-wolf-v5.1.1/) 文件夹）。
2. 右键点击文件夹内的 `右键选择安装.inf`（可参考包内附带的 `安装第一步.png` 与 `安装第二步.png`）：
   - **Windows 10**：右键菜单直接点击 **「安装」**。
   - **Windows 11**：右键 → **「显示更多选项」** → **「安装」**。
3. 弹出管理员权限确认窗口时点击 **「是」**。
4. 安装完成后会自动打开「鼠标属性 - 指针」窗口（如未自动打开，按 `Win + R` 输入 `main.cpl` 回车并切到「指针」选项卡）。
5. 在 **「方案」** 下拉菜单中选择 **`Icy Wolf v5.1.1`**，点击 **「应用」 → 「确定」** 即可生效。

> 卸载 / 恢复默认：在「鼠标属性 → 指针 → 方案」切回「Windows 默认」即可；如需清理文件可删除 `C:\Windows\Cursors\IcyWolfV5_1_1`。

---

## 📁 仓库目录结构

```text
icy-wolf-cursor/
├── assets/                     # 角色与母版素材
│   ├── character/              # 角色立绘与设定参考素材
│   ├── eye-states/             # v5.1.1 逐像素精修六态面部无损母版（含 almost-closed，1254×1254 PNG）
│   └── ear-layers/             # 手工精修可复用三层耳朵分层资产（已同步 v5.1.1 面部精修，1254×1254 PNG）
├── frames/                     # 指针主体逐帧 PNG 与透明循环 GIF（v5.1.1）
│   ├── static-png-set/         # 全套 17 个静态 512×512 PNG
│   ├── <11 个动态指针目录>/     # 各指针 512×512 逐帧 PNG + 160×160 透明循环 GIF
│   ├── v5.1.1-preview.html     # 离线深/浅双背景交互预览页
│   ├── v5.1.1-frames-sheet.jpg # 动态关键帧总览图
│   ├── v5.1.1-static-preview.jpg # 17 态静态总览图
│   └── v5.1.1-eye-states.jpg   # 六态面部对比图
├── emotes/                     # 独立透明循环表情 GIF（400×400，无指针箭头）
│   ├── 冒爱心.gif
│   ├── 眨眼.gif
│   ├── 闭眼脸红.gif
│   └── emotes-preview.html
└── release/                    # Windows 指针安装包
    ├── icy-wolf-v5.1.1/        # 11 .ani + 6 .cur + 右键选择安装.inf + 安装说明与步骤图
    └── icy-wolf-v5.1.1.zip     # 一键下载压缩包
```
