---
name: wechat-formatter
description: |
  将文章内容排版为微信公众号兼容的精美HTML格式，支持多套配色主题。当用户需要：排版公众号文章、生成微信公众号HTML、格式化文章用于微信发布、给文章做排版配色、让文章在手机上好看——都使用这个Skill。也适用于"帮我排版"、"做成公众号格式"、"生成可以粘贴到微信的版本"、"排版成专业的样子"、"精美排版"等请求。即使用户没有明确说"公众号"，只要涉及中文文章排版、微信发布、手机阅读优化，都应该使用这个Skill。
---

# 微信公众号精美排版 Skill

## 这个Skill做什么

将markdown或纯文本文章转换为微信公众号编辑器兼容的**精美排版HTML**。用户在浏览器中打开HTML → 全选复制 → 粘贴到微信公众号编辑器，**格式完整保留**。

支持两套配色主题，用户可指定使用哪套：
- **学术绿金**（默认）：深橄榄绿 + 金色点缀，学术高级感，适合专业内容
- **科技蓝**：蓝色调 + 白底，科技现代感，适合技术教程

## 微信编辑器CSS兼容规则（铁律）

微信公众号编辑器会剥掉大量CSS，以下规则决定格式能否保留：

**全部用 inline style**。微信剥掉所有 `<style>` 块和 `<link>` 标签。每个元素样式写在 `style=""` 属性里，没有例外。

**禁止使用**（微信会剥掉，格式直接丢失）：
- `linear-gradient()` → 用纯色 `background-color`
- `display: flex` / `display: grid` → 用块级布局或 `<table>`
- `position: fixed / sticky`
- `box-shadow`
- `@media` 查询
- `animation` / `transition`
- `::before` / `::after` 伪元素
- `var()` CSS变量
- `<div>` 标签 → 用 `<section>` 替代

**可以安全使用**：
`color`, `background-color`, `font-size`, `font-weight`, `font-style`, `line-height`, `letter-spacing`, `padding`, `margin`, `border`, `border-left`, `border-top`, `border-bottom`, `border-radius`, `text-align`, `width`, `max-width`（百分比）, `display: block / inline-block`

**HTML标签规则**：
- 用 `<section>` 不用 `<div>`
- 用 `<p>` 包裹所有文本，不要裸文本节点
- 不用 `<ul>` `<li>`，用 section 卡片模拟列表
- 代码块用 `<p>` + `white-space:pre-wrap`，不用 `<pre>`
- 图片用 `<img style="width:100%;border-radius:8px;">`

---

## 主题配色

### 主题一：学术绿金（默认）

这是参照高端法律/学术公众号的设计风格，特点是深沉内敛、留白充分、金色点缀增加质感。

```
banner-bg:       #4a5240    （深橄榄绿，头图背景）
banner-text:     #ffffff    （头图标题）
accent-gold:     #c4a55a    （金色，标签/副标题/强调）
accent-gold-dim: #a08840    （暗金，次要金色元素）
body-bg:         #ffffff    （正文白底）
body-text:       #333333    （正文深灰）
secondary-text:  #666666    （次要文字）
muted-text:      #999999    （淡色文字）
heading-color:   #2c3e2c    （标题深绿灰）
left-border:     #4a5240    （标题左边框）
card-bg:         #f7f5f0    （卡片浅暖灰）
card-bg-alt:     #faf8f3    （更浅卡片）
highlight-bg:    #f5f0e5    （编者按/重点框暖色底）
highlight-border:#d4c9a8    （重点框边框）
code-bg:         #2d3331    （代码块深色底）
code-text:       #d4d0c8    （代码文字暖灰）
tag-border:      #c4a55a    （标签边框金色）
footer-bg:       #4a5240    （底部资源块）
warn-bg:         #fff8ee    （警告底色）
warn-text:       #8a6d3b    （警告文字）
success-bg:      #f0f5ee    （推荐底色）
success-text:    #3d5c3a    （推荐文字）
success-border:  #c0d4b8    （推荐边框）
```

