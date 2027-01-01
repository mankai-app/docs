---
title: JavaScript plugins
description: The JSON manifest, callback contracts, authentication, runtime helpers, configuration, and cooldown reference for JavaScript sources.
sidebar:
  order: 2
---

This specification describes the JSON format and JavaScript API for plugins that provide manga from an online source to [Mankai](https://github.com/mankai-app/mankai).

JavaScript plugins are read-only sources. Mankai loads the manifest from a URL or from pasted JSON.

Use the [mankai-app/plugin](https://github.com/mankai-app/plugin) template as a starting point for a JavaScript source plugin.

:::caution[Trusted plugins]

Install only plugins you trust: a plugin can make network requests and execute arbitrary JavaScript in the app's plugin runtime.

:::

## Manifest

The manifest is a JSON object. The decoder requires only the `id` field. You must also supply callback scripts for the operations your plugin supports.

For validation and autocomplete in JSON editors, set `"$schema": "https://mankai.app/js-plugin.schema.json"` at the top level of the manifest.

```ts
type ScriptName =
  | 'isOnline'
  | 'loginBasic'
  | 'loginWeb'
  | 'loginOAuth'
  | 'isLoggedIn'
  | 'logout'
  | 'getSuggestion'
  | 'search'
  | 'getList'
  | 'getMangas'
  | 'getMangaUpdates'
  | 'getDetailedManga'
  | 'getChapter'
  | 'getImage'

type PluginCapability =
  | 'onlineCheck'
  | 'suggestions'
  | 'list'
  | 'search'
  | 'mangaDetails'
  | 'batchMangas'
  | 'mangaUpdates'
  | 'chapter'
  | 'image'

interface JsPluginManifest {
  id: string
  name?: string
  version?: string
  description?: string
  authors?: string[]
  repository?: string
  icon?: string
  homePage?: string
  updatesUrl?: string
  listFilters?: Filter[]
  searchFilters?: Filter[]
  scripts?: Partial<Record<ScriptName, string>>
  authentication?: Authentication
  configs?: Config[]
  getImageHeaders?: Record<string, string>
  cooldown?: Cooldown
  capabilities?: PluginCapability[]
  localizations?: Record<string, PluginLocalization>
}
```

<span id="source-localizations"></span>

<span id="source-metadata-localizations"></span>

### Metadata fields

| Field             | Type                                 | Description                                                                                                                        |
| :---------------- | :----------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------- |
| `id`              | `string`                             | Stable, globally unique plugin identifier. It is also used to scope persistent storage.                                            |
| `name`            | `string`                             | Display name. Defaults to the ID when omitted.                                                                                     |
| `version`         | `string`                             | Plugin version shown in the app and compared for updates.                                                                          |
| `description`     | `string`                             | Short description displayed in source settings.                                                                                    |
| `authors`         | `string[]`                           | Plugin authors. Defaults to `[]`.                                                                                                  |
| `repository`      | `string`                             | Source-code or project URL.                                                                                                        |
| `icon`            | `string`                             | HTTP(S) URL of a custom source icon.                                                                                               |
| `homePage`        | `string`                             | HTTP(S) URL of the source website. Preferred over `repository` for the website link.                                               |
| `updatesUrl`      | `string`                             | URL of a manifest to check for updates.                                                                                            |
| `listFilters`     | `Filter[]`                           | Filters offered for `getList`. Defaults to `[]`. See [Filters](#filters).                                                          |
| `searchFilters`   | `Filter[]`                           | Filters offered for `search`. Defaults to `[]`. See [Filters](#filters).                                                           |
| `scripts`         | `Record<string, string>`             | JavaScript source keyed by the script names below. Unknown keys are ignored.                                                       |
| `authentication`  | `Authentication`                     | Optional sign-in method. See [Authentication](#authentication).                                                                    |
| `configs`         | `Config[]`                           | User-configurable values exposed to the scripts. Defaults to `[]`.                                                                 |
| `getImageHeaders` | `Record<string, string>`             | If present, Mankai downloads images with these headers and skips `getImage`.                                                       |
| `cooldown`        | `Cooldown`                           | Optional request throttling and image concurrency limits.                                                                          |
| `capabilities`    | `PluginCapability[]`                 | Operations supported by the plugin.                                                                                                |
| `localizations`   | `Record<string, PluginLocalization>` | Optional source metadata overrides by language tag. See [Source metadata localizations](/api/localizations/#source-localizations). |

### Script format

Each script value is a string containing a self-contained ECMAScript module that default-exports a function. The function can be synchronous or asynchronous. Mankai awaits its result.

```js
export default async function isOnline() {
  const response = await fetch('https://example.com/')
  return response.ok
}
```

Bundle local dependencies into each callback module before putting it in the manifest.

Module-level variables can retain values between calls to the same callback. Use [persistent storage](#persistent-storage) for data shared across callbacks or needed after an app restart.

:::caution[Callback errors]

Mankai reports missing scripts, module load errors, and invalid default exports when it calls the affected callback. Provide the callbacks for every capability your plugin advertises. You can use `getImageHeaders` instead of `getImage`.

:::

## Authentication

Set `authentication` in the manifest to show sign-in controls in Mankai. Omit it for sources without sign-in.

```ts
type Authentication =
  | { method: 'basic'; useEmail?: boolean }
  | { method: 'web'; url: string }
  | {
      method: 'oauth'
      url: string
      callbackScheme: string
      pkce: boolean
      tokenUrl?: string
    }
```

For `basic`, Mankai shows a username and password form. Set `useEmail: true` to label the first field **Email**. For `web`, provide an absolute HTTP(S) URL for the sign-in page.

For `oauth`, use absolute HTTP(S) URLs for `url` and for `tokenUrl` when it is required. See [OAuth settings](/api/http-api/#oauth).

Provide the login script for the selected method and both session scripts. Each script uses the same [export format](#script-format) as the other callbacks.

| Script                                 | Contract                                                                                                                                                                           |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `loginBasic(identifier, password)`     | Called with two strings. Perform the source's sign-in request, save the session state, and return `true` on success or `false` if the credentials are rejected.                    |
| `loginWeb(cookies)`                    | Receives an array of cookies from the in-app browser. Return `true` after identifying and saving a valid session to close the browser. Return `false` to keep waiting for sign-in. |
| `loginOAuth(callbackUrl, accessToken)` | Receives the callback URL and access token. Save the session and return `true` on success or `false` on failure.                                                                   |
| `isLoggedIn()`                         | Return a boolean indicating whether the source has an active session. Mankai uses it to show the authentication status.                                                            |
| `logout()`                             | Clear the source session. Mankai checks that `isLoggedIn()` returns `false` afterward.                                                                                             |

Mankai checks the browser cookies as they change. The array may initially be empty. It includes unexpired cookies whose domains match the sign-in URL or the manifest's base `homePage`, subject to HTTPS for secure cookies.

```ts
interface LoginCookie {
  name: string
  value: string
  domain: string
  path: string
  secure: boolean
  httpOnly: boolean
  expires?: number // Unix timestamp in seconds
}
```

The plugin manages session storage, expiry, and request headers. Use [persistent storage](#persistent-storage) to share session state across callbacks. Supply any required credentials in your `fetch` calls and in the [`getImage` callback](#getimageurl) for protected images. Omit static `getImageHeaders` if image headers depend on the user's session so Mankai calls `getImage`.

## Callback scripts

:::note[Default capabilities]

When `capabilities` is omitted, Mankai enables `onlineCheck`, `suggestions`, `list`, `search`, `mangaDetails`, `batchMangas`, `chapter`, and `image`. Include `mangaUpdates` explicitly alongside the operations you implement if your plugin provides `getMangaUpdates`.

:::

:::note[Update checks]

Plugins with either `batchMangas` or `mangaUpdates` can participate in library update checks. Include `mangaUpdates` when the plugin should control which manga are marked as updated through the dedicated `getMangaUpdates` callback. Exclude `mangaUpdates` to use Mankai's default behavior, which calls `getMangas`, refreshes the returned metadata, and compares the returned latest chapters. The default behavior requires `batchMangas`.

:::

The keys and function signatures are:

| Key                | Function signature             | Return value                                                                 |
| :----------------- | :----------------------------- | :--------------------------------------------------------------------------- |
| `isOnline`         | `isOnline()`                   | `boolean`                                                                    |
| `getSuggestion`    | `getSuggestion(query)`         | `string[]`                                                                   |
| `search`           | `search(query, page, filters)` | `Manga[]`                                                                    |
| `getList`          | `getList(page, filters)`       | `Manga[]`                                                                    |
| `getMangas`        | `getMangas(ids)`               | `Manga[]`                                                                    |
| `getMangaUpdates`  | `getMangaUpdates(mangas)`      | `MangaUpdateResponse[]` update flags, metadata patches, and progress updates |
| `getDetailedManga` | `getDetailedManga(id)`         | `DetailedManga`                                                              |
| `getChapter`       | `getChapter(manga, chapter)`   | `ChapterImage[]`                                                             |
| `getImage`         | `getImage(url)`                | Base64 image data, or an image proxy request object                          |

Details for each argument and result follow.

### `isOnline()`

Return `true` when the source is reachable and usable. Otherwise, return `false`. Throwing or returning a non-boolean result is treated as a failed plugin call.

### `getSuggestion(query)`

Return an array of strings suitable for search suggestions. The manifest key is singular: `getSuggestion`.

```js
export default async function getSuggestion(query) {
  const response = await fetch(
    `https://example.com/suggestions?q=${encodeURIComponent(query)}`,
  )
  if (!response.ok) return []
  return await response.json()
}
```

### `search(query, page, filters)`

Search for manga matching `query`. `page` is a 1-based page number. `filters` is a `FilterValue[]` array matching `searchFilters` (or `[]` when no filters are active). See [Filters](#filters) for the value shapes. Return an array of lightweight `Manga` objects.

### `getList(page, filters)`

Return a paginated list from the source. `page` is a 1-based page number, and `filters` is a `FilterValue[]` array matching `listFilters` (or `[]` when no filters are active). Return an array of lightweight `Manga` objects.

### `getMangas(ids)`

Return an array of lightweight manga objects for the requested string IDs. The result may contain fewer entries if the source no longer has some IDs.

### `getMangaUpdates(mangas)`

Each request entry contains a manga ID, the latest chapter currently known by Mankai, and optional local reading `progress` (`chapterId`, optional `chapterTitle`, 0-based `chapterIndex`, and `chapterCount`) when the manga has saved progress. This callback lets the plugin control update behavior. Exclude the `mangaUpdates` capability when the plugin should use Mankai's default batch comparison instead.

```ts
interface MangaUpdateProgressRequest {
  chapterId: string
  chapterTitle?: string
  chapterIndex: number
  chapterCount: number
}

interface MangaUpdateRequest {
  id: string
  latestChapter: Chapter
  progress?: MangaUpdateProgressRequest
}
```

Return a `MangaUpdateResponse[]`. Every result must include `id` and `updates`. The `updates` flag alone controls whether Mankai marks the saved manga as updated. Include `manga` to refresh metadata, including when `updates` is `false`, or omit it to leave the existing snapshot unchanged. Include `progress` to update `chapterIndex` or `chapterCount` on an existing local reading progress entry.

:::note[Partial updates]

When `manga` is provided, include its `id`. All other properties on `manga` are patches. Mankai applies only non-null properties to its existing local manga snapshot, leaving omitted and `null` properties unchanged. `manga.latestChapter` advances the saved update-check baseline only when `updates` is `true`. For `progress`, Mankai applies non-null, non-negative `chapterIndex` and `chapterCount` values only when the manga already has saved reading progress. Omitted, `null`, or negative values leave the existing value unchanged. Results omitted from the response are left unchanged.

:::

```ts
interface MangaUpdateProgressResponse {
  chapterIndex?: number
  chapterCount?: number
}

interface MangaUpdateResponse {
  id: string
  updates: boolean
  manga?: Manga
  progress?: MangaUpdateProgressResponse
}
```

```js
export default async function getMangaUpdates(mangas) {
  const response = await fetch('https://example.com/manga/updates', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(mangas),
  })
  if (!response.ok) return []
  return await response.json()
}
```

For example, a plugin can return `{ id: "completed-series", updates: false, manga: { id: "completed-series", status: 2 } }` to refresh the status without showing an unread update, or include `progress: { chapterCount: 24 }` to update the chapter count on existing reading progress.

### `getDetailedManga(id)`

Return a complete `DetailedManga` object with JSON-compatible values.

### `getChapter(manga, chapter)`

Return the page images in reading order as `ChapterImage[]`. The `manga` argument is the full object returned by `getDetailedManga`, and `chapter` is the selected chapter object. Use absolute URLs. Mankai passes the `url` string to `getImage(url)` when calling that script.

```ts
interface ChapterImage {
  url: string
  id?: string
  meta?: string
}
```

Mankai uses a stable, source-unique `id` to identify and cache an image. When `id` is omitted, Mankai uses `url`.

This example wraps an upstream list of image URLs.

```js
export default async function getChapter(manga, chapter) {
  const response = await fetch(
    `https://example.com/books/${encodeURIComponent(manga.id)}/chapters/${encodeURIComponent(chapter.id)}/pages`,
  )
  if (!response.ok) return []
  const urls = await response.json()
  return urls.map((url) => ({ url }))
}
```

### `getImage(url)`

When `getImageHeaders` is not present, Mankai calls this script for covers and chapter pages. It accepts either of these results:

1. A base64-encoded string containing the raw image bytes. Do not include a `data:image/...;base64,` prefix.
2. An object with the URL and headers Mankai should use to download the image.

   ```ts
   interface ImageProxyRequest {
     url: string
     headers: Record<string, string>
   }
   ```

For example:

```js
export default async function getImage(url) {
  return {
    url,
    headers: {
      Referer: 'https://example.com/',
      'User-Agent': 'Mozilla/5.0',
    },
  }
}
```

If the manifest contains `getImageHeaders`, Mankai uses those headers to download every image.

```json
{
  "getImageHeaders": {
    "Referer": "https://example.com/",
    "User-Agent": "Mozilla/5.0"
  }
}
```

:::note[Image request precedence]

This mode takes precedence over the `getImage` script. The headers apply to covers and chapter pages alike.

:::

## Data types

The following shapes are accepted by the callback results. Optional properties may be omitted.

```ts
interface Chapter {
  id: string
  title?: string
  locked?: boolean
  localizations?: Record<string, ChapterLocalization>
}

interface Manga {
  id: string
  title?: string
  cover?: string
  status?: Status
  latestChapter?: Chapter
  authors?: string[]
  meta?: string
  localizations?: Record<string, MangaLocalization>
}

interface ChapterGroup {
  id?: string
  title: string
  chapters: Chapter[]
  language?: string
  localizations?: Record<string, ChapterLocalization>
}

interface DetailedManga {
  id: string
  title?: string
  cover?: string
  status?: Status
  readingDirection?: ReadingDirection
  latestChapter?: Chapter
  description?: string
  externalLink?: string
  updatedAt?: number // Unix timestamp in milliseconds
  authors?: string[]
  genres?: string[]
  chapters?: ChapterGroup[]
  remarks?: string
  editable?: boolean
  meta?: string
  localizations?: Record<string, DetailedMangaLocalization>
}
```

:::note[Omitted fields]

`authors`, `genres`, and `chapters` default to empty arrays when omitted from a detailed manga.

:::

<span id="manga-localizations"></span>

<span id="manga-and-chapter-localizations"></span>

See [Manga and chapter localizations](/api/localizations/#manga-localizations) for the types and language selection rules. Language selection does not add an argument to the callbacks.

### Genres

When a manga's `genres` array includes any of these built-in values, Mankai displays their localized names. Any other string in `genres` is displayed as a custom genre label.

```text
action, romance, yuri, boysLove, otokonoko, schoolLife, adventure,
harem, speculativeFiction, war, suspense, fanFiction, comedy, magic, horror,
historical, sports, mature, mecha
```

### Statuses

| Name        | Value |
| :---------- | :---- |
| `unknown`   | `0`   |
| `onGoing`   | `1`   |
| `completed` | `2`   |

### Reading directions

| Name          | Value |
| :------------ | :---- |
| `leftToRight` | `1`   |
| `rightToLeft` | `2`   |
| `vertical`    | `3`   |

## Runtime helpers

These helpers are available in every callback module.

### `fetch(url, options)`

Mankai shares cookies between `fetch` and image downloads for the same plugin.

Use an absolute HTTP(S) URL. The helper supports these request options.

```ts
interface FetchOptions {
  method?: string // Defaults to "GET"
  headers?: Record<string, string> | Headers
  body?: string
}
```

The returned response has these properties and methods:

```ts
interface FetchResponse {
  ok: boolean
  status: number
  statusText: string
  url: string
  headers: FetchResponseHeaders
  text(): Promise<string>
  json(): Promise<any>
  blob(): Promise<Blob>
  arrayBuffer(): Promise<ArrayBuffer>
}

interface FetchResponseHeaders {
  get(name: string): string | undefined
  has(name: string): boolean
  entries(): [string, string][]
  keys(): string[]
  values(): string[]
}
```

:::note[Fetch errors]

Non-2xx responses resolve normally with `ok === false`. Check `ok` or `status` to handle them. Network failures and invalid URLs reject the promise. Use `arrayBuffer()` for binary responses.

:::

### `console.log(...values)`

Writes a message to Mankai’s JavaScript plugin log.

```js
console.log('searching', query)
```

### `s2t(text)` and `t2s(text)`

These asynchronous helpers convert Chinese text using OpenCC:

```js
const traditional = await s2t('简体转繁体')
const simplified = await t2s('繁體轉簡體')
```

`s2t` converts simplified Chinese to traditional Chinese, while `t2s` does the reverse.

### `getConfigs()`

Returns an array of current values keyed by control key, including controls nested in groups and pages. Groups and pages are layout entries. Call `getConfigs()` inside your callback to read current settings on every invocation.

```ts
interface ConfigValue {
  key: string
  value: unknown
}
```

Example:

```js
function configValue(key) {
  return getConfigs().find((config) => config.key === key)?.value
}

const username = configValue('username')
```

### Persistent storage

These helpers store string values in a key-value store scoped to the plugin's `id`:

```ts
getValue(key: string): Promise<string | null>;
setValue(key: string, value: string): Promise<void>;
removeValue(key: string): Promise<boolean>;
```

Use `await` with all three helpers. Values survive app restarts and plugin updates, and are removed when the plugin is deleted.

```js
const token = await getValue('token')
if (!token) {
  await setValue('token', 'new-token')
}
await removeValue('temporary-value')
```

## Filters

Use `listFilters` and `searchFilters` in the manifest to declare the filters Mankai shows for `getList` and `search`. Mankai passes the active filter values as a `FilterValue[]` array to the callback.

```ts
interface Filter {
  key: string
  name: string
  description?: string
  type:
    | 'number'
    | 'slider'
    | 'boolean'
    | 'select'
    | 'multiSelect'
    | 'range'
    | 'sort'
  defaultValue?: FilterValueType
  choices?: { values: string[]; names?: Record<string, string> }
  number?: { min?: number; max?: number; step?: number }
  sort?: { supportsDirection?: boolean }
  localizations?: Record<string, FilterLocalization>
}

interface FilterRangeValue {
  min?: number
  max?: number
}

interface FilterSortValue {
  value: string
  ascending?: boolean
}

type FilterValueType =
  number | boolean | string | string[] | FilterRangeValue | FilterSortValue

interface FilterValue {
  key: string
  value: FilterValueType
}
```

| Type          | Value              | Options                                                                                                                  |
| :------------ | :----------------- | :----------------------------------------------------------------------------------------------------------------------- |
| `number`      | Number             | `number` sets optional `min`, `max`, and positive `step`.                                                                |
| `slider`      | Number             | `number` sets optional `min`, `max`, and positive `step`. Defaults to a range of `0` to `100` and a step of `1`.         |
| `boolean`     | Boolean            | A toggle.                                                                                                                |
| `select`      | String             | One value from `choices.values`.                                                                                         |
| `multiSelect` | Array of strings   | Zero or more distinct values from `choices.values`, ordered to match `choices.values`.                                   |
| `range`       | `FilterRangeValue` | Open-ended or bounded numeric range (`min`, `max`). `number` sets optional `min`, `max`, and positive `step`.            |
| `sort`        | `FilterSortValue`  | One `value` from `choices.values`. Set `sort.supportsDirection: true` to allow choosing `ascending` (`true` or `false`). |

Every filter needs a nonblank `key` and a `name`. Use `choices.values` with nonempty unique strings for `select`, `multiSelect`, and `sort`, and use `choices.names` to map those values to display labels. Any `defaultValue` must match the filter type and declared options.

Mankai initializes active filters from each filter's `defaultValue` and omits unset filters without a `defaultValue` (including `false` booleans, empty `multiSelect` arrays, and empty ranges). Numbers and range bounds are clamped to `min` and `max` and snapped to `step`.

Add `localizations` to an individual filter to translate its labels and choice names. See [Filter localizations](/api/localizations/#filter-localizations).

## Configuration

Use `configs` to declare setting controls and their layout. Mankai initializes controls from `defaultValue`, saves changes made in source settings, and exposes the current values through `getConfigs()`. Controls without a `defaultValue` are omitted from `getConfigs()` until set.

```ts
interface Config {
  key: string
  name: string
  description?: string
  type:
    | 'text'
    | 'password'
    | 'number'
    | 'slider'
    | 'boolean'
    | 'select'
    | 'color'
    | 'multiSelect'
    | 'editableList'
    | 'group'
    | 'page'
  defaultValue?: unknown
  choices?: { values: string[]; names?: Record<string, string> }
  number?: { min?: number; max?: number; step?: number }
  color?: { supportsOpacity?: boolean }
  text?: {
    placeholder?: string
    capitalization?: 'none' | 'words' | 'sentences' | 'characters'
    autocorrectionDisabled?: boolean
    keyboardType?: number
    returnKeyType?: number
  }
  list?: { placeholder?: string; lineLimit?: number }
  group?: { footer?: string; items: Config[] }
  page?: { icon?: PageIcon; items: Config[] }
  visibility?: { requiresTrue?: string; requiresFalse?: string }
  localizations?: Record<string, ConfigLocalization>
}

type PageIcon =
  { system: { name: string; color: string } } | { remote: { url: string } }
```

### Controls

| Type               | Value            | Options                                                                                                                                                         |
| :----------------- | :--------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `text`, `password` | String           | `text` sets the placeholder, capitalization, autocorrection, and keyboard behavior.                                                                             |
| `number`, `slider` | Number           | `number` sets `min`, `max`, and `step`. Sliders default to a range of `0` to `1` and a step of `1`.                                                             |
| `boolean`          | Boolean          | A toggle.                                                                                                                                                       |
| `select`           | String           | One value from `choices.values`.                                                                                                                                |
| `multiSelect`      | Array of strings | Zero or more distinct values from `choices.values`.                                                                                                             |
| `editableList`     | Array of strings | `list.placeholder` labels the input for a new entry. `list.lineLimit` caps the number of entries, including in `defaultValue`.                                  |
| `color`            | String           | An sRGB hex color. The picker saves uppercase `#RRGGBB` by default or `#RRGGBBAA` when `color.supportsOpacity` is `true`. The leading `#` is optional on input. |

For `select` and `multiSelect`, supply a nonempty list of distinct strings in `choices.values`. Use `choices.names` to map those strings to display labels. Select defaults must use declared values. `list.lineLimit` must be a positive integer when supplied. `text.keyboardType` and `text.returnKeyType` take raw `UIKeyboardType` and `UIReturnKeyType` values from `0` to `12`.

### Layout and visibility

Every entry needs a nonblank `key` and a `name` string. Use unique keys across the configuration tree. A `group` can contain controls and pages. Use an empty `name` for a group with no heading, and `group.footer` for text below its items. A `page` needs a nonblank name and can contain only groups. Its optional icon can use an SF Symbol and hex background color, or an absolute HTTP(S) image URL without credentials, a query, or a fragment. Omit `defaultValue` for groups and pages.

Any entry can use `visibility.requiresTrue` or `visibility.requiresFalse` to refer to a boolean control by key. If both are set, use different keys and satisfy both conditions. Visibility affects the settings UI. Hidden controls keep their values.

Add `localizations` to an individual entry to translate its labels. See [Configuration localizations](/api/localizations/#configuration-localizations).

:::note[URL configuration overrides]

When a plugin is imported from a URL, matching query parameters override control defaults, including for nested controls. Values are trimmed. Booleans recognize `true` (case-insensitive) and `1` as true. Numbers and sliders parse finite numeric values and ignore unrecognized values. For `multiSelect` and `editableList`, pass a percent-encoded JSON string array. A nonempty value that fails array parsing becomes a single entry, and an empty value becomes `[]`. Text, passwords, single selections, and colors remain strings.

:::

## Cooldowns

Cooldown values are in milliseconds:

```ts
interface Cooldown {
  default?: number
  getImage?: number
  getImageConcurrency?: number
}
```

| Field                 | Description                                                                                       |
| :-------------------- | :------------------------------------------------------------------------------------------------ |
| `default`             | Minimum spacing between non-image operations such as search, list, details, and chapter requests. |
| `getImage`            | Minimum spacing between image requests. Images use a separate schedule from other operations.     |
| `getImageConcurrency` | Maximum number of image requests in flight at once. Values less than `1` do not set a limit.      |

Use these fields to respect the source's rate limits. For example:

```json
{
  "cooldown": {
    "default": 500,
    "getImage": 100,
    "getImageConcurrency": 2
  }
}
```
