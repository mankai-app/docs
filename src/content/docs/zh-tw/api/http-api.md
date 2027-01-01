---
title: Mankai 相容 API
description: 實作 Mankai HTTP 外掛模組呼叫的相容伺服器 API，提供認證、漫畫、章節圖片、書庫更新檢查、搜尋與搜尋建議。
---

要讓 [Mankai](https://github.com/mankai-app/mankai) 的 HTTP 外掛模組與你的伺服器互動，伺服器必須實作下方定義的相容 API。伺服器支援的操作應使用本規範規定的端點路徑、請求內文和回應格式。

實作範例請參閱 [mankai-app/server](https://github.com/mankai-app/server)。

使用者在**設定 → 來源**中新增 **Mankai 相容**來源來連接伺服器。應用程式設定步驟請參閱[新增來源](/zh-tw/guides/sources/#新增來源)。

如果還需要支援應用程式內編輯器，請同時遵循[編輯器 API 規範](/zh-tw/api/editor-api/)。

<span id="server-information"></span>

## 伺服器資訊

### `GET /`

取得伺服器資訊。此端點須允許在登入前存取，讓 Mankai 判斷登入方式。

**回應 — `200 OK`**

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

`default` 是外掛模組執行非圖片操作時兩次呼叫之間的最小間隔，以毫秒為單位。`getImage` 單獨設定圖片請求之間的最小間隔。`getImageConcurrency` 可限制並行圖片請求數量。

`listFilters` 和 `searchFilters` 宣告 Mankai 在 `GET /manga` 和 `GET /search` 中顯示的篩選器。篩選器結構和值編碼請參閱[篩選器](#filters)。

可選的 `localizations` 對應表依應用程式語言覆寫來源中繼資料。支援的欄位和後備規則請參閱[來源中繼資料本地化](/zh-tw/api/localizations/#source-localizations)。

:::note[能力與更新檢查]

省略 `capabilities` 時，Mankai 預設啟用 `onlineCheck`、`suggestions`、`list`、`search`、`mangaDetails`、`batchMangas`、`chapter` 和 `image`。如果伺服器提供 `POST /manga/updates`，請將 `mangaUpdates` 與已實作的操作一併明確列出。

支援 `batchMangas` 或 `mangaUpdates` 的外掛模組可以參與書庫更新檢查。如果需要伺服器透過 `POST /manga/updates` 決定哪些漫畫應標記為有更新，請包含 `mangaUpdates`。省略 `mangaUpdates` 時，Mankai 使用預設行為，呼叫 `POST /manga`、更新回傳的中繼資料並比較回傳的最新章節。預設行為要求支援 `batchMangas`。

:::

<span id="authentication-optional"></span>

## 認證（可選）

在 `GET /` 的 `authentication` 欄位指定登入方式。公開來源可省略此欄位。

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

登入 URL 可以是絕對 HTTP(S) URL，也可以是相對於 API 基礎 URL 的網址。Mankai 將基礎 URL 視為目錄。例如，基礎 URL 為 `https://example.com/api/` 時，`auth/login` 會解析為 `https://example.com/api/auth/login`，`/login` 會解析為 `https://example.com/login`。

### 密碼登入 (`basic`)

Mankai 會使用使用者名稱和密碼換取 Bearer 權杖。將 `useEmail` 設為 `true` 會顯示電郵地址欄位，並在登入請求中傳送 `email`。

#### `POST /auth/login`

Mankai 預設將請求傳送到 API 基礎 URL 下的 `auth/login`。可透過 `authentication.url` 指定其他登入端點。接受 `application/json` 請求內文，其中包含 `password` 和 `username`（預設），或 `password` 和 `email`（`useEmail` 為 `true` 時）。

**請求內文**

```ts
type LoginRequest =
  { username: string; password: string } | { email: string; password: string }
```

**回應 — `200 OK`**

```ts
interface LoginResponse {
  refreshToken: string
}
```

登入後，Mankai 會立即用非空的 `refreshToken` 呼叫 `POST /auth/refresh`。登入回應可以省略 `accessToken`。

#### `POST /auth/refresh`

使用有效的更新權杖換取新的存取權杖。Mankai 一律將此 JSON 請求傳送至 API 基礎 URL 下的 `auth/refresh`。

**請求內文**

```ts
interface RefreshRequest {
  refreshToken: string
}
```

**回應 — `200 OK`**

```ts
interface RefreshResponse {
  accessToken: string
  refreshToken?: string
}
```

傳回非空的 `accessToken`。若要更換更新權杖，請同時傳回新的非空 `refreshToken`。省略時，Mankai 會繼續使用原有的更新權杖。

Mankai 會在已驗證身分的 API 請求中加入 `Authorization: Bearer <accessToken>`。遇到 `401` 或 `403` 時，Mankai 會更新存取權杖，並重試一次原始請求。若更新端點傳回 `401` 或 `403`，Mankai 會嘗試用已儲存的憑證重新登入。登入與更新端點須接受未附 Bearer 權杖的請求。

### 網頁登入 (`web`)

透過 `url` 指定要在 Mankai 應用程式內瀏覽器開啟的登入頁面。登入後，網站須設定工作階段 Cookie，預設名稱為 `mankai-session`。若使用其他名稱，請透過 `cookieKey` 指定。

```json
{
  "authentication": {
    "method": "web",
    "url": "/login",
    "cookieKey": "reader-session"
  }
}
```

Cookie 須有非空值，且適用於 API 基礎 URL。請設定能涵蓋 API 的網域和路徑，並為 `Secure` Cookie 使用 HTTPS。例如，若 API 位於 `/api/` 下，同一主機上的登入頁面可以設定 `Path=/`。

Mankai 偵測到相符的 Cookie 後會關閉登入頁面，並在 API 請求附上該 Cookie。工作階段失效或過期時請傳回 `401`，讓 Mankai 提示使用者重新登入。

<span id="oauth"></span>

### OAuth 登入 (`oauth`)

將 `authentication.method` 設為 `oauth`，使用者即可在系統瀏覽器中登入提供者的帳戶。

- `url` 是提供者的授權 URL。
- `callbackScheme` 是已註冊的重新導向 URI 所使用的自訂配置（scheme）。
- 使用授權碼登入時，將 `pkce` 設為 `true`。若提供者直接傳回存取權杖，則設為 `false`。
- `tokenUrl` 是提供者的權杖端點。當 `pkce` 為 `true` 時必填。

授權 URL 和權杖 URL 可以是絕對 HTTP(S) URL，也可以是相對於 API 基礎 URL 的網址。

對於所有登入方式，須透過來源工作階段存取的圖片應使用相對於 API 的 URL，或 API 基礎 URL 下的絕對 URL。Mankai 會另行請求外部圖片 URL。

<span id="manga"></span>

## 漫畫

這些端點回傳漫畫及其章節的資料。用於清單、搜尋和批次查詢的輕量漫畫條目共用下方定義的 `Manga` 結構，完整詳細資訊端點回傳資訊更豐富的 `MangaResponse` 結構。

漫畫、漫畫詳細資訊、章節和章節組可回傳 `localizations`，章節組也可宣告內容的 `language`。型別和選擇規則請參閱[漫畫與章節本地化](/zh-tw/api/localizations/#manga-localizations)。這些端點不會新增語言查詢參數。

### `GET /manga`

取得分頁漫畫清單，可附帶在 `listFilters` 中宣告的篩選條件。

**查詢參數**

| 參數      | 類型     | 預設值 | 必填 | 說明                                                                             |
| :-------- | :------- | :----- | :--- | :------------------------------------------------------------------------------- |
| `page`    | `number` | `1`    | 否   | 要取得的頁碼。                                                                   |
| `filters` | `string` | 省略   | 否   | 符合 `listFilters` 的 JSON 編碼 `FilterValue[]` 陣列。未設定任何篩選條件時省略。 |

**回應 — `200 OK`**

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

取得指定漫畫清單的輕量詳細資訊。適用於更新使用者書庫等批次查詢場景，避免逐條呼叫 `GET /manga/:id` 導致速度過慢。

**請求內文**

```ts
type MangaRequest = string[] // Array of manga IDs
```

**回應 — `200 OK`**

回傳與 [`GET /manga`](#get-manga) 相同的 `MangaListResponse` 結構。

### `POST /manga/updates`

根據 Mankai 目前已知的最新章節批次檢查漫畫更新。當漫畫存在本機閱讀進度時，每個請求條目還會包含可選的 `progress`（包含 `chapterId`、可選的 `chapterTitle`、從 0 開始的 `chapterIndex` 以及 `chapterCount`）。

此端點讓伺服器控制更新行為。如果希望使用 Mankai 預設的批次比較方式，請省略 `mangaUpdates` 能力。

**請求內文**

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

**回應 — `200 OK`**

回傳 `MangaUpdateResponse[]`。每個結果必須包含 `id` 和 `updates`。Mankai 僅根據 `updates` 的值決定是否將已儲存的漫畫標記為有更新。需要更新中繼資料時請包含 `manga`（即使 `updates` 為 `false` 也會更新），省略則保留現有快照。需要更新現有本機閱讀進度的 `chapterIndex` 或 `chapterCount` 時請包含 `progress`。

:::note[局部更新]

提供 `manga` 時必須包含其 `id`，`manga` 上的其餘屬性用於局部更新。Mankai 只將非 `null` 屬性套用到現有的本機漫畫快照，省略或設為 `null` 的屬性會保留現有值。只有 `updates` 為 `true` 時，Mankai 才會將 `manga.latestChapter` 儲存為下次檢查更新的比較基準。對於 `progress`，只有當該漫畫已有已儲存的閱讀進度時，Mankai 才會套用非 `null` 且非負的 `chapterIndex` 和 `chapterCount`。省略、`null` 或負值會保留現有值。回應中未包含的漫畫保持不變。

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

取得單部漫畫的完整詳細資訊，包括簡介、作者、類型，以及按章節組組織的完整章節清單。`chapters` 中條目的順序決定章節組的顯示順序。同一漫畫中的章節組標題必須唯一。

**路徑參數**

| 參數 | 類型     | 說明      |
| :--- | :------- | :-------- |
| `id` | `string` | 漫畫 ID。 |

**回應 — `200 OK`**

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

依閱讀順序回傳指定章節的頁面圖片。每個 `url` 可以是絕對網址，也可以是相對於 API 基礎網址的相對網址。

**路徑參數**

| 參數        | 類型     | 說明      |
| :---------- | :------- | :-------- |
| `id`        | `string` | 漫畫 ID。 |
| `chapterId` | `string` | 章節 ID。 |

**回應 — `200 OK`**

```ts
type ChapterResponse = ChapterImage[]

interface ChapterImage {
  url: string
  id?: string
  meta?: string
}
```

請使用在來源內唯一且穩定的 `id`。Mankai 用它識別圖片並查找快取。省略 `id` 時使用 `url`。

<span id="search"></span>

## 搜尋

### `GET /search`

搜尋漫畫，可附帶在 `searchFilters` 中宣告的篩選條件。

**查詢參數**

| 參數      | 類型     | 預設值 | 必填 | 說明                                                                               |
| :-------- | :------- | :----- | :--- | :--------------------------------------------------------------------------------- |
| `query`   | `string` | `null` | 是   | 搜尋查詢字串。                                                                     |
| `page`    | `number` | `1`    | 否   | 要取得的頁碼。                                                                     |
| `filters` | `string` | 省略   | 否   | 符合 `searchFilters` 的 JSON 編碼 `FilterValue[]` 陣列。未設定任何篩選條件時省略。 |

**回應 — `200 OK`**

回傳與 [`GET /manga`](#get-manga) 相同的 `MangaListResponse` 結構。

<span id="filters"></span>

## 篩選器

在 `GET /` 中使用 `listFilters` 和 `searchFilters` 宣告 [`GET /manga`](#get-manga) 和 [`GET /search`](#get-search) 可用的篩選器。Mankai 依這些定義繪製篩選面板，並將目前啟用的篩選值以 JSON 編碼的 `FilterValue[]` 陣列透過 `filters` 查詢參數傳送。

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

| 類型          | 值                 | 選項                                                                                                                |
| :------------ | :----------------- | :------------------------------------------------------------------------------------------------------------------ |
| `number`      | 數字               | `number` 設定可選的 `min`、`max` 和正數 `step`。                                                                    |
| `slider`      | 數字               | `number` 設定可選的 `min`、`max` 和正數 `step`。預設範圍為 `0` 到 `100`，預設增量為 `1`。                           |
| `boolean`     | 布林值             | 切換開關。                                                                                                          |
| `select`      | 字串               | 從 `choices.values` 選擇一個值。                                                                                    |
| `multiSelect` | 字串陣列           | 從 `choices.values` 選擇零個或多個不同的值，順序與 `choices.values` 一致。                                          |
| `range`       | `FilterRangeValue` | 開放式或有界的數值區間（`min`、`max`）。`number` 設定可選的 `min`、`max` 和正數 `step`。                            |
| `sort`        | `FilterSortValue`  | 從 `choices.values` 選擇一個 `value`。設定 `sort.supportsDirection: true` 可選擇 `ascending`（`true` 或 `false`）。 |

每個篩選器都需要非空白的 `key` 和 `name`。`select`、`multiSelect` 和 `sort` 的 `choices.values` 至少要有一個不重複的字串，並可透過 `choices.names` 將值對應為顯示標籤。`defaultValue` 必須與篩選器類型和已宣告的選項相符。

Mankai 會依各篩選器的 `defaultValue` 初始化啟用值，並省略未設定 `defaultValue` 的空篩選器（包括值為 `false` 的布林值、空的 `multiSelect` 陣列以及空的區間）。數值和區間邊界會限制在 `min` 和 `max` 之間並依 `step` 對齊。沒有任何啟用的篩選器時，會省略 `filters` 查詢參數。

在單一篩選器中加入 `localizations` 即可翻譯標籤和選項名稱。請參閱[篩選器本地化](/zh-tw/api/localizations/#filter-localizations)。

<span id="suggestion"></span>

## 搜尋建議

### `GET /suggestion`

取得搜尋字詞的自動完成建議，通常用於搜尋欄中的輸入建議。

**查詢參數**

| 參數    | 類型     | 預設值 | 必填 | 說明                     |
| :------ | :------- | :----- | :--- | :----------------------- |
| `query` | `string` | `null` | 是   | 需要取得建議的查詢字串。 |

**回應 — `200 OK`**

```ts
// Array of suggested manga titles.
type SuggestionResponse = string[]
```