### 主题二：科技蓝

科技现代感，适合AI/技术/工具类教程。

```
banner-bg:       #1a2a5e    （深蓝头图）
banner-text:     #ffffff
accent-gold:     #6db3f2    （亮蓝替代金色）
accent-gold-dim: #3a7bd5    （主蓝色）
body-bg:         #ffffff
body-text:       #2c3e50
secondary-text:  #445566
muted-text:      #8899aa
heading-color:   #1a1a2e
left-border:     #3a7bd5
card-bg:         #f0f5ff
card-bg-alt:     #f8faff
highlight-bg:    #f0f5ff
highlight-border:#3a7bd5
code-bg:         #1a1a2e
code-text:       #a8d8ea
tag-border:      #3a7bd5
footer-bg:       #1a2a5e
warn-bg:         #fff8ee
warn-text:       #8a6d3b
success-bg:      #f0f8ee
success-text:    #2d8c3c
success-border:  #c8e6c0
```

用户说"蓝色"、"科技风"、"现代风"时用科技蓝。说"绿色"、"学术"、"高级"、"精美"或不指定时用学术绿金。

---

## 排版结构模板

下面所有模板用学术绿金色值示例。使用科技蓝时，替换对应色值即可。

### 文件整体容器

```html
<section style="max-width:100%;margin:0 auto;padding:0;font-family:-apple-system,BlinkMacSystemFont,'Helvetica Neue','PingFang SC','Microsoft YaHei',sans-serif;font-size:16px;line-height:2;color:#333333;">
```

注意 `line-height:2`——比一般排版更大的行高，让手机阅读舒适。不需要 `<!DOCTYPE>`、`<html>`、`<head>`、`<body>`。

### 头图Banner

这是整篇文章最显眼的部分，决定了第一印象。全宽深色背景，居中排列标签 → 标题 → 副标题 → 作者。

```html
<section style="background-color:#4a5240;padding:40px 24px 36px 24px;text-align:center;">
  <p style="margin:0 0 16px 0;">
    <span style="font-size:12px;color:#c4a55a;letter-spacing:4px;border:1px solid #c4a55a;padding:4px 14px;border-radius:2px;">栏 · 目 · 标 · 签</span>
  </p>
  <p style="font-size:22px;font-weight:700;color:#ffffff;line-height:1.6;margin:0 0 10px 0;">文章主标题</p>
  <p style="font-size:14px;color:#c4a55a;margin:0 0 14px 0;">副标题或一句话简介</p>
  <p style="font-size:12px;color:#b8b0a0;margin:0;">文 | 作者名 · 来源信息</p>
</section>
```

标签文字用间隔点 `·` 分隔每个字，显得精致。比如"法律AI实战"写成"法 · 律 · A I · 实 · 战"。

Banner下紧跟一条装饰线（两色拼接用table模拟）：

```html
<section style="width:100%;height:4px;background-color:#c4a55a;margin:0 0 32px 0;"></section>
```

### 编者按 / 导读框

用于文章开头的编者按、内容提要、作者介绍等。暖色底 + 左边框，营造纸质感。

```html
<section style="background-color:#f5f0e5;border-left:3px solid #c4a55a;border-radius:0 8px 8px 0;padding:20px 24px;margin:0 24px 32px 24px;">
  <p style="font-size:12px;color:#a08840;letter-spacing:3px;margin:0 0 12px 0;">编 · 者 · 按</p>
  <p style="font-size:15px;color:#555;line-height:2;margin:0;">编者按的内容文字。可以介绍作者背景、文章缘起、核心观点等。</p>
</section>
```

### 正文区域

正文内容左右各留24px padding，不要和banner一样全宽。

```html
<section style="padding:0 24px;">
  <!-- 以下所有正文内容放在这个 section 里 -->
</section>
```

### 大节标题（H2）

圆形标记 + 粗体，用于文章一级分节。

