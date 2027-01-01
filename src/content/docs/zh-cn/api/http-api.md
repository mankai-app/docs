---
title: Mankai 兼容 API
description: 实现 Mankai HTTP 插件调用的兼容服务器 API，提供认证、漫画、章节图片、书库更新检查、搜索与搜索建议。
---

要让 [Mankai](https://github.com/mankai-app/mankai) 的 HTTP 插件与你的服务器交互，服务器必须实现下方定义的兼容 API。服务器支持的操作应使用本规范规定的端点路径、请求体和响应格式。

实现示例请参阅 [mankai-app/server](https://github.com/mankai-app/server)。

用户在**设置 → 来源**中添加 **Mankai 兼容**来源来连接服务器。应用配置步骤请参阅[添加来源](/zh-cn/guides/sources/#添加来源)。

如果还需要支持应用内编辑器，请同时遵循[编辑器 API 规范](/zh-cn/api/editor-api/)。

<span id="server-information"></span>

## 服务器信息

### `GET /`

获取服务器信息。此端点必须允许登录前访问，以便 Mankai 获取登录方式。

**响应 — `200 OK`**

```ts
interface ServerInfoResponse {
  id: string
  authentication?: Authentication
  editorEnabled?: boolean // default: false
  name?: string
  version?: string
  description?: string
  authors?: string[]
  repository?: string
  icon?: string
  homePage?: string
  listFilters?: Filter[] // Default: []
  searchFilters?: Filter[] // Default: []
  cooldown?: Cooldown
  capabilities?: PluginCapability[]
  localizations?: Record<string, PluginLocalization>
}

interface Cooldown {
  default?: number
  getImage?: number
  getImageConcurrency?: number
}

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
```

`default` 是插件执行非图片操作时两次调用之间的最小间隔，以毫秒为单位。`getImage` 单独设置图片请求之间的最小间隔。`getImageConcurrency` 可限制并发图片请求数量。

`listFilters` 和 `searchFilters` 声明 Mankai 在 `GET /manga` 和 `GET /search` 中显示的筛选器。筛选器结构和值编码请参阅[筛选器](#filters)。

可选的 `localizations` 映射按应用语言覆盖来源元数据。支持的字段和回退规则请参阅[来源元数据本地化](/zh-cn/api/localizations/#source-localizations)。

:::note[能力与更新检查]

省略 `capabilities` 时，Mankai 默认启用 `onlineCheck`、`suggestions`、`list`、`search`、`mangaDetails`、`batchMangas`、`chapter` 和 `image`。如果服务器提供 `POST /manga/updates`，请将 `mangaUpdates` 与已实现的操作一同明确列出。

支持 `batchMangas` 或 `mangaUpdates` 的插件可以参与书库更新检查。如果需要服务器通过 `POST /manga/updates` 决定哪些漫画应标记为有更新，请包含 `mangaUpdates`。省略 `mangaUpdates` 时，Mankai 使用默认行为，调用 `POST /manga`、刷新返回的元数据并比较返回的最新章节。默认行为要求支持 `batchMangas`。

:::

<span id="authentication-optional"></span>

## 认证（可选）

在 `GET /` 的 `authentication` 字段中指定登录方式。公开来源可省略此字段。

```ts
type Authentication =
  | { method: 'basic'; url?: string; useEmail?: boolean }
  | { method: 'web'; url: string; cookieKey?: string }
  | {
      method: 'oauth'
      url: string
      callbackScheme: string
      pkce: boolean
      tokenUrl?: string
    }
```

登录 URL 可以是绝对 HTTP(S) URL，也可以是相对于 API 基础 URL 的地址。Mankai 将基础 URL 视为目录。例如，基础 URL 为 `https://example.com/api/` 时，`auth/login` 解析为 `https://example.com/api/auth/login`，`/login` 解析为 `https://example.com/login`。

### 密码登录 (`basic`)

Mankai 使用用户名和密码换取 Bearer 令牌。将 `useEmail` 设为 `true` 会显示电子邮箱字段，并在登录请求中发送 `email`。

#### `POST /auth/login`

Mankai 默认向 API 基础 URL 下的 `auth/login` 发送请求。可通过 `authentication.url` 指定其他登录端点。接受 `application/json` 请求体，其中包含 `password` 和 `username`（默认），或 `password` 和 `email`（`useEmail` 为 `true` 时）。

**请求体**

```ts
type LoginRequest =
  { username: string; password: string } | { email: string; password: string }
```

**响应 — `200 OK`**

```ts
interface LoginResponse {
  refreshToken: string
}
```

登录后，Mankai 会立即用非空的 `refreshToken` 调用 `POST /auth/refresh`。登录响应可以省略 `accessToken`。

#### `POST /auth/refresh`

使用有效的刷新令牌换取新的访问令牌。Mankai 始终将此 JSON 请求发送到 API 基础 URL 下的 `auth/refresh`。

**请求体**

```ts
interface RefreshRequest {
  refreshToken: string
}
```

**响应 — `200 OK`**

```ts
interface RefreshResponse {
  accessToken: string
  refreshToken?: string
}
```

返回非空的 `accessToken`。如果轮换刷新令牌，同时返回新的非空 `refreshToken`。省略时，Mankai 继续使用原有的刷新令牌。

Mankai 会在经过认证的 API 请求中添加 `Authorization: Bearer <accessToken>`。遇到 `401` 或 `403` 时，Mankai 会刷新访问令牌并重试一次原请求。如果刷新端点返回 `401` 或 `403`，Mankai 会尝试使用已保存的凭据重新登录。登录和刷新端点应接受不带 Bearer 令牌的请求。

### 网页登录 (`web`)

通过 `url` 指定在 Mankai 应用内浏览器中打开的登录页面。登录后，网站需设置会话 Cookie，默认名称为 `mankai-session`。如果使用其他名称，请通过 `cookieKey` 指定。

```json
{
  "authentication": {
    "method": "web",
    "url": "/login",
    "cookieKey": "reader-session"
  }
}
```

Cookie 必须有非空值，并且对 API 基础 URL 有效。请设置可以覆盖 API 的域和路径，并为 `Secure` Cookie 使用 HTTPS。例如，若 API 位于 `/api/` 下，同一主机上的登录页面可以设置 `Path=/`。

Mankai 检测到匹配的 Cookie 后会关闭登录页面，并在 API 请求中附带该 Cookie。会话无效或过期时请返回 `401`，以便 Mankai 提示用户重新登录。

<span id="oauth"></span>

### OAuth 登录 (`oauth`)

将 `authentication.method` 设为 `oauth`，用户即可在系统浏览器中登录提供商的账户。

- `url` 是提供商的授权 URL。
- `callbackScheme` 是已注册的重定向 URI 的自定义协议名。
- 使用授权码登录时，将 `pkce` 设为 `true`。如果提供商直接返回访问令牌，则设为 `false`。
- `tokenUrl` 是提供商的令牌端点。当 `pkce` 为 `true` 时必填。

授权 URL 和令牌 URL 可以是绝对 HTTP(S) URL，也可以是相对于 API 基础 URL 的地址。

对于所有登录方式，需要来源会话才能访问的图片应使用相对于 API 的 URL，或 API 基础 URL 下的绝对 URL。Mankai 会单独请求外部图片 URL。

<span id="manga"></span>

## 漫画

这些端点返回漫画及其章节的数据。用于列表、搜索和批量查询的轻量漫画条目共享下方定义的 `Manga` 结构，完整详情端点返回信息更丰富的 `MangaResponse` 结构。

漫画、漫画详情、章节和章节组可返回 `localizations`，章节组还可声明内容的 `language`。类型和选择规则请参阅[漫画与章节本地化](/zh-cn/api/localizations/#manga-localizations)。这些端点不会新增语言查询参数。

### `GET /manga`

获取分页漫画列表，可选附带在 `listFilters` 中声明的筛选条件。

**查询参数**

| 参数      | 类型     | 默认值 | 必填 | 说明                                                                             |
| :-------- | :------- | :----- | :--- | :------------------------------------------------------------------------------- |
| `page`    | `number` | `1`    | 否   | 要获取的页码。                                                                   |
| `filters` | `string` | 省略   | 否   | 匹配 `listFilters` 的 JSON 编码 `FilterValue[]` 数组。未设置任何筛选条件时省略。 |

**响应 — `200 OK`**

```ts
type MangaListResponse = Manga[]

interface Chapter {
  id: string
  title?: string
  locked?: boolean
  localizations?: Record<string, ChapterLocalization>
}

interface Manga {
  id: string
  title?: string
  cover?: string // URL — absolute, or relative to the server's base URL
  status?: Status
  latestChapter?: Chapter
  authors?: string[]
  meta?: string
  localizations?: Record<string, MangaLocalization>
}

enum Status {
  Unknown = 0,
  OnGoing = 1,
  Completed = 2,
}
```

### `POST /manga`

获取指定漫画列表的轻量详情。适用于刷新用户书库等批量查询场景，避免逐条调用 `GET /manga/:id` 导致速度过慢。

**请求体**

```ts
type MangaRequest = string[] // Array of manga IDs
```

**响应 — `200 OK`**

返回与 [`GET /manga`](#get-manga) 相同的 `MangaListResponse` 结构。

### `POST /manga/updates`

根据 Mankai 当前已知的最新章节批量检查漫画更新。当漫画存在本地阅读进度时，每个请求条目还会包含可选的 `progress`（包含 `chapterId`、可选的 `chapterTitle`、从 0 开始的 `chapterIndex` 以及 `chapterCount`）。

此端点让服务器控制更新行为。如果希望使用 Mankai 默认的批量比较方式，请省略 `mangaUpdates` 能力。

**请求体**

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

type MangaUpdatesRequest = MangaUpdateRequest[]
```

**响应 — `200 OK`**

返回 `MangaUpdateResponse[]`。每个结果必须包含 `id` 和 `updates`。Mankai 仅根据 `updates` 的值决定是否将已保存的漫画标记为有更新。需要刷新元数据时请包含 `manga`（即使 `updates` 为 `false` 也会刷新），省略则保留现有快照。需要更新现有本地阅读进度的 `chapterIndex` 或 `chapterCount` 时请包含 `progress`。

:::note[局部更新]

提供 `manga` 时必须包含其 `id`，`manga` 上的其余属性用于局部更新。Mankai 只将非 `null` 属性应用到现有的本地漫画快照，省略或设为 `null` 的属性会保留现有值。只有 `updates` 为 `true` 时，Mankai 才会将 `manga.latestChapter` 保存为下次检查更新的比较基准。对于 `progress`，只有当该漫画已有已保存的阅读进度时，Mankai 才会应用非 `null` 且非负的 `chapterIndex` 和 `chapterCount`。省略、`null` 或负值会保留现有值。响应中未包含的漫画保持不变。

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

type MangaUpdatesResponse = MangaUpdateResponse[]
```

```json
[
  {
    "id": "ongoing-series",
    "updates": true,
    "manga": {
      "id": "ongoing-series",
      "latestChapter": {
        "id": "24",
        "title": "Chapter 24"
      }
    },
    "progress": {
      "chapterCount": 24
    }
  },
  {
    "id": "completed-series",
    "updates": false,
    "manga": {
      "id": "completed-series",
      "status": 2
    }
  }
]
```

### `GET /manga/:id`

获取单部漫画的完整详情，包括简介、作者、类型，以及按章节组组织的完整章节列表。`chapters` 中条目的顺序决定章节组的显示顺序。同一漫画中的章节组标题必须唯一。

**路径参数**

| 参数 | 类型     | 说明      |
| :--- | :------- | :-------- |
| `id` | `string` | 漫画 ID。 |

**响应 — `200 OK`**

```ts
interface MangaResponse {
  id: string
  title?: string
  cover?: string // URL — absolute, or relative to the server's base URL
  status?: Status
  readingDirection?: ReadingDirection
  latestChapter?: Chapter
  description?: string
  externalLink?: string
  updatedAt?: number // Unix timestamp in milliseconds
  authors: string[]
  genres: string[] // Built-in Genre values (localized by Mankai) or custom genre labels
  chapters: ChapterGroup[] // Ordered from first group to last group
  remarks?: string
  editable?: boolean // Whether this manga can be edited, defaults to true
  meta?: string
  localizations?: Record<string, DetailedMangaLocalization>
}

enum Genre {
  Action = 'action',
  Romance = 'romance',
  Yuri = 'yuri',
  BoysLove = 'boysLove',
  SchoolLife = 'schoolLife',
  Adventure = 'adventure',
  Harem = 'harem',
  SpeculativeFiction = 'speculativeFiction',
  War = 'war',
  Suspense = 'suspense',
  FanFiction = 'fanFiction',
  Comedy = 'comedy',
  Magic = 'magic',
  Horror = 'horror',
  Historical = 'historical',
  Sports = 'sports',
  Mature = 'mature',
  Mecha = 'mecha',
  Otokonoko = 'otokonoko',
}

enum Status {
  Unknown = 0,
  OnGoing = 1,
  Completed = 2,
}

enum ReadingDirection {
  LeftToRight = 1,
  RightToLeft = 2,
  Vertical = 3,
}

interface Chapter {
  id: string
  title?: string
  locked?: boolean
  localizations?: Record<string, ChapterLocalization>
}

interface ChapterGroup {
  id?: string // Required for editable manga, Read-only plugins may omit it
  title: string // Unique within this manga
  chapters: Chapter[] // Increasing order: oldest/lowest chapter first
  language?: string
  localizations?: Record<string, ChapterLocalization>
}
```

### `GET /manga/:id/chapter/:chapterId`

按阅读顺序返回指定章节的页面图片。每个 `url` 可以是绝对网址，也可以是相对于 API 基础网址的相对网址。

**路径参数**

| 参数        | 类型     | 说明      |
| :---------- | :------- | :-------- |
| `id`        | `string` | 漫画 ID。 |
| `chapterId` | `string` | 章节 ID。 |

**响应 — `200 OK`**

```ts
type ChapterResponse = ChapterImage[]

interface ChapterImage {
  url: string
  id?: string
  meta?: string
}
```

请使用在来源内唯一且稳定的 `id`。Mankai 用它标识图片并查找缓存。省略 `id` 时使用 `url`。

<span id="search"></span>

## 搜索

### `GET /search`

搜索漫画，可选附带在 `searchFilters` 中声明的筛选条件。

**查询参数**

| 参数      | 类型     | 默认值 | 必填 | 说明                                                                               |
| :-------- | :------- | :----- | :--- | :--------------------------------------------------------------------------------- |
| `query`   | `string` | `null` | 是   | 搜索查询字符串。                                                                   |
| `page`    | `number` | `1`    | 否   | 要获取的页码。                                                                     |
| `filters` | `string` | 省略   | 否   | 匹配 `searchFilters` 的 JSON 编码 `FilterValue[]` 数组。未设置任何筛选条件时省略。 |

**响应 — `200 OK`**

返回与 [`GET /manga`](#get-manga) 相同的 `MangaListResponse` 结构。

<span id="filters"></span>

## 筛选器

在 `GET /` 中使用 `listFilters` 和 `searchFilters` 声明 [`GET /manga`](#get-manga) 和 [`GET /search`](#get-search) 可用的筛选器。Mankai 根据这些定义渲染筛选面板，并将当前启用的筛选值作为 JSON 编码的 `FilterValue[]` 数组通过 `filters` 查询参数发送。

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

| 类型          | 值                 | 选项                                                                                                                  |
| :------------ | :----------------- | :-------------------------------------------------------------------------------------------------------------------- |
| `number`      | 数字               | `number` 设置可选的 `min`、`max` 和正数 `step`。                                                                      |
| `slider`      | 数字               | `number` 设置可选的 `min`、`max` 和正数 `step`。默认范围为 `0` 到 `100`，默认步长为 `1`。                             |
| `boolean`     | 布尔值             | 开关。                                                                                                                |
| `select`      | 字符串             | 从 `choices.values` 中选择一个值。                                                                                    |
| `multiSelect` | 字符串数组         | 从 `choices.values` 中选择零个或多个不同的值，顺序与 `choices.values` 一致。                                          |
| `range`       | `FilterRangeValue` | 开放式或有界的数值区间（`min`、`max`）。`number` 设置可选的 `min`、`max` 和正数 `step`。                              |
| `sort`        | `FilterSortValue`  | 从 `choices.values` 中选择一个 `value`。设置 `sort.supportsDirection: true` 可选择 `ascending`（`true` 或 `false`）。 |

每个筛选器都需要非空白的 `key` 和 `name`。`select`、`multiSelect` 和 `sort` 的 `choices.values` 必须包含至少一个不重复的字符串，并可通过 `choices.names` 将值映射为显示标签。`defaultValue` 必须与筛选器类型和已声明的选项匹配。

Mankai 会根据各筛选器的 `defaultValue` 初始化启用值，并省略未设置 `defaultValue` 的空筛选器（包括值为 `false` 的布尔值、空的 `multiSelect` 数组以及空的区间）。数值和区间边界会限制在 `min` 和 `max` 之间并按 `step` 对齐。没有任何启用的筛选器时，会省略 `filters` 查询参数。

在单个筛选器中添加 `localizations` 即可翻译标签和选项名称。请参阅[筛选器本地化](/zh-cn/api/localizations/#filter-localizations)。

<span id="suggestion"></span>

## 搜索建议

### `GET /suggestion`

获取搜索查询的自动补全建议，通常用于搜索栏中的输入提示。

**查询参数**

| 参数    | 类型     | 默认值 | 必填 | 说明                       |
| :------ | :------- | :----- | :--- | :------------------------- |
| `query` | `string` | `null` | 是   | 需要获取建议的查询字符串。 |

**响应 — `200 OK`**

```ts
// Array of suggested manga titles.
type SuggestionResponse = string[]
```
