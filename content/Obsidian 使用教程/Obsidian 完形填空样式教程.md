---
tags:
  - Obsidian
  - CSS
  - 完形填空
  - 隐藏
---

# Obsidian 完形填空样式教程

在 Obsidian 中进行复习或记忆时，常见的一种做法是把关键内容先遮住，仅在需要确认时再显示。对于粗体文字或高亮文字，如果每次都需要手动删除再恢复，显然并不现实。更合适的方式是通过一段 CSS 片段，在阅读视图中把指定内容隐藏为可悬停显示的遮罩。

本文介绍一套**Cloze** 样式方案。它在原主题“隐藏粗体、悬停显示”的基础上，进一步支持对不同颜色的高亮文字分别隐藏，并允许通过 **Style Settings** 插件调整遮罩外观。整套方案以 CSS 片段形式运行，不依赖特定主题，也不会修改笔记的原始 Markdown 内容。

## 目录

1. [方案定位与适用场景](Obsidian%20完形填空样式教程.md#1.%20方案定位与适用场景)
2. [前提条件](Obsidian%20完形填空样式教程.md#2.%20前提条件)
3. [安装 CSS 片段与 Style Settings](Obsidian%20完形填空样式教程.md#3.%20安装%20CSS%20片段与%20Style%20Settings)
4. [通过 cssclasses 控制隐藏范围](Obsidian%20完形填空样式教程.md#4.%20通过%20cssclasses%20控制隐藏范围)
5. [在笔记中使用完形填空](Obsidian%20完形填空样式教程.md#5.%20在笔记中使用完形填空)
6. [Style Settings 自定义选项](Obsidian%20完形填空样式教程.md#6.%20Style%20Settings%20自定义选项)
7. [与高亮插件的兼容性](Obsidian%20完形填空样式教程.md#7.%20与高亮插件的兼容性)
8. [常见问题与注意事项](Obsidian%20完形填空样式教程.md#8.%20常见问题与注意事项)
9. [进阶用法与调整建议](Obsidian%20完形填空样式教程.md#9.%20进阶用法与调整建议)
10. [参考资源](Obsidian%20完形填空样式教程.md#10.%20参考资源)

## 1. 方案定位与适用场景

这套样式解决的是一个具体问题：**在不改动笔记原文的前提下，把需要记忆的内容暂时遮挡，鼠标悬停时再显示**。

适用场景包括：

- 语言学习中的词汇、语法填空。
- 考试复习中对定义、公式、年代等关键信息的遮挡自测。
- 任何需要在阅读视图中“先回忆、后确认”的笔记内容。

它与其他复习类插件（如 Spaced Repetition、Anki 联动插件）的定位不同。那些插件侧重于调度和卡片生成，而本文的 Cloze 样式只负责**阅读视图中的视觉隐藏与悬停揭示**，不涉及复习计划、数据统计或间隔重复算法。两者可以并存：用 Cloze 样式快速自测，用复习插件管理长期记忆节奏。

> 💡 说明
>
> Cloze 效果**仅在阅读视图**中生效。编辑视图或实时预览中，被标记的文字仍然正常可见，不会影响编辑。样式本身也不修改任何 Markdown 源内容，删除 `cssclasses` 或禁用片段后，笔记立即恢复原样。

## 2. 前提条件

### 2.1 Obsidian 版本与平台

本文的操作基于 Obsidian 桌面版（Windows、macOS、Linux 均可）。CSS 片段与 `cssclasses` 是 Obsidian 原生支持的功能，不依赖特定操作系统。移动端同样可以使用 CSS 片段，但安装方式和文件夹路径与桌面版略有不同（见 3.3）。

### 2.2 所需的插件

| 插件 | 是否必需 | 作用 |
|---|---|---|
| **Style Settings** | 可选 | 提供图形界面调整遮罩颜色、内边距、圆角等变量 |
| **Colorful Highlights** | 可选 | 生成带 emoji 前缀的多色高亮，可与 Cloze 高亮隐藏配合 |
| **Highlightr** | 可选 | 生成 `hltr-颜色` 类的高亮，本文样式兼容其 class 形式 |

**Style Settings** 不是必需的。如果不安装，遮罩会使用 CSS 中写死的默认颜色，仍然可以正常工作，只是无法通过界面微调。Colorful Highlights 和 Highlightr 同样只在需要多色高亮时才有意义；如果只用 Obsidian 原生高亮（`==文字==`）和粗体，这两个插件可以完全跳过。

## 3. 安装 CSS 片段与 Style Settings

### 3.1 将 CSS 文件放入 snippets 文件夹

Obsidian 的 CSS 片段统一存放在库配置文件夹下的 `snippets` 目录中。桌面版的操作路径如下：

1. 打开 Obsidian **设置**。
2. 进入 **外观** → **CSS 代码片段**。
3. 点击 **打开代码片段文件夹**（文件夹图标）。
4. 将本文附录中的 CSS 文件保存到该文件夹内。文件扩展名必须为 `.css`，文件名可以自定义，例如 `cloze.css`。

> 📎获取完整代码
>
> 1.为了提升阅读体验，完整代码已放置于本文末尾附录部分，可直接前往复制使用。
> 2.关注微信公众号：Obsidianist，回复关键词：完形填空，后台即会自动回复完整代码文件下载地址，下载后放入库根目录 `.obsidian/snippets` 文件夹，在「外观」设置中启用对应片段即可。

### 3.2 启用片段

回到 **设置 → 外观 → CSS 代码片段**，点击 **重新加载代码片段**（刷新图标），新放入的文件会出现在列表中。点击其右侧的开关将其启用。

启用后，Obsidian 会自动监听该 CSS 文件的变动。后续修改并保存文件时，样式会即时更新，通常不需要重启 Obsidian。

### 3.3 移动端的放置方式（如需要）

如果同时在移动端使用，需要通过文件管理器找到库的配置文件夹，在其中创建或打开 `snippets` 文件夹，把 CSS 文件放入，然后在 Obsidian 移动端的 **设置 → 外观 → CSS 代码片段** 中重新加载并启用。

### 3.4 安装并启用 Style Settings（可选）

如果希望通过图形界面调整遮罩外观，在 **设置 → 第三方插件 → 社区插件市场** 中搜索 **Style Settings**，安装并启用。启用后，**设置** 中会出现 **Style Settings** 入口，本文 CSS 中定义的 `/* @settings` 配置项会自动出现在其中。

## 4. 通过 cssclasses 控制隐藏范围

### 4.1 基本用法

在需要启用 Cloze 效果的笔记中，于 YAML 属性区（Frontmatter）的 `cssclasses` 字段下添加对应的 class 名称。例如，同时隐藏粗体和高亮：

```yaml
---
cssclasses:
  - cloze
---
```

`cssclasses` 是 Obsidian 的内置属性，用于将自定义 CSS class 绑定到单篇笔记。一个笔记可以同时使用多个 class，每行一个，使用 `-` 列表格式。

### 4.2 可用的 class 一览

| class | 隐藏对象 |
|---|---|
| `cloze` | 同时隐藏**粗体**文字和**所有颜色**的高亮文字 |
| `cloze-bold` | 仅隐藏粗体文字，不影响任何高亮 |
| `cloze-highlight` | 仅隐藏所有颜色的高亮文字，不影响粗体 |
| `cloze-highlight-default` | 仅隐藏**默认颜色**的高亮文字 |
| `cloze-highlight-red` | 仅隐藏**红色**高亮文字 |
| `cloze-highlight-orange` | 仅隐藏**橙色**高亮文字 |
| `cloze-highlight-yellow` | 仅隐藏**黄色**高亮文字 |
| `cloze-highlight-green` | 仅隐藏**绿色**高亮文字 |
| `cloze-highlight-blue` | 仅隐藏**蓝色**高亮文字 |
| `cloze-highlight-purple` | 仅隐藏**紫色**高亮文字 |

> 💡 说明
>
> 这些 class 名称是**本文 CSS 片段定义的固定值**，并非 Obsidian 的通用默认值。使用时必须与 CSS 中的选择器完全一致，不能自行更名。如果希望改用其他名称，需要同时修改 CSS 中对应的选择器（参见 9.1）。

### 4.3 选择策略

如果一篇笔记同时包含粗体和高亮，且希望全部隐藏，使用 `cloze` 即可。如果只想隐藏某一种颜色（例如只隐藏红色高亮，保留其他颜色高亮和粗体），则使用 `cloze-highlight-red`。多个 class 可以组合使用，但通常没有必要——`cloze` 已经覆盖了粗体和全部高亮；如果同时写 `cloze` 和 `cloze-bold`，后者不会产生额外效果。

## 5. 在笔记中使用完形填空

### 5.1 粗体隐藏

在笔记中用 Markdown 粗体语法标记需要遮挡的内容：

```text
法国的首都是**巴黎**。
```

当该笔记的 `cssclasses` 包含 `cloze` 或 `cloze-bold` 时，阅读视图中 **巴黎** 会显示为一块带背景遮罩的区域，文字本身不可见。将鼠标悬停到遮罩上，文字以淡入过渡显示，颜色跟随当前主题的粗体颜色（`--bold-color`）。

### 5.2 默认高亮隐藏

使用 Obsidian 原生高亮语法：

```text
法国的首都是==巴黎==。
```

当 `cssclasses` 包含 `cloze` 或 `cloze-highlight-default` 时，高亮区域内的文字会被隐藏，但高亮背景本身保留。悬停后文字恢复显示，并保留高亮原本的文字颜色。

### 5.3 彩色高亮隐藏

彩色高亮通常由 **Colorful Highlights** 或 **Highlightr** 生成。以 Colorful Highlights 为例，其语法是在高亮文本前加 emoji 前缀来映射颜色：

```text
法国的首都是==🇫🇷巴黎==。
```

Colorful Highlights 会将 emoji 隐藏，并根据映射关系为高亮赋予对应颜色。在阅读视图中，如果笔记的 `cssclasses` 包含 `cloze` 或 `cloze-highlight-red`（假设该 emoji 映射为红色），高亮内的文字会被隐藏，悬停后显示。

> ⚠️ 注意（特定设置）
>
> 以上 emoji 与颜色的映射关系**取决于 Colorful Highlights 插件中的实际配置**，并非固定不变。不同用户可能把同一个 emoji 映射到不同颜色。如果你使用的 emoji 映射与本文示例不同，隐藏效果会按你实际的映射关系生效——`cloze-highlight-red` 只会作用于被插件判定为红色的高亮，而不是“带有某个特定 emoji”的高亮。如需确认自己的映射关系，打开 Colorful Highlights 的设置页面查看 **Emoji mappings** 部分。

### 5.4 恢复时的选择

恢复文件或排查样式问题时，有时需要暂时关闭 Cloze 效果。最直接的方式是从笔记的 `cssclasses` 中移除对应的 class，保存后阅读视图会立即恢复正常显示。也可以在外观设置中临时关闭 CSS 片段的开关，但这会影响所有使用该片段的笔记。

## 6. Style Settings 自定义选项

如果已安装并启用 Style Settings，在 **设置 → Style Settings → Cloze** 下会出现以下四项。这些配置定义在 CSS 文件开头的 `/* @settings */` 注释块中，Style Settings 会自动扫描并渲染为图形控件。

### 6.1 粗体隐藏背景色

- **类型**：主题感知颜色（`variable-themed-color`）
- **默认值**：浅色模式 `#DFDAD9`，深色模式 `#403D52`

控制粗体遮罩的背景颜色。该设置仅影响**粗体隐藏**的遮罩；高亮文字隐藏时仍然保留高亮自身的背景色，不会被这个变量覆盖。如果你使用的主题有明确的背景层次，可以将此值调整为与主题背景协调的灰色或低饱和度颜色。

### 6.2 粗体隐藏区域垂直内边距

- **类型**：数值（`variable-number`），单位 px
- **默认值**：`0`

控制粗体遮罩上下方向的留白。默认 `0` 时，遮罩紧贴文字行高；增大此值会让遮罩在垂直方向显得更高，适合行距较大的排版。不建议设置过大，否则遮罩可能侵入相邻行的视觉空间。

### 6.3 粗体隐藏区域圆角半径

- **类型**：数值（`variable-number`），单位 px
- **默认值**：`7`

控制遮罩四个角的圆角大小。`0` 为直角，数值越大越圆润。这个值同时作用于粗体遮罩的四个角。

### 6.4 粗体隐藏文字垂直位置

- **类型**：文本（`variable-text`）
- **默认值**：`middle`

对应 CSS `vertical-align` 属性。默认 `middle` 使粗体区域相对所在行垂直居中。如果发现遮罩与周围文字的基线不齐，可以尝试 `baseline`、`top`、`bottom`，或使用长度值如 `1px`、`-1px`、`0.1em` 进行微调。此设置只影响粗体隐藏，不作用于高亮。

## 7. 与高亮插件的兼容性

### 7.1 Colorful Highlights

Colorful Highlights 通过 emoji 前缀为 `==高亮==` 赋予颜色，支持默认、红、橙、黄、绿、蓝、紫等槽位，并可通过设置扩展到橙、青、品红、灰、黑等额外颜色。本文 CSS 的高亮隐藏选择器专门处理了该插件生成的 `mark` 元素结构，包括其可能携带的 `data-ch-original-text` 属性，以区分不同颜色的高亮。

需要明确的是：**Cloze 样式不负责“制造颜色”，只负责“隐藏已经着色的高亮中的文字”**。颜色由 Colorful Highlights 生成，Cloze 片段在其基础上叠加透明文字和悬停恢复的效果。

### 7.2 Highlightr

Highlightr 在“CSS Classes”模式下生成形如 `<mark class="hltr-red">文字</mark>` 的标记。本文 CSS 对 `.hltr-red`、`.hltr-orange`、`.hltr-yellow`、`.hltr-green`、`.hltr-blue`、`.hltr-purple` 等 class 做了对应处理，因此 `cloze-highlight-red` 等 class 同样可以作用于 Highlightr 生成的同色高亮。

Highlightr 如果使用“Inline CSS”模式（`<mark style="background: …">`），则不会生成 `hltr-` 类，本文 CSS 无法通过 class 精准区分其颜色。此时这些内联样式的高亮**不会被彩色隐藏 class 单独识别**；如果笔记启用了 `cloze` 或 `cloze-highlight`，它们可能作为普通 `mark` 元素被隐藏，但无法按颜色选择性控制。如需按颜色控制，建议在 Highlightr 设置中切换为 CSS Classes 模式。

### 7.3 原生高亮

Obsidian 原生 `==文字==` 生成不带特殊 class 的 `mark` 元素。本文 CSS 通过 `mark:not([class*="ch-reading-highlight-"]):not([class*="hltr-"]):not([data-highlight]):not([data-color])` 等选择器将其识别为“默认高亮”。因此即使不安装任何高亮插件，`cloze` 和 `cloze-highlight-default` 也能正常工作。

## 8. 常见问题与注意事项

### 8.1 隐藏效果只在阅读视图生效

这是设计行为，不是故障。编辑视图和实时预览中，文字保持可见，以便正常编辑。不要在编辑视图中期待遮罩效果。

### 8.2 悬停后文字颜色异常

粗体悬停时，文字颜色取自当前主题的 `--bold-color` 变量。如果使用的主题没有正确定义该变量，或者将其设为了与背景相近的颜色，悬停后可能看不清文字。此时可以在主题设置中确认 `--bold-color`，或在 Style Settings 之外通过额外的 CSS 覆盖：

```css
.cloze strong:hover {
  color: var(--text-normal) !important;
}
```

但优先建议保留 `--bold-color`，因为它通常经过主题作者调校，与整体配色一致。

### 8.3 彩色高亮没有被隐藏

首先确认笔记的 `cssclasses` 中是否包含了与目标颜色对应的 class（例如 `cloze-highlight-red` 而不是 `cloze-highlight`）。其次确认高亮是由 Colorful Highlights 或 Highlightr 生成的、带有可识别 class 或属性的 `mark` 元素。如果使用的是其他高亮插件，且其生成的 HTML 结构不包含本文选择器所匹配的 class 或属性，则可能无法被精准识别。这种情况下，可以退而使用 `cloze-highlight`（隐藏所有 `mark` 文字），或者根据该插件的实际 HTML 结构调整 CSS 选择器。

### 8.4 多个 `cssclasses` 之间的优先级

如果同时写入了 `cloze` 和 `cloze-bold`，由于 `cloze` 的选择器已经覆盖了粗体，`cloze-bold` 不会产生额外隐藏效果，也不会导致冲突。如果同时写入了 `cloze` 和 `cloze-highlight-red`，`cloze` 会隐藏所有高亮，`cloze-highlight-red` 的额外规则不会改变最终结果。通常根据需求选择一个主 class 即可，无需叠加。

### 8.5 CSS 更新后未生效

保存 CSS 文件后，Obsidian 通常会自动应用更改。如果未生效，在 **外观 → CSS 代码片段** 中点击 **重新加载代码片段**，或使用命令面板执行 **Reload app without saving** 刷新界面。

## 9. 进阶用法与调整建议

### 9.1 更换 class 名称

如果不喜欢 `cloze` 这个命名，可以同时修改两处：

1. CSS 文件中所有 `:is(.cloze, .cloze-bold)`、`:is(.cloze, .cloze-highlight)` 等选择器中的 `cloze` 替换为新名称（例如 `memorize`）。
2. 笔记的 `cssclasses` 中使用新名称。

高亮专用 class（`cloze-highlight-red` 等）的命名模式是 `cloze-highlight-{颜色}`，如果要改前缀，需要同步修改 CSS 中所有对应选择器。改动量较大，通常不建议在没有明确需求时重命名。

### 9.2 同时使用多个隐藏维度

如果一篇笔记既想隐藏粗体、又想隐藏红色高亮，但**不希望隐藏黄色高亮**，不应使用 `cloze`（它会隐藏全部高亮），而应组合：

```yaml
cssclasses:
  - cloze-bold
  - cloze-highlight-red
```

这样粗体和红色高亮被隐藏，黄色高亮保持可见。`cloze-bold` 与 `cloze-highlight-red` 的选择器互不重叠，可以安全组合。

### 9.3 为不同笔记设置不同遮罩外观

Style Settings 的配置是**全局生效**的，同一库中所有使用该片段的笔记共享同一套遮罩颜色、圆角和内边距。如果希望某些笔记使用不同外观，目前需要通过额外的 CSS 片段结合笔记的 `cssclasses` 来覆盖变量。例如，创建第二个 CSS 片段：

```css
.note-wide-mask .cloze strong {
  --cloze-mask-color: #2a2a3a;
}
```

然后在目标笔记的 `cssclasses` 中加入 `note-wide-mask`。这种做法的前提是理解 CSS 变量的继承和覆盖规则，属于较高级的定制。

### 9.4 与间隔重复工作流的配合

如果使用 Spaced Repetition 等插件，通常不需要把 Cloze 样式和卡片的“挖空”语法混为一谈。一种可行的分工是：在源笔记中用 `==高亮==` 或 `**粗体**` 标记需要记忆的内容，并启用 Cloze 样式用于日常阅读自测；同时用 Spaced Repetition 插件在复习界面中处理卡片调度。两者各司其职，Cloze 样式负责“看笔记时先遮住再揭示”的即时自测，复习插件负责长期节奏。

## 10. 参考资源

- [Style Settings 插件 GitHub 仓库](https://github.com/mgmeyers/obsidian-style-settings)
- [Colorful Highlights 插件 GitHub 仓库](https://github.com/Moyf/colorful-highlights)
- [Highlightr 插件 User Guide（DeepWiki）](https://deepwiki.com/chetachiezikeuzor/Highlightr-Plugin/2-user-guide)
- [Obsidian 官方文档：CSS snippets](https://obsidian.md/help/snippets)

---

## 附录

### cloze.css

**用途**：为笔记提供粗体隐藏、默认高亮隐藏以及多色高亮隐藏的完形填空效果，仅作用于阅读视图。配合 `cssclasses` 中的 `cloze`、`cloze-bold`、`cloze-highlight` 及 `cloze-highlight-{颜色}` 使用。开头的 `/* @settings */` 块供 Style Settings 读取，用于调整遮罩背景色、内边距、圆角和垂直位置。

```css
/* @settings
name: Cloze
id: cloze-snippet
settings:
  -
    id: cloze-mask-color
    title: 粗体隐藏背景色
    description: 粗体文字被隐藏时显示的遮罩背景颜色。高亮文字保留各自原有的高亮背景。
    type: variable-themed-color
    format: hex
    opacity: false
    default-light: '#DFDAD9'
    default-dark: '#403D52'
  -
    id: cloze-bold-vertical-padding
    title: 粗体隐藏区域垂直内边距
    description: 调整隐藏粗体遮罩区域的上下留白，从而改变遮罩区域的视觉高度。数值越大，遮罩区域越高。
    type: variable-number
    default: 0
    format: px
  -
    id: cloze-bold-border-radius
    title: 粗体隐藏区域圆角半径
    description: 同时调整隐藏粗体遮罩区域四个角的圆角大小。
    type: variable-number
    default: 7
    format: px
  -
    id: cloze-bold-vertical-align
    title: 粗体隐藏文字垂直位置
    description: 输入 CSS vertical-align 值。默认 middle，使粗体区域相对所在行垂直居中；也可以输入 baseline、top、bottom、1px、-1px 或 0.1em 等值。
    type: variable-text
    default: middle
*/

body.theme-light {
  --cloze-mask-color: #DFDAD9;
}

body.theme-dark {
  --cloze-mask-color: #403D52;
}

:is(.cloze, .cloze-bold) strong,
:is(.cloze, .cloze-bold) strong em {
  background-color: var(--cloze-mask-color);
  box-decoration-break: clone;
  color: transparent !important;
  transition: color 0.6s ease-in-out, background-color 0.6s ease-in-out;
  border-radius: var(--cloze-bold-border-radius, 7px);
  padding: var(--cloze-bold-vertical-padding, 0px) 3px;
}

/* Vertical alignment of the complete bold inline box. */
:is(.cloze, .cloze-bold) strong {
  vertical-align: var(--cloze-bold-vertical-align, middle);
}

:is(.cloze, .cloze-bold) strong:hover,
:is(.cloze, .cloze-bold) strong em:hover {
  color: var(--bold-color) !important;
  background-color: transparent;
  cursor: pointer;
}

:is(.cloze, .cloze-highlight) mark,
.cloze-highlight-default mark:not([class*="ch-reading-highlight-"]):not([class*="hltr-"]):not([data-highlight]):not([data-color]),
.cloze-highlight-default mark[data-highlight="default"],
.cloze-highlight-default mark[data-color="default"],
.cloze-highlight-default mark:is(.ch-reading-highlight-red, .ch-reading-highlight-orange, .ch-reading-highlight-yellow, .ch-reading-highlight-green, .ch-reading-highlight-blue, .ch-reading-highlight-purple, .ch-reading-highlight-cyan, .ch-reading-highlight-magenta, .ch-reading-highlight-gray, .ch-reading-highlight-black):not([data-ch-original-text*="🔴"]):not([data-ch-original-text*="🟥"]):not([data-ch-original-text*="❤️"]):not([data-ch-original-text*="🍓"]):not([data-ch-original-text*="🍎"]):not([data-ch-original-text*="🟠"]):not([data-ch-original-text*="🟧"]):not([data-ch-original-text*="🧡"]):not([data-ch-original-text*="🍊"]):not([data-ch-original-text*="🦊"]):not([data-ch-original-text*="🟡"]):not([data-ch-original-text*="🟨"]):not([data-ch-original-text*="💛"]):not([data-ch-original-text*="⭐"]):not([data-ch-original-text*="🍌"]):not([data-ch-original-text*="🟢"]):not([data-ch-original-text*="🟩"]):not([data-ch-original-text*="💚"]):not([data-ch-original-text*="🍀"]):not([data-ch-original-text*="🍏"]):not([data-ch-original-text*="🔵"]):not([data-ch-original-text*="🟦"]):not([data-ch-original-text*="💙"]):not([data-ch-original-text*="💧"]):not([data-ch-original-text*="📘"]):not([data-ch-original-text*="🟣"]):not([data-ch-original-text*="🟪"]):not([data-ch-original-text*="💜"]):not([data-ch-original-text*="🍇"]):not([data-ch-original-text*="😈"]):not([data-ch-original-text*="🩵"]):not([data-ch-original-text*="🧊"]):not([data-ch-original-text*="❄️"]):not([data-ch-original-text*="🐬"]):not([data-ch-original-text*="🩷"]):not([data-ch-original-text*="🌸"]):not([data-ch-original-text*="👛"]):not([data-ch-original-text*="🐙"]):not([data-ch-original-text*="🌫️"]):not([data-ch-original-text*="🪨"]):not([data-ch-original-text*="🩶"]):not([data-ch-original-text*="🐨"]):not([data-ch-original-text*="⬛"]):not([data-ch-original-text*="🕶️"]):not([data-ch-original-text*="🖤"]):not([data-ch-original-text*="🐈‍⬛"]):not([data-highlight]):not([data-color]),
.cloze-highlight-red mark:is(.ch-reading-highlight-red, [data-highlight="red"], [data-color="red"], .hltr-red),
.cloze-highlight-orange mark:is(.ch-reading-highlight-orange, [data-highlight="orange"], [data-color="orange"], .hltr-orange),
.cloze-highlight-yellow mark:is(.ch-reading-highlight-yellow, [data-highlight="yellow"], [data-color="yellow"], .hltr-yellow),
.cloze-highlight-green mark:is(.ch-reading-highlight-green, [data-highlight="green"], [data-color="green"], .hltr-green),
.cloze-highlight-blue mark:is(.ch-reading-highlight-blue, [data-highlight="blue"], [data-color="blue"], .hltr-blue),
.cloze-highlight-purple mark:is(.ch-reading-highlight-purple, [data-highlight="purple"], [data-color="purple"], .hltr-purple) {
  -webkit-text-fill-color: transparent !important;
  transition: -webkit-text-fill-color 0.6s ease-in-out;
}

:is(.cloze, .cloze-highlight) mark:hover,
.cloze-highlight-default mark:not([class*="ch-reading-highlight-"]):not([class*="hltr-"]):not([data-highlight]):not([data-color]):hover,
.cloze-highlight-default mark[data-highlight="default"]:hover,
.cloze-highlight-default mark[data-color="default"]:hover,
.cloze-highlight-default mark:is(.ch-reading-highlight-red, .ch-reading-highlight-orange, .ch-reading-highlight-yellow, .ch-reading-highlight-green, .ch-reading-highlight-blue, .ch-reading-highlight-purple, .ch-reading-highlight-cyan, .ch-reading-highlight-magenta, .ch-reading-highlight-gray, .ch-reading-highlight-black):not([data-ch-original-text*="🔴"]):not([data-ch-original-text*="🟥"]):not([data-ch-original-text*="❤️"]):not([data-ch-original-text*="🍓"]):not([data-ch-original-text*="🍎"]):not([data-ch-original-text*="🟠"]):not([data-ch-original-text*="🟧"]):not([data-ch-original-text*="🧡"]):not([data-ch-original-text*="🍊"]):not([data-ch-original-text*="🦊"]):not([data-ch-original-text*="🟡"]):not([data-ch-original-text*="🟨"]):not([data-ch-original-text*="💛"]):not([data-ch-original-text*="⭐"]):not([data-ch-original-text*="🍌"]):not([data-ch-original-text*="🟢"]):not([data-ch-original-text*="🟩"]):not([data-ch-original-text*="💚"]):not([data-ch-original-text*="🍀"]):not([data-ch-original-text*="🍏"]):not([data-ch-original-text*="🔵"]):not([data-ch-original-text*="🟦"]):not([data-ch-original-text*="💙"]):not([data-ch-original-text*="💧"]):not([data-ch-original-text*="📘"]):not([data-ch-original-text*="🟣"]):not([data-ch-original-text*="🟪"]):not([data-ch-original-text*="💜"]):not([data-ch-original-text*="🍇"]):not([data-ch-original-text*="😈"]):not([data-ch-original-text*="🩵"]):not([data-ch-original-text*="🧊"]):not([data-ch-original-text*="❄️"]):not([data-ch-original-text*="🐬"]):not([data-ch-original-text*="🩷"]):not([data-ch-original-text*="🌸"]):not([data-ch-original-text*="👛"]):not([data-ch-original-text*="🐙"]):not([data-ch-original-text*="🌫️"]):not([data-ch-original-text*="🪨"]):not([data-ch-original-text*="🩶"]):not([data-ch-original-text*="🐨"]):not([data-ch-original-text*="⬛"]):not([data-ch-original-text*="🕶️"]):not([data-ch-original-text*="🖤"]):not([data-ch-original-text*="🐈‍⬛"]):not([data-highlight]):not([data-color]):hover,
.cloze-highlight-red mark:is(.ch-reading-highlight-red, [data-highlight="red"], [data-color="red"], .hltr-red):hover,
.cloze-highlight-orange mark:is(.ch-reading-highlight-orange, [data-highlight="orange"], [data-color="orange"], .hltr-orange):hover,
.cloze-highlight-yellow mark:is(.ch-reading-highlight-yellow, [data-highlight="yellow"], [data-color="yellow"], .hltr-yellow):hover,
.cloze-highlight-green mark:is(.ch-reading-highlight-green, [data-highlight="green"], [data-color="green"], .hltr-green):hover,
.cloze-highlight-blue mark:is(.ch-reading-highlight-blue, [data-highlight="blue"], [data-color="blue"], .hltr-blue):hover,
.cloze-highlight-purple mark:is(.ch-reading-highlight-purple, [data-highlight="purple"], [data-color="purple"], .hltr-purple):hover {
  -webkit-text-fill-color: currentColor !important;
  cursor: pointer;
}

:is(.cloze, .cloze-highlight) mark:hover *,
.cloze-highlight-default mark:not([class*="ch-reading-highlight-"]):not([class*="hltr-"]):not([data-highlight]):not([data-color]):hover *,
.cloze-highlight-default mark[data-highlight="default"]:hover *,
.cloze-highlight-default mark[data-color="default"]:hover *,
.cloze-highlight-default mark:is(.ch-reading-highlight-red, .ch-reading-highlight-orange, .ch-reading-highlight-yellow, .ch-reading-highlight-green, .ch-reading-highlight-blue, .ch-reading-highlight-purple, .ch-reading-highlight-cyan, .ch-reading-highlight-magenta, .ch-reading-highlight-gray, .ch-reading-highlight-black):not([data-ch-original-text*="🔴"]):not([data-ch-original-text*="🟥"]):not([data-ch-original-text*="❤️"]):not([data-ch-original-text*="🍓"]):not([data-ch-original-text*="🍎"]):not([data-ch-original-text*="🟠"]):not([data-ch-original-text*="🟧"]):not([data-ch-original-text*="🧡"]):not([data-ch-original-text*="🍊"]):not([data-ch-original-text*="🦊"]):not([data-ch-original-text*="🟡"]):not([data-ch-original-text*="🟨"]):not([data-ch-original-text*="💛"]):not([data-ch-original-text*="⭐"]):not([data-ch-original-text*="🍌"]):not([data-ch-original-text*="🟢"]):not([data-ch-original-text*="🟩"]):not([data-ch-original-text*="💚"]):not([data-ch-original-text*="🍀"]):not([data-ch-original-text*="🍏"]):not([data-ch-original-text*="🔵"]):not([data-ch-original-text*="🟦"]):not([data-ch-original-text*="💙"]):not([data-ch-original-text*="💧"]):not([data-ch-original-text*="📘"]):not([data-ch-original-text*="🟣"]):not([data-ch-original-text*="🟪"]):not([data-ch-original-text*="💜"]):not([data-ch-original-text*="🍇"]):not([data-ch-original-text*="😈"]):not([data-ch-original-text*="🩵"]):not([data-ch-original-text*="🧊"]):not([data-ch-original-text*="❄️"]):not([data-ch-original-text*="🐬"]):not([data-ch-original-text*="🩷"]):not([data-ch-original-text*="🌸"]):not([data-ch-original-text*="👛"]):not([data-ch-original-text*="🐙"]):not([data-ch-original-text*="🌫️"]):not([data-ch-original-text*="🪨"]):not([data-ch-original-text*="🩶"]):not([data-ch-original-text*="🐨"]):not([data-ch-original-text*="⬛"]):not([data-ch-original-text*="🕶️"]):not([data-ch-original-text*="🖤"]):not([data-ch-original-text*="🐈‍⬛"]):not([data-highlight]):not([data-color]):hover *,
.cloze-highlight-red mark:is(.ch-reading-highlight-red, [data-highlight="red"], [data-color="red"], .hltr-red):hover *,
.cloze-highlight-orange mark:is(.ch-reading-highlight-orange, [data-highlight="orange"], [data-color="orange"], .hltr-orange):hover *,
.cloze-highlight-yellow mark:is(.ch-reading-highlight-yellow, [data-highlight="yellow"], [data-color="yellow"], .hltr-yellow):hover *,
.cloze-highlight-green mark:is(.ch-reading-highlight-green, [data-highlight="green"], [data-color="green"], .hltr-green):hover *,
.cloze-highlight-blue mark:is(.ch-reading-highlight-blue, [data-highlight="blue"], [data-color="blue"], .hltr-blue):hover *,
.cloze-highlight-purple mark:is(.ch-reading-highlight-purple, [data-highlight="purple"], [data-color="purple"], .hltr-purple):hover * {
  color: inherit !important;
  -webkit-text-fill-color: inherit !important;
}
```

> 📎获取完整代码
>
> 1.以上即为完整代码，可直接复制使用。
> 2.关注微信公众号：Obsidianist，回复关键词：完形填空，后台即会自动回复完整代码文件下载地址，下载后放入库根目录 `.obsidian/snippets` 文件夹，在「外观」设置中启用对应片段即可。
