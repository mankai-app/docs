---
title: 本地化
description: 翻译来源、图片处理器和漫画的元数据，并提供不同语言的章节组。
sidebar:
  order: 8
---

JavaScript 插件、Mankai 兼容服务器、远程图片处理器、Core ML 模型和 MMA 归档可通过 `localizations` 翻译元数据。使用章节组的 `language` 标记页面内容的语言。

<span id="language-matching"></span>

## 语言匹配

Mankai 先尝试完整语言标签，再逐步移除最后一个子标签，例如 `zh-Hant-TW` → `zh-Hant` → `zh`。键区分大小写，并使用连字符。`zh-TW` 不会匹配 `zh-Hant`。在首个匹配的条目中，省略或为 `null` 的字段使用基础元数据，不会从其他语言条目补齐。没有匹配条目时使用全部基础值。

<span id="built-in-localization-keys"></span>

## 内置本地化键

在显示字符串前加上 `l10n:` 前缀，即可通过 Mankai 内置本地化表解析文本（例如 `l10n:genre`、`l10n:status`、`l10n:sortBy` 或 `l10n:action`）。不带 `l10n:` 前缀的字符串会原样显示。

Mankai 会在以下位置解析 `l10n:` 字符串：

- 来源元数据：`name`、`description` 和 `authors`
- 筛选器标签：`name`、`description` 和 `choices.names`（包含本地化覆盖项）
- 配置标签：`name`、`description`、`group.footer`、`text.placeholder`、`list.placeholder` 和 `choices.names`（包含本地化覆盖项）
- 漫画、漫画详情、章节与章节组：`title`、`description`、`authors`、`genres`、`remarks`、章节 `title` 以及章节组 `title`

<span id="source-localizations"></span>

## 来源元数据本地化

在插件清单或 `GET /` 的服务器信息响应中添加 `localizations`。各语言条目可覆盖 `PluginLocalization` 中的字段。来源元数据跟随应用语言，与单本书籍的语言选择无关。

```ts
interface PluginLocalization {
  name?: string
  description?: string
  authors?: string[]
  repository?: string
  icon?: string
  homePage?: string
}
```

JavaScript 插件和 Mankai 兼容来源可在[各筛选器](#filter-localizations)中翻译标签。JavaScript 插件和远程图片处理器可在[各配置项](#configuration-localizations)中翻译标签。Mankai 兼容来源使用应用内置的登录字段。

<span id="remote-image-processor-localizations"></span>

## 远程图片处理器本地化

在远程图片处理器的 `GET /` 响应中添加 `localizations`。Mankai 根据应用语言选择元数据条目。

```ts
interface RemoteLocalization {
  name?: string
  description?: string
  authors?: string[]
  repository?: string
}
```

<span id="core-ml-model-localizations"></span>

## Core ML 模型本地化

在 Core ML 模型的元数据 JSON 中添加 `localizations`。Mankai 根据应用语言选择元数据条目。

```ts
interface CoreMLModelLocalization {
  name?: string
  description?: string
}
```

<span id="filter-localizations"></span>

## 筛选器本地化

在 JavaScript 插件或 Mankai 兼容来源中，为 `listFilters` 或 `searchFilters` 里需要翻译的筛选器添加 `localizations`。其键为语言标签，遵循[语言匹配规则](#language-matching)。

对于 `select`、`multiSelect` 和 `sort` 筛选器，在 `choices` 中以 `choices.values` 的原始值为键，填写翻译后的标签。某个选项缺少翻译时，使用其基础显示标签。若未设置显示标签，则显示原始值。`FilterValue[]` 会保留原始筛选器键和选项值。

```ts
interface FilterLocalization {
  name?: string
  description?: string
  choices?: Record<string, string>
}
```

<span id="configuration-localizations"></span>

## 配置本地化

在 JavaScript 插件或远程图片处理器中，为需要翻译的配置项添加 `localizations`。其键为语言标签，遵循[语言匹配规则](#language-matching)。嵌套的控件、组和页面可以分别定义翻译。

通过 `placeholder` 翻译 `text`、`password` 和 `editableList` 控件的占位文本，通过 `footer` 翻译组的脚注。对于 `select` 和 `multiSelect`，在 `choices` 中以 `choices.values` 的原始值为键，填写翻译后的标签。某个选项缺少翻译时，使用其基础显示标签。若未设置显示标签，则显示原始值。`getConfigs()` 和 `/process` 请求会使用原始键和值。

```ts
interface ConfigLocalization {
  name?: string
  description?: string
  placeholder?: string
  footer?: string
  choices?: Record<string, string>
}
```

<span id="manga-localizations"></span>

## 漫画与章节本地化

漫画、漫画详情、章节和章节组都可以提供可选的 `localizations` 映射，遵循[语言匹配规则](#language-matching)。漫画 ID 在所有语言中保持不变。`MangaLocalization` 覆盖简要元数据，`DetailedMangaLocalization` 还可覆盖下方列出的详情字段。章节和章节组只能覆盖 `title`。

```ts
interface ChapterLocalization {
  title?: string
}

interface MangaLocalization {
  title?: string
  cover?: string
  status?: Status
  latestChapter?: Chapter
  authors?: string[]
  meta?: string
}

interface DetailedMangaLocalization extends MangaLocalization {
  readingDirection?: ReadingDirection
  description?: string
  externalLink?: string
  updatedAt?: number // Unix timestamp in milliseconds
  genres?: string[]
  remarks?: string
}
```

书籍默认选择**自动**，使用应用语言。书籍详情的语言菜单可以选择特定语言，或选择**默认语言**以使用基础字段，不应用本地化覆盖。显式提供的数组会替换基础数组，空数组也会生效。本地化的 `latestChapter` 必须是包含自身 `id` 的章节对象。

例如，将 `genres` 设为 `[]` 可清空该语言的漫画类型。

<span id="chapter-groups"></span>

## 章节组

所有章节组都放在顶层 `chapters` 数组中。章节组的 `language` 表示页面内容的语言。Mankai 显示首个匹配的完整或更宽泛语言标签对应的章节组。没有匹配时，只显示未设置 `language` 的章节组，**默认语言**也选择这些无标签章节组。书籍详情中的**显示全部**可显示所有组。

使用 `localizations` 翻译章节组或章节标题，不会改变内容或 ID。页面内容不同时，应使用不同 ID 的章节，并放入对应语言的章节组。

<span id="mma-archives"></span>

## MMA 归档

在 `metadata.json` 中，漫画元数据使用 `DetailedMangaLocalization`，章节和章节组标题使用 `ChapterLocalization`。归档的本地化条目应省略 `meta`。

本地化的 `cover` 必须是归档内相对路径，遵循与基础封面相同的校验规则。每个本地化的 `latestChapter` 都需要一个与归档内现有章节匹配的 `id`。章节 ID 必须在所有组和语言中保持唯一，每章仍须提供非空的 `images` 数组。

归档结构和图片路径规则请参阅[MMA 格式](/zh-cn/api/mma-format/)。