```html
<p style="font-size:18px;font-weight:700;color:#2c3e2c;margin:36px 0 20px 0;line-height:1.6;">
  <span style="display:inline-block;width:20px;height:20px;background-color:#4a5240;border-radius:50%;margin-right:10px;vertical-align:middle;"></span>大节标题文字
</p>
```

### 小节标题（H3）

左边框 + 加粗，用于大节下的子标题。

```html
<p style="font-size:16px;font-weight:700;color:#2c3e2c;margin:28px 0 16px 0;padding-left:12px;border-left:3px solid #4a5240;line-height:1.6;">
  （一）小节标题文字
</p>
```

### 正文段落

```html
<p style="font-size:16px;color:#333;margin:0 0 20px 0;line-height:2;">正文内容</p>
```

注意 `margin:0 0 20px 0` 和 `line-height:2`——宽松的段间距和行高是专业排版的关键。

正文中的**加粗强调**：`<strong style="color:#4a5240;">加粗文字</strong>`

正文中的**金色关键词**：`<span style="color:#c4a55a;font-weight:600;">关键词</span>`

正文中的引述：`<span style="color:#999;font-style:italic;">"引述内容"</span>`

### 重点句 / 金句框

用于单独强调的一句话或核心观点。

```html
<section style="background-color:#f5f0e5;border-radius:8px;padding:18px 22px;margin:0 0 24px 0;border-left:3px solid #c4a55a;">
  <p style="font-size:16px;color:#4a5240;margin:0;font-weight:600;line-height:1.8;">重点句内容</p>
</section>
```

### 内容卡片

用于工具介绍、Skill说明、功能列表等结构化内容。

```html
<section style="background-color:#f7f5f0;border-radius:8px;padding:16px 20px;margin:0 0 12px 0;">
  <p style="margin:0 0 6px 0;"><strong style="color:#4a5240;">卡片标题</strong></p>
  <p style="font-size:15px;color:#666;margin:0;line-height:1.8;">卡片内容描述</p>
</section>
```

### 推荐高亮卡片

```html
<section style="background-color:#f0f5ee;border-radius:8px;padding:16px 20px;margin:0 0 12px 0;border:1px solid #c0d4b8;">
  <p style="margin:0 0 6px 0;"><strong style="color:#3d5c3a;">⭐ 推荐标题</strong></p>
  <p style="font-size:15px;color:#666;margin:0;line-height:1.8;">推荐内容</p>
</section>
```

### 警告 / 注意卡片

```html
<section style="background-color:#fff8ee;border-radius:8px;padding:16px 20px;margin:0 0 12px 0;border:1px solid #f0d6b0;">
  <p style="margin:0 0 6px 0;"><strong style="color:#c07800;">⚠️ 注意标题</strong></p>
  <p style="font-size:15px;color:#666;margin:0;line-height:1.8;">注意内容</p>
</section>
```

### 引用块

```html
<section style="background-color:#faf8f3;border-radius:8px;padding:18px 22px;margin:0 0 20px 0;border-left:3px solid #d4c9a8;">
  <p style="font-size:15px;color:#666;margin:0;font-style:italic;line-height:1.8;">引用内容</p>
</section>
```

### 代码块

```html
<section style="background-color:#2d3331;border-radius:8px;padding:16px 20px;margin:0 0 24px 0;">
  <p style="font-size:13px;color:#d4d0c8;font-family:Menlo,Monaco,Consolas,monospace;line-height:1.8;margin:0;white-space:pre-wrap;word-break:break-all;">代码内容，换行用&lt;br&gt;</p>
</section>
```

### 深色强调块

用于核心公式、关键概念、一句话总结。

```html
<section style="background-color:#4a5240;border-radius:10px;padding:22px;margin:0 0 24px 0;text-align:center;">
  <p style="font-size:17px;font-weight:700;color:#ffffff;margin:0;letter-spacing:1px;line-height:1.6;">Agent = 角色定义 + MCP + Skill</p>
</section>
```

### 截图占位框

在需要插入截图的位置生成清晰占位，方便用户后续替换。

