---
title: Localizations
description: Translate source, image processor, and manga metadata and provide chapter groups in different languages.
sidebar:
  order: 8
---

Use `localizations` to translate metadata in JavaScript plugins, Mankai Compatible servers, remote image processors, Core ML models, and MMA archives. Use a chapter group's `language` to identify the language of its pages.

## Language matching

Mankai tries the exact language tag, then removes the last subtag until it finds an entry. For example, it tries `zh-Hant-TW`, then `zh-Hant`, then `zh`. Keys are case-sensitive and use hyphens. `zh-TW` does not match `zh-Hant`. In the first matching entry, omitted or `null` fields use the base metadata. If no entry matches, all base values are used.

## Built-in localization keys

Prefix a display string with `l10n:` to resolve it through Mankai's built-in localization table (for example, `l10n:genre`, `l10n:status`, `l10n:sortBy`, or `l10n:action`). Strings without the `l10n:` prefix are displayed as written.

Mankai resolves `l10n:` strings on:

- Source metadata: `name`, `description`, and `authors`
- Filter labels: `name`, `description`, and `choices.names` (including localized overrides)
- Configuration labels: `name`, `description`, `group.footer`, `text.placeholder`, `list.placeholder`, and `choices.names` (including localized overrides)
- Manga, detailed manga, chapters, and chapter groups: `title`, `description`, `authors`, `genres`, `remarks`, chapter `title`, and chapter group `title`

<span id="source-localizations"></span>

## Source metadata localizations

Add `localizations` to the plugin manifest or the server information response from `GET /`. Each language entry can override the fields in `PluginLocalization`. Source metadata follows the app language, independently of a book's language selection.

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

JavaScript plugins and Mankai Compatible sources can translate labels in [each filter](#filter-localizations). JavaScript plugins and remote image processors can translate labels in [each configuration entry](#configuration-localizations). Mankai Compatible sources use the app’s built-in sign-in fields.

## Remote image processor localizations

Add `localizations` to the remote image processor’s `GET /` response. Mankai uses the app language to select a metadata entry.

```ts
interface RemoteLocalization {
  name?: string
  description?: string
  authors?: string[]
  repository?: string
}
```

## Core ML model localizations

Add `localizations` to a Core ML model's metadata JSON. Mankai uses the app language to select a metadata entry.

```ts
interface CoreMLModelLocalization {
  name?: string
  description?: string
}
```

## Filter localizations

For a JavaScript plugin or Mankai Compatible source, add `localizations` to each filter entry in `listFilters` or `searchFilters` that you want to translate. Its keys are language tags and follow the [language matching rules](#language-matching).

Use `choices` to map original `choices.values` to translated labels for `select`, `multiSelect`, and `sort` filters. An option without a translation uses its base display label, or its original value if no display label was set. Mankai keeps the original filter keys and option values in `FilterValue[]`.

```ts
interface FilterLocalization {
  name?: string
  description?: string
  choices?: Record<string, string>
}
```

## Configuration localizations

For a JavaScript plugin or remote image processor, add `localizations` to each configuration entry you want to translate. Its keys are language tags and follow the [language matching rules](#language-matching). Nested controls, groups, and pages can each define their own translations.

Use `placeholder` for `text`, `password`, and `editableList` controls, and `footer` for a group's footer. Use `choices` to map original `choices.values` to translated labels for `select` and `multiSelect`. An option without a translation uses its base display label, or its original value if no display label was set. Mankai keeps the original keys and values in `getConfigs()` and `/process` requests.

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

## Manga and chapter localizations

Manga, detailed manga, chapters, and chapter groups accept optional `localizations` maps that follow the [language matching rules](#language-matching). A manga ID remains the same across languages. `MangaLocalization` overrides lightweight metadata, while `DetailedMangaLocalization` adds the detailed fields shown below. Chapters and groups can override only `title`.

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

Books default to **Auto**, which uses the app language. The language menu on book details can select a specific language or **Default Language**, which uses base fields without applying a localization. Arrays that are supplied replace the base arrays, including empty arrays. A localized `latestChapter` must be a chapter object with its own `id`.

For example, set `genres` to `[]` to clear the genres for a language.

## Chapter groups

Keep all chapter groups in the top-level `chapters` array. Set a group's `language` to identify the language of its page content. Mankai shows groups for the first matching exact or broader tag. If none match, it shows only groups with no `language`. **Default Language** also selects those untagged groups. **Show All** on book details reveals every group.

Use `localizations` to translate a group or chapter title without changing its content or ID. For different page content, supply separate chapters with distinct IDs and place them in the appropriate language groups.

## MMA archives

In `metadata.json`, use `DetailedMangaLocalization` for manga metadata and `ChapterLocalization` for chapter and group titles. Omit `meta` from archive localizations.

Localized `cover` values must be archive-relative paths and follow the same validation rules as the base cover. Every localized `latestChapter` needs an `id` matching a chapter anywhere in the archive. Chapter IDs must remain unique across all groups and languages. Each chapter still requires its own nonempty `images` array.

See [MMA format](/api/mma-format/) for the archive structure and image path rules.
