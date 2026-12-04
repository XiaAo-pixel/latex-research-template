# 研究方案 LaTeX 模板

适用于中文研究方案、开题报告和方法说明。复制 `main.tex` 与 `researchdesign.sty` 到同一目录，修改 `main.tex` 顶部的标题、作者、页眉和日期，再替换正文。内置的三页示例依次展示研究问题、实验方法和验证设计。

[![研究方案模板首页，左起为青绿、墨蓝、赭棕三种配色](assets/template-preview.png)](配色预览.pdf "点击查看高清 PDF")

## 选择配色

在 `main.tex` 顶部修改下面这一行中的选项。三套配色均取自原稿，标题、页眉右侧、链接和提示框随主题切换。

```latex
\usepackage[teal]{researchdesign}
```

| 选项 | 配色 | 强调色 | 提示框底色 |
| --- | --- | --- | --- |
| `teal` | 青绿（默认） | `#176A66` | `#E8F4F0` |
| `blue` | 墨蓝 | `#2D5381` | `#EAF1F9` |
| `terracotta` | 赭棕 | `#934927` | `#F9EFE8` |

三套配色共用正文色 `#202A32`、辅助文字色 `#4B5C68` 和页眉线色 `#B9C6CB`。打开 `配色预览.pdf` 可并排查看同一页的三种效果。`main.pdf` 提供默认配色的全文示例。

## 编译

使用含 `ctex` 和 Fandol 字体的 TeX Live 或 MiKTeX，选择 XeLaTeX。在模板目录执行两遍以生成书签和页标签。

```sh
xelatex main.tex
xelatex main.tex
```

## 字体与版式

文档类采用 `ctexart` 和 `fontset=fandol`。中文正文使用 Fandol 宋体，标题和页眉使用 Fandol 黑体。西文使用 Latin Modern，数学保留原稿的 Computer Modern 字形。A4 纵向，左右边距 21 mm，上边距 24 mm，下边距 21 mm。正文 10.6 pt、行距 16.1 pt，页主标题 22 pt，小节标题 13 pt。

## 常用写法

| 命令 | 用途 |
| --- | --- |
| `\pagehead{书签标识}{页上分类}{页标题}` | 创建页主标题和 PDF 书签。每个标识保持唯一，在新页前使用 `\newpage`。 |
| `\topic{标题}` | 带主题色的小节标题。 |
| `\begin{grid}{@{}L{30mm}Y@{}} … \end{grid}` | 原稿的三线表布局。使用 `\toprule`、`\midrule`、`\bottomrule` 绘制横线。 |
| `\strip{短标题}{说明文字}` | 使用当前配色的提示框。 |
| `\key{重点}`、`\code{field_name}`、`\refs{来源说明}` | 分别用于强调、代码或字段名称、资料说明。 |

本地归档另附 `原始示例源码.zip`，可对照最初的 A、D、E 三份独立源码。