```html
<section style="width:100%;padding:40px 20px;margin:0 0 24px 0;background-color:#f7f5f0;border:2px dashed #d4c9a8;border-radius:10px;text-align:center;">
  <p style="font-size:14px;color:#a08840;margin:0 0 4px 0;">📷 截图位置 ①</p>
  <p style="font-size:12px;color:#b0a890;margin:0;">截图说明：具体描述需要截什么图</p>
</section>
```

编号用：①②③④⑤⑥⑦⑧⑨⑩⑪⑫⑬⑭⑮

### 流程图 / 步骤（纵向排列）

用卡片 + 箭头模拟流程，不用flex。

```html
<section style="background-color:#f7f5f0;border-radius:8px;padding:14px 18px;margin:0 0 4px 0;text-align:center;">
  <p style="font-size:14px;color:#4a5240;margin:0;font-weight:600;">步骤一名称</p>
  <p style="font-size:12px;color:#888;margin:4px 0 0 0;">步骤说明</p>
</section>
<p style="text-align:center;color:#c4a55a;margin:0 0 4px 0;font-size:16px;">↓</p>
<section style="background-color:#f7f5f0;border-radius:8px;padding:14px 18px;margin:0 0 4px 0;text-align:center;">
  <p style="font-size:14px;color:#4a5240;margin:0;font-weight:600;">步骤二名称</p>
  <p style="font-size:12px;color:#888;margin:4px 0 0 0;">步骤说明</p>
</section>
```

### 分割线

用于章节之间的视觉分隔。

```html
<section style="width:40px;height:3px;background-color:#c4a55a;margin:32px auto;border-radius:2px;"></section>
```

### 底部资源块

```html
<section style="background-color:#4a5240;border-radius:10px;padding:22px;margin:0 0 20px 0;">
  <p style="font-size:14px;color:#b8b0a0;margin:0 0 10px 0;">文中提到的资源 👇</p>
  <p style="font-size:15px;color:#ffffff;margin:0 0 6px 0;">🌐 链接名称：地址</p>
  <p style="font-size:15px;color:#ffffff;margin:0;">💻 链接名称：地址</p>
</section>
```

### 列表项（卡片模拟）

```html
<section style="background-color:#faf8f3;border-radius:8px;padding:14px 18px;margin:0 0 8px 0;">
  <p style="font-size:15px;color:#555;margin:0;line-height:1.8;">📅 列表项内容</p>
</section>
```

---

## 排版原则

这些原则决定了文章看起来是"专业精美"还是"普通网页"：

1. **充分留白**：段间距20px+，行高2.0，正文区两侧留24px padding。留白是高级感的核心。
2. **Banner头图**：每篇文章开头都有全宽深色头图，这是区别于普通排版的标志性元素。
3. **层次分明**：大节标题用圆形标记，小节标题用左边框，正文无装饰。三级层次，不多不少。
4. **色彩克制**：主体只用深色+金色（或蓝色），不要五颜六色。每篇文章最多3-4种颜色。
5. **卡片化信息**：工具介绍、功能列表等结构化内容用卡片呈现，不用裸文字罗列。
6. **截图占位清晰**：每个占位框写明需要截什么、在哪里截。

## 输出要求

1. 生成完整HTML文件，保存为 `.html`
2. **所有CSS必须inline**——生成后检查是否有 `<style>` 标签残留
3. **不使用任何禁止的CSS属性**——特别是 `linear-gradient`、`display:flex`、`var()`
4. 截图占位框编号连续，说明文字具体明确
5. 用 `present_files` 工具分享给用户

## 用户使用方式

1. 在浏览器（Chrome/Safari/Edge）中打开HTML文件
2. Cmd+A（全选）→ Cmd+C（复制）
3. 打开微信公众号编辑器 → Cmd+V（粘贴）
4. 格式完整保留：头图背景、卡片圆角、代码块、颜色层次
5. 找到截图占位框 → 删除占位文字 → 插入真实截图
