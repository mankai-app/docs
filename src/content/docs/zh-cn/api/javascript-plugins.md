---
title: JavaScript 插件
description: Mankai JavaScript 插件的清单、回调、认证、数据类型与运行时 API 参考。
---

本规范说明为 [Mankai](https://github.com/mankai-app/mankai) 提供在线漫画内容的插件所使用的 JSON 格式和 JavaScript API。

JavaScript 插件是只读内容源。Mankai 从网址或粘贴的 JSON 加载清单。

创建 JavaScript 来源插件时，可以使用 [mankai-app/plugin](https://github.com/mankai-app/plugin) 模板作为起点。

:::caution[可信插件]

请仅安装可信的插件，因为插件可以在应用的插件运行环境中发起网络请求并执行任意 JavaScript 代码。

:::

<span id="manifest"></span>

## 清单

清单是一个 JSON 对象。解码器只要求提供 `id` 字段，但仍需提供实际使用的操作所要求的回调脚本。

如需在 JSON 编辑器中启用验证和自动补全，请在清单顶层设置 `"$schema": "https://mankai.app/js-plugin.schema.json"`。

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
  | 'listByGenre'
  | 'listByCustomGenre'
  | 'listByStatus'
  | 'listByUpdateTime'
  | 'listByPopularity'
  | 'listByCustomSort'
  | 'search'
  | 'searchByGenre'
  | 'searchByCustomGenre'
  | 'searchByStatus'
  | 'searchByAuthor'
  | 'searchByUpdateTime'
  | 'searchByPopularity'
  | 'searchByCustomSort'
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
  availableGenres?: Genre[]
  availableCustomGenres?: string[]
  availableCustomSorts?: string[]
  scripts?: Partial<Record<ScriptName, string>>
  authentication?: Authentication
  configs?: Config[]
  getImageHeaders?: Record<string, string>
  cooldown?: Cooldown
  capabilities?: PluginCapability[]
  localizations?: Record<string, PluginLocalization>
}
```

<span id="metadata-fields"></span>

<span id="source-localizations"></span>

<span id="来源元数据本地化"></span>

### 元数据字段

| 字段                    | 类型                                 | 说明                                                                                                           |
| :---------------------- | :----------------------------------- | :------------------------------------------------------------------------------------------------------------- |
| `id`                    | `string`                             | 稳定且全局唯一的插件标识符，也用于划分持久存储的作用域。                                                       |
| `name`                  | `string`                             | 显示名称，省略时使用 ID。                                                                                      |
| `version`               | `string`                             | 在应用中显示并用于检查更新的插件版本。                                                                         |
| `description`           | `string`                             | 在来源设置中显示的简短描述。                                                                                   |
| `authors`               | `string[]`                           | 插件作者，默认值为 `[]`。                                                                                      |
| `repository`            | `string`                             | 源代码或项目的网址。                                                                                           |
| `icon`                  | `string`                             | 自定义来源图标的 HTTP(S) 图片网址。                                                                            |
| `homePage`              | `string`                             | 来源网站的 HTTP(S) 网址，网站链接优先使用此值而非 `repository`。                                               |
| `updatesUrl`            | `string`                             | 用于检查更新的清单网址。                                                                                       |
| `availableGenres`       | `Genre[]`                            | 内容源支持的漫画类型，默认值为 `[]`。                                                                          |
| `availableCustomGenres` | `string[]`                           | 内容源支持的自定义漫画类型，默认值为 `[]`。                                                                    |
| `availableCustomSorts`  | `string[]`                           | 内容源提供的自定义排序选项，默认值为 `[]`。                                                                    |
| `scripts`               | `Record<string, string>`             | 以以下脚本名称为键的 JavaScript 源代码，未知的键会被忽略。                                                     |
| `authentication`        | `Authentication`                     | 可选的登录方式。                                                                                               |
| `configs`               | `Config[]`                           | 向脚本提供的用户可配置值，默认值为 `[]`。                                                                      |
| `getImageHeaders`       | `Record<string, string>`             | 如果存在，Mankai 会使用这些标头下载图片并跳过 `getImage`。                                                     |
| `cooldown`              | `Cooldown`                           | 可选的请求节流和图片并发限制。                                                                                 |
| `capabilities`          | `PluginCapability[]`                 | 插件支持的操作。                                                                                               |
| `localizations`         | `Record<string, PluginLocalization>` | 按语言标签提供可选的来源元数据覆盖值。参阅[来源元数据本地化](/zh-cn/api/localizations/#source-localizations)。 |

<span id="script-format"></span>

### 脚本格式

每个脚本值都是包含独立 ECMAScript 模块的字符串，模块须将一个函数设为默认导出。函数可以是同步或异步函数，Mankai 会等待返回结果。

```js
export default async function isOnline() {
  const response = await fetch('https://example.com/')
  return response.ok
}
```

将回调模块放入清单前，请先将本地依赖打包进各自的模块。

模块级变量可在同一回调的多次调用之间保留值。需要在不同回调之间共享或在应用重启后使用的数据，请使用[持久化存储](#persistent-storage)。

:::caution[回调错误]

如果缺少脚本、模块加载失败或默认导出无效，Mankai 会在调用对应的回调时报告错误。插件应提供所声明能力对应的回调。图片也可使用 `getImageHeaders` 获取。

:::

<span id="authentication"></span>

## 认证

在清单中设置 `authentication` 后，Mankai 会显示登录操作。无需登录的来源可省略此字段。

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

选择 `basic` 时，Mankai 会显示用户名和密码输入框。设置 `useEmail: true` 可将第一个字段标为**电子邮箱**。选择 `web` 时，请提供登录页面的绝对 HTTP(S) URL。

使用 `oauth` 时，请为 `url` 及需要填写的 `tokenUrl` 指定绝对 HTTP(S) URL。请参阅 [OAuth 设置](/zh-cn/api/http-api/#oauth)。

请提供所选方式的登录脚本和两个会话脚本。每个脚本都使用与其他回调相同的导出格式。

| 脚本                                   | 约定                                                                                                          |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `loginBasic(identifier, password)`     | 接收两个字符串。向来源发送登录请求并保存会话状态，成功时返回 `true`，凭据被拒绝时返回 `false`。               |
| `loginWeb(cookies)`                    | 接收应用内浏览器的 Cookie 数组。识别并保存有效会话后返回 `true`，浏览器随即关闭。仍需等待登录时返回 `false`。 |
| `loginOAuth(callbackUrl, accessToken)` | 接收回调 URL 和访问令牌。保存会话，成功时返回 `true`，失败时返回 `false`。                                    |
| `isLoggedIn()`                         | 返回布尔值，表示来源是否有有效会话。Mankai 用它来显示认证状态。                                               |
| `logout()`                             | 清除来源会话。Mankai 随后检查 `isLoggedIn()` 是否返回 `false`。                                               |

Mankai 会在浏览器的 Cookie 发生变化时检查。数组最初可能为空，其中只包含域名与登录 URL 或清单中的原始 `homePage` 匹配且未过期的 Cookie。带 Secure 属性的 Cookie 仅在匹配 HTTPS URL 时传入。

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

插件负责管理会话存储、有效期和请求标头。使用[持久化存储](#persistent-storage)在回调之间共享会话状态。调用 `fetch` 或使用 `getImage` 回调读取受保护图片时，请提供所需凭据。如果图片请求标头取决于用户会话，请省略 `getImageHeaders`，以便 Mankai 调用 `getImage`。

<span id="callback-scripts"></span>

## 回调脚本

:::note[默认能力]

省略 `capabilities` 时，Mankai 默认启用 `onlineCheck`、`suggestions`、`list`、`search`、`mangaDetails`、`batchMangas`、`chapter` 和 `image`。如支持筛选、排序、按作者搜索或 `mangaUpdates`，请将相应能力与已实现的操作一同明确列出。

:::

:::note[更新检查]

支持 `batchMangas` 或 `mangaUpdates` 的插件可以参与书库更新检查。如果需要插件通过专用的 `getMangaUpdates` 回调决定哪些漫画应标记为有更新，请包含 `mangaUpdates`。省略 `mangaUpdates` 时，Mankai 使用默认行为，调用 `getMangas`、刷新返回的元数据并比较返回的最新章节。默认行为要求支持 `batchMangas`。

:::

键与函数签名如下。

| 键                 | 函数签名                                                                             | 返回值                                                       |
| :----------------- | :----------------------------------------------------------------------------------- | :----------------------------------------------------------- |
| `isOnline`         | `isOnline()`                                                                         | `boolean`                                                    |
| `getSuggestion`    | `getSuggestion(query)`                                                               | `string[]`                                                   |
| `search`           | `search(query, page, genre?, status?, isAuthor, customGenre?, sortBy?, customSort?)` | `Manga[]`                                                    |
| `getList`          | `getList(page, genre?, status?, customGenre?, sortBy?, customSort?)`                 | `Manga[]`                                                    |
| `getMangas`        | `getMangas(ids)`                                                                     | `Manga[]`                                                    |
| `getMangaUpdates`  | `getMangaUpdates(mangas)`                                                            | 包含更新标记、元数据补丁和进度更新的 `MangaUpdateResponse[]` |
| `getDetailedManga` | `getDetailedManga(id)`                                                               | `DetailedManga`                                              |
| `getChapter`       | `getChapter(manga, chapter)`                                                         | `ChapterImage[]`                                             |
| `getImage`         | `getImage(url)`                                                                      | Base64 图片数据或图片代理请求对象                            |

以下说明各参数与返回结果。

### `isOnline`

当内容源可访问且可用时返回 `true`，否则返回 `false`。抛出异常或返回非布尔值会被视为插件调用失败。

### `getSuggestion(query)`

返回适合用作搜索建议的字符串数组。清单中的键使用单数形式 `getSuggestion`。

```js
export default async function getSuggestion(query) {
  const response = await fetch(
    `https://example.com/suggestions?q=${encodeURIComponent(query)}`,
  )
  if (!response.ok) return []
  return await response.json()
}
```

### `search(query, page, genre?, status?, isAuthor, customGenre?, sortBy?, customSort?)`

按标题或作者搜索漫画。`page` 是从 1 开始的页码。筛选和排序的取值请参阅[漫画类型](#genres)、[状态](#statuses)和[排序方式](#sort-orders)。`genre` 和 `status` 未设置时分别传入 `null`。当 `isAuthor` 为 `true` 时，搜索内容源的作者字段。返回轻量的 `Manga` 对象数组。

### `getList(page, genre?, status?, customGenre?, sortBy?, customSort?)`

返回内容源的分页列表，使用与 `search` 相同的筛选和排序参数。对这两个回调，Mankai 都会省略末尾未设置的参数，后续参数有值时则用 `null` 填充中间未设置的参数。

### `getMangas(ids)`

根据请求的字符串 ID 返回轻量漫画对象。如果内容源已不再包含某些 ID，返回的条目数可以少于请求数。

### `getMangaUpdates(mangas)`

每个请求条目包含漫画 ID、Mankai 当前已知的最新章节，以及在该漫画存在本地阅读进度时的可选 `progress`（包含 `chapterId`、可选的 `chapterTitle`、从 0 开始的 `chapterIndex` 以及 `chapterCount`）。此回调让插件控制更新行为。如果希望使用 Mankai 默认的批量比较方式，请省略 `mangaUpdates` 能力。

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

返回 `MangaUpdateResponse[]`。每个结果必须包含 `id` 和 `updates`。Mankai 仅根据 `updates` 的值决定是否将已保存的漫画标记为有更新。需要刷新元数据时请包含 `manga`（即使 `updates` 为 `false` 也会刷新），省略则保留现有快照。需要更新现有本地阅读进度的 `chapterIndex` 或 `chapterCount` 时请包含 `progress`。

:::note[局部更新]

提供 `manga` 时必须包含其 `id`，`manga` 上的其余属性用于局部更新。Mankai 只将非 `null` 属性应用到现有的本地漫画快照，省略或设为 `null` 的属性会保留现有值。只有 `updates` 为 `true` 时，Mankai 才会将 `manga.latestChapter` 保存为下次检查更新的比较基准。对于 `progress`，只有当该漫画已有已保存的阅读进度时，Mankai 才会应用非 `null` 且非负的 `chapterIndex` 和 `chapterCount`；省略、`null` 或负值会保留现有值。响应中未包含的漫画保持不变。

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

例如，插件可以返回 `{ id: "completed-series", updates: false, manga: { id: "completed-series", status: 2 } }`，只刷新状态而不显示未读更新；也可以包含 `progress: { chapterCount: 24 }` 来更新现有阅读进度的章节总数。

### `getDetailedManga(id)`

返回一个完整的 `DetailedManga` 对象，其属性值应可用 JSON 表示。

### `getChapter(manga, chapter)`

按阅读顺序返回页面图片，类型为 `ChapterImage[]`。`manga` 是 `getDetailedManga` 返回的完整对象，`chapter` 是所选章节对象。请使用绝对网址。Mankai 调用 `getImage(url)` 时会传入 `url` 字符串。

```ts
interface ChapterImage {
  url: string
  id?: string
  meta?: string
}
```

请使用在来源内唯一且稳定的 `id`。Mankai 用它标识图片并查找缓存。省略 `id` 时使用 `url`。

此示例将上游返回的图片网址数组转换为对象数组。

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

未提供 `getImageHeaders` 时，Mankai 对封面和章节页面调用此脚本。接受以下两种结果。

1. 包含原始图片字节的 Base64 字符串，不要包含 `data:image/...;base64,` 前缀。
2. 指定 Mankai 下载图片所用 URL 和请求标头的对象。

   ```ts
   interface ImageProxyRequest {
     url: string
     headers: Record<string, string>
   }
   ```

例如：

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

如果清单包含 `getImageHeaders`，Mankai 会使用这些标头下载所有图片。

```json
{
  "getImageHeaders": {
    "Referer": "https://example.com/",
    "User-Agent": "Mozilla/5.0"
  }
}
```

:::note[图片请求优先级]

此模式优先于 `getImage` 脚本，请求标头同时适用于封面和章节页面。

:::

<span id="data-types"></span>

## 数据类型

回调结果接受以下结构，可选属性可以省略。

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

:::note[省略的字段]

漫画详情中省略的 `authors`、`genres` 和 `chapters` 默认为空数组。

:::

<span id="manga-localizations"></span>

<span id="漫画与章节本地化"></span>

类型和选择规则请参阅[漫画与章节本地化](/zh-cn/api/localizations/#manga-localizations)。语言选择不会给回调增加参数。

<span id="genres"></span>

### 漫画类型

`availableGenres` 接受以下预定义字符串值。在漫画的 `genres` 中包含这些值时，Mankai 会显示对应的本地化名称。`genres` 中的其他字符串会作为自定义类型标签原样显示。

```text
action, romance, yuri, boysLove, otokonoko, schoolLife, adventure,
harem, speculativeFiction, war, suspense, fanFiction, comedy, magic, horror,
historical, sports, mature, mecha
```

:::note[自定义漫画类型]

使用 `availableCustomGenres` 提供内容源的自定义类型筛选选项（字符串数组，默认值为 `[]`），并将单部漫画的自定义类型标签直接放入 `genres` 数组中。筛选和排序选项的翻译方式请参阅[来源元数据本地化](/zh-cn/api/localizations/#source-localizations)。

`genre` 为预定义漫画类型或 `"custom"`。选择自定义类型时，`customGenre` 为 `availableCustomGenres` 中选中的名称。预定义类型需要启用 `listByGenre` 或 `searchByGenre`，自定义类型需要启用 `listByCustomGenre` 或 `searchByCustomGenre`。

:::

<span id="statuses"></span>

### 状态

状态筛选接受 `1`（连载中）或 `2`（已完结），需要启用 `listByStatus` 或 `searchByStatus`。

| 名称        | 值  |
| :---------- | :-- |
| `unknown`   | `0` |
| `onGoing`   | `1` |
| `completed` | `2` |

<span id="sort-orders"></span>

### 排序方式

`sortBy` 指定排序方式。未设置时采用内容源的默认顺序。值为 `"custom"` 时，`customSort` 为 `availableCustomSorts` 中选中的名称。

| 排序选项     | 排序方式           | 列表能力           | 搜索能力             |
| :----------- | :----------------- | :----------------- | :------------------- |
| `updateTime` | 最近更新的排在前面 | `listByUpdateTime` | `searchByUpdateTime` |
| `popularity` | 人气最高的排在前面 | `listByPopularity` | `searchByPopularity` |
| `custom`     | 内容源自定义顺序   | `listByCustomSort` | `searchByCustomSort` |

<span id="reading-directions"></span>

### 阅读方向

| 名称          | 值  |
| :------------ | :-- |
| `leftToRight` | `1` |
| `rightToLeft` | `2` |
| `vertical`    | `3` |

<span id="runtime-helpers"></span>

## 运行时辅助函数

每个回调模块都可以使用以下辅助函数。

### `fetch(url, options)`

同一插件的 `fetch` 请求与图片下载共用 Cookie。

请使用绝对 HTTP(S) URL。支持以下请求选项。

```ts
interface FetchOptions {
  method?: string // Defaults to "GET"
  headers?: Record<string, string> | Headers
  body?: string
}
```

返回的响应具有以下属性和方法。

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

:::note[fetch 错误处理]

非 2xx 响应会正常完成，此时 `ok === false`，请使用 `ok` 或 `status` 处理。网络错误和无效网址会使 Promise 进入拒绝状态。对于二进制响应，请使用 `arrayBuffer()`。

:::

### `console.log(...values)`

将消息写入 Mankai 的 JavaScript 插件日志。

```js
console.log('searching', query)
```

<span id="s2ttext-and-t2stext"></span>

### `s2t(text)` 与 `t2s(text)`

这些异步辅助函数使用 OpenCC 转换中文文本。

```js
const traditional = await s2t('简体转繁体')
const simplified = await t2s('繁體轉簡體')
```

`s2t` 将简体中文转换为繁体中文，`t2s` 执行反向转换。

### `getConfigs()`

以数组形式返回各配置控件的键和当前值，包括组和页面内的控件。组和页面用于组织界面。请在回调函数中调用 `getConfigs()`，以便每次调用时读取最新设置。

```ts
interface ConfigValue {
  key: string
  value: unknown
}
```

示例：

```js
function configValue(key) {
  return getConfigs().find((config) => config.key === key)?.value
}

const username = configValue('username')
```

<span id="persistent-storage"></span>

### 持久存储

这些辅助函数在以插件 `id` 为作用域的键值存储中保存字符串值。

```ts
getValue(key: string): Promise<string | null>;
setValue(key: string, value: string): Promise<void>;
removeValue(key: string): Promise<boolean>;
```

三个辅助函数都应使用 `await`。应用重启和插件更新后，值仍然保留。删除插件时，这些值也会删除。

```js
const token = await getValue('token')
if (!token) {
  await setValue('token', 'new-token')
}
await removeValue('temporary-value')
```

<span id="configuration"></span>

## 配置

通过 `configs` 声明配置控件及其布局。Mankai 使用 `defaultValue`（省略时为 `null`）初始化控件，保存用户在来源设置中的修改，并通过 `getConfigs()` 提供当前值。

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

### 配置控件

| 类型               | 值         | 选项                                                                                                                                                 |
| :----------------- | :--------- | :--------------------------------------------------------------------------------------------------------------------------------------------------- |
| `text`、`password` | 字符串     | `text` 设置占位文本、自动大写、自动纠正和键盘行为。                                                                                                  |
| `number`、`slider` | 数字       | `number` 设置 `min`、`max` 和 `step`。滑块的默认范围为 `0` 到 `1`，默认步长为 `1`。                                                                  |
| `boolean`          | 布尔值     | 开关。                                                                                                                                               |
| `select`           | 字符串     | 从 `choices.values` 中选择一个值。                                                                                                                   |
| `multiSelect`      | 字符串数组 | 从 `choices.values` 中选择零个或多个不同的值。                                                                                                       |
| `editableList`     | 字符串数组 | `list.placeholder` 为添加条目的输入框提供占位文本。`list.lineLimit` 限制条目数量，也适用于 `defaultValue`。                                          |
| `color`            | 字符串     | sRGB 十六进制颜色。颜色选择器默认保存大写的 `#RRGGBB`。将 `color.supportsOpacity` 设为 `true` 后，保存格式为 `#RRGGBBAA`。输入时可以省略开头的 `#`。 |

`select` 和 `multiSelect` 的 `choices.values` 必须包含至少一个字符串，且值不能重复。可通过 `choices.names` 为各值指定显示标签。默认值必须取自已声明的选项。指定 `list.lineLimit` 时须使用正整数。`text.keyboardType` 和 `text.returnKeyType` 分别使用 `UIKeyboardType` 和 `UIReturnKeyType` 的 `0` 到 `12` 的整数值。

### 布局和显示条件

每个条目都需要非空白的 `key` 和字符串 `name`。整个配置树中的键应唯一。`group` 可以包含控件和页面。若不需要组标题，可将 `name` 设为空字符串。`group.footer` 显示在组内条目的下方。`page` 需要非空白名称，且只能包含组。页面图标可使用 SF Symbols 符号和十六进制背景色，也可使用不含凭据、查询字符串和片段的绝对 HTTP(S) 图片 URL。组和页面应省略 `defaultValue`。

任何条目都可以通过 `visibility.requiresTrue` 或 `visibility.requiresFalse` 引用布尔控件的键。同时指定两项时，须使用不同的键，且两个条件均满足时才显示该条目。隐藏的控件会保留当前值。

在各条目内添加 `localizations` 即可翻译标签。请参阅[配置本地化](/zh-cn/api/localizations/#configuration-localizations)。

:::note[通过 URL 覆盖配置]

通过 URL 导入插件时，与控件键匹配的查询参数会覆盖其默认值，包括组和页面内的控件。参数值会去除首尾空白。布尔值将 `true`（不区分大小写）和 `1` 视为真。数字和滑块会解析整数或小数，无法解析时保留字符串。对于 `multiSelect` 和 `editableList`，请传入百分号编码的 JSON 字符串数组。无法解析为数组的非空值会变成单元素数组，空值会变成 `[]`。文本、密码、单选值和颜色保留为字符串。

:::

## 冷却时间

冷却时间以毫秒为单位。

```ts
interface Cooldown {
  default?: number
  getImage?: number
  getImageConcurrency?: number
}
```

| 字段                  | 说明                                                      |
| :-------------------- | :-------------------------------------------------------- |
| `default`             | 搜索、列表、详情和章节请求等非图片操作之间的最小间隔。    |
| `getImage`            | 图片请求之间的最小间隔，图片与其他操作使用独立的调度。    |
| `getImageConcurrency` | 同时进行的图片请求数量上限，小于 `1` 的值表示不设置限制。 |

使用这些字段遵守内容源的请求频率限制，例如：

```json
{
  "cooldown": {
    "default": 500,
    "getImage": 100,
    "getImageConcurrency": 2
  }
}
```
