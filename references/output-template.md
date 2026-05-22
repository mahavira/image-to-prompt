# 提示词输出模板

此模板用于组装「图片逆向提示词」的三层输出结构。

---

## 层级 1: 简洁版（~100 字）

**格式：**
```
[画风] [主题描述]，[核心元素1]，[核心元素2]，[核心元素3]，[主色调]，[关键视觉特征]，--ar [宽高比]
```

**示例：**
```
扁平化 UI 设计，手机 App 首页界面，顶部导航栏+搜索框，中部卡片列表，底部 Tab 栏，蓝色主色调，圆角卡片 12px，浅灰背景 #F5F5F5，--ar 9:16
```

---

## 层级 2: 标准版（~300 字）

**格式：**
```
[画风/风格] [主题用途]
[整体布局描述：几大区域，排列方式]
[配色方案：背景色 hex，主色 hex，辅色 hex，文字色 hex]
[组件逐一描述：名称+位置+关键样式参数]
[字体排版：字体族、字号层级、字重]
[边框阴影效果：关键数值参数]
[特殊效果：渐变/模糊/纹理等]
--ar [宽高比]
```

**示例：**
```
Modern flat UI design, mobile app home screen.

Layout: Top navigation bar with back button and title, search bar below, card list with 3 cards in vertical scroll, fixed bottom tab bar with 4 tabs.

Color palette: Background #F5F5F5, Card surface #FFFFFF, Primary #3B82F6, Text primary #1A1A1A, Text secondary #9CA3AF, Border #E5E7EB.

Components:
- Header bar: height 56px, white #FFFFFF background, center-aligned title in bold 18px #1A1A1A, left-aligned back arrow icon
- Search bar: margin 12px 16px, height 40px, background #F3F4F6, border-radius 20px, placeholder text #9CA3AF 14px
- Card: margin 0 16px 12px, padding 16px, background #FFFFFF, border-radius 12px, box-shadow 0 2px 8px rgba(0,0,0,0.06), contains icon + title + description
- Bottom tab bar: height 56px, background #FFFFFF, 4 tabs with icons + labels, active tab colored #3B82F6

Typography: sans-serif (similar to Inter/SF Pro), title 18px Bold, body 14px Regular, caption 12px Regular.

Effects: Subtle box-shadow on cards for depth, rounded search bar for friendly appearance.

--ar 9:16
```

---

## 层级 3: 详细版（按维度展开清单）

**直接使用 SKILL.md 中 Step 2 的 11 个分析维度逐项输出。**

每个维度使用如下格式：

### [维度名称]
- 元素A:
  - 属性1: [值]
  - 属性2: [值]
- 元素B:
  - 属性1: [值]
  ...

不合理的维度标注「N/A」并跳过。
