# Icy Wolf Cursor (v5) — icyの狼像素风动态鼠标指针

> 救命！家人们谁懂啊😭我直接把绝世小可爱狼堡焊死在鼠标上了！冰蓝狼耳一抖一抖，还会偷偷眨眼、害羞闭眼脸红、露小虎牙狂冒爱心💗！呜呜呜狼堡怎么能这么可爱，每天看桌面都要被萌化了！全套17态动态指针开源自取，快冲👉 https://github.com/HXHndj/icy-wolf-cursor

基于icyの狼角色形象打造的 **Windows 像素风动态鼠标指针套装（v5）**，包含完整 17 态指针安装包、512×512 主体逐帧 PNG、透明循环 GIF、精修五态面部母版与独立表情包 GIF。

<p align="center">
  <img src="emotes/冒爱心.gif" width="150" alt="冒爱心" />
  <img src="emotes/眨眼.gif" width="150" alt="眨眼" />
  <img src="emotes/闭眼脸红.gif" width="150" alt="闭眼脸红" />
</p>

---

## ✨ v5 套装特色

- **逐像素精修面部五态母版**：睁眼 / 半眨眼 / 闭眼微笑 / 闭眼粉颊 / 弯眼小虎牙，脸部以外 100% 像素级一致，动画过渡顺滑无闪烁。
- **Link 链接态放大爱心**：3 颗错峰飘起消散的像素爱心放大至 **2.56×** 面积，40px / 48px 桌面实显清晰饱满、无切边无遮挡。
- **全套 17 态完整覆盖**：
  - **11 个动态指针（`.ani`）**：`Normal Select`、`Link`、`Text Select`、`Work`、`Busy`、`Help Select`、`Move`、`Vertical Resize`、`Horizontal Resize`、`Diagonal Resize 1`、`Diagonal Resize 2`（内嵌 `96/64/48/32` 多分辨率无损 32 位 DIB）。
  - **6 个静态指针（`.cur`）**：`Precision Select`、`Handwriting`、`Unavailable`、`Alternate Select`、`Location Select`、`Person Select`（内嵌 `128/96/64/48/32` 全档位多分辨率 DIB）。
- **零跳动 & 零卡顿**：15 个常用态统一等比热点，切换指针时狼头零跳动；所有动态指针单步时长均 `≤ 117ms`，杜绝 Windows 切换冷启动延迟；透明像素 RGB 归零，杜绝缩放黑边。

---

## 🎬 动态指针预览

| Normal | Link | Text | Work | Busy | Help | Move |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| <img src="frames/normal-select/normal-select.gif" width="96" /> | <img src="frames/link/link.gif" width="96" /> | <img src="frames/text-select/text-select.gif" width="96" /> | <img src="frames/work/work.gif" width="96" /> | <img src="frames/busy/busy.gif" width="96" /> | <img src="frames/help-select/help-select.gif" width="96" /> | <img src="frames/move/move.gif" width="96" /> |

### 全套 17 态总览

![Icy Wolf v5 17态静态总览](frames/v5-static-preview.jpg)

### 动态关键帧一览

![Icy Wolf v5 动态关键帧总览](frames/v5-frames-sheet.jpg)

---

## 📦 Windows 安装方法

1. 下载并解压 [release/icy-wolf-v5.zip](release/icy-wolf-v5.zip)（或直接下载 [release/icy-wolf-v5/](release/icy-wolf-v5/) 文件夹）。
2. 右键点击文件夹内的 `右键选择安装.inf`（可参考包内附带的 `安装第一步.png` 与 `安装第二步.png`）：
   - **Windows 10**：右键菜单直接点击 **「安装」**。
   - **Windows 11**：右键 → **「显示更多选项」** → **「安装」**。
3. 弹出管理员权限确认窗口时点击 **「是」**。
4. 安装完成后会自动打开「鼠标属性 - 指针」窗口（如未自动打开，按 `Win + R` 输入 `main.cpl` 回车并切到「指针」选项卡）。
5. 在 **「方案」** 下拉菜单中选择 **`Icy Wolf v5`**，点击 **「应用」 → 「确定」** 即可生效。

> 卸载 / 恢复默认：在「鼠标属性 → 指针 → 方案」切回「Windows 默认」即可；如需清理文件可删除 `C:\Windows\Cursors\IcyWolfV5`。

---

## 📁 仓库目录结构

```text
icy-wolf-cursor/
├── assets/                   # 狼堡主要素材
│   ├── character/            # 角色立绘与设定参考素材
│   └── eye-states/           # v5 逐像素精修五态面部无损母版（1254×1254 PNG）
├── frames/                   # 指针主体逐帧 PNG 与透明循环 GIF（v5）
│   ├── static-png-set/       # 全套 17 个静态 512×512 PNG
│   ├── <11 个动态指针目录>/   # 各指针 512×512 逐帧 PNG + 160×160 透明循环 GIF
│   ├── v5-preview.html       # 离线深/浅双背景交互预览页
│   ├── v5-frames-sheet.jpg   # 动态关键帧总览图
│   ├── v5-static-preview.jpg # 17 态静态总览图
│   └── v5-eye-states.jpg     # 五态面部对比图
├── emotes/                   # 独立透明循环表情 GIF（400×400，无指针箭头）
│   ├── 冒爱心.gif
│   ├── 眨眼.gif
│   ├── 闭眼脸红.gif
│   └── emotes-preview.html
└── release/                  # Windows 指针安装包
    ├── icy-wolf-v5/          # 11 .ani + 6 .cur + 右键选择安装.inf + 安装说明与步骤图
    └── icy-wolf-v5.zip       # 一键下载压缩包
```
