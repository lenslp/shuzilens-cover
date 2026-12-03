<div align="center">

# 🎨 ShuziLens Cover (`shuzilens-cover`)

**高点击率双比例（`3:4` 小红书/抖音 × `4:3` B站/YouTube）AI 封面生成器 Skill**  
从核心卖点到高清双比例 PNG 交付 —— 与 [shuzilens-video](https://github.com/lenslp/shuzilens-video) 解耦，按需单独调用。

[![Dual Ratio](https://img.shields.io/badge/Output-3%3A4_%26_4%3A3_HD_PNG-7c6cf6?style=for-the-badge)](https://shuzilens.cn)
[![Styles](https://img.shields.io/badge/Aesthetics-6_Cover_Styles-e5a93c?style=for-the-badge)](./SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-10b981?style=for-the-badge)](./LICENSE)

[⚡ 10 秒一行安装](#-10-秒一行安装) · [🖼️ 六大风格与双比例样张](#-双比例高点击封面样张) · [📏 设计铁律](#-核心设计铁律)

</div>

---

## 🖼️ 双比例高点击封面样张

> 自动产出 **`4:3` 横版**（B站 / YouTube）与 **`3:4` 竖版**（小红书 / 抖音），短边 `≥ 1200px`，默认纯净无角落水印。

| 小红书暖米手账荧光笔风（`4:3`） | 黑金社论实景拼贴风（`4:3`） | 极简白紫金工作室风（`4:3`） |
| :---: | :---: | :---: |
| <img src="./assets/cover-xhs-4x3.webp" alt="小红书暖米手账风 4:3" width="100%" /> | <img src="./assets/cover-fengji-4x3.webp" alt="黑金社论拼贴风 4:3" width="100%" /> | <img src="./assets/cover-4x3.webp" alt="极简白紫金工作室风 4:3" width="100%" /> |

| 小红书竖版封面（`3:4`） | 黑金社论竖版封面（`3:4`） | 极简白紫金竖版封面（`3:4`） |
| :---: | :---: | :---: |
| <img src="./assets/cover-xhs-3x4.webp" alt="小红书暖米手账风 3:4" width="76%" /> | <img src="./assets/cover-fengji-3x4.webp" alt="黑金社论拼贴风 3:4" width="76%" /> | <img src="./assets/cover-3x4.webp" alt="极简白紫金工作室风 3:4" width="76%" /> |

---

## 🎨 六大标准封面流派

1. **极简白紫金工作室风**：百叶窗日光白工作室 + 电光紫金弧线 + Studio Display 实景（支持 `gpt-image-2` 图生图）。
2. **Apple 极简清爽粉调编辑风**：冷白网格 + 冰川蓝/淡雾紫柔光 + 轻 3D 透视重组控件（小红书 / B站默认主力）。
3. **清爽科技杂志风**：瑞士网格 + 鼠尾草绿几何托底 + 编号索引（适合硬核架构与对比专题）。
4. **抖音 3D 暗夜强对比风**：深炭黑舞台 + 纯白大字 + 3D 玻璃方块，严格映射 `studio-violet` / `obsidian-gold` / `warm-coral` 三套主题色。
5. **黑金社论实景拼贴风**：`2×3` 微倾斜实景拼贴 + 公众号黄笔高亮卡 + 暖金追问大字。
6. **小红书暖米手账荧光笔风**：暖米网格纸张底 + 珊瑚橙痛点胶囊 + 荧光黄马克笔笔刷高亮。

---

## 📏 核心设计铁律

- **极简高张力（防平台判「封面不佳」）**：只放超大主标题（`1~2` 行）+ 大主视觉，不堆砌小字副标题与角落水印。
- **设备透视贴合**：截图叠加进照片屏幕时，按四角坐标计算 `matrix3d` 透视贴合并裁净外边距。
- **双比例一次验收**：Headless Chrome 渲染后自动用 `sips` 核对尺寸并看图验收，同步输出合规标题、简介、标签与首评文案。

---

## ⚡ 10 秒一行安装

### 方式一：一行 CLI 命令全局安装（推荐）
```bash
npx -y skills add lenslp/shuzilens-cover -g --all
```

### 方式二：一句话让 AI Agent 自动安装
```text
帮我安装 https://github.com/lenslp/shuzilens-cover 作为 shuzilens-cover Skill
```

### 装好后怎么用？
在任意项目目录或对话中直接说：
> **「用 shuzilens-cover 给这期视频做一套 3:4 和 4:3 的高点击封面」**

---

<div align="center">

配套视频工作流：**[lenslp/shuzilens-video](https://github.com/lenslp/shuzilens-video)** · 官网：**[shuzilens.cn](https://shuzilens.cn)**

</div>
