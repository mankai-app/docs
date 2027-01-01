---
title: JavaScript 外掛模組
description: Mankai JavaScript 外掛模組的清單、回呼、驗證、資料類型與執行階段 API 參考。
---

本規範說明為 [Mankai](https://github.com/mankai-app/mankai) 提供線上漫畫內容的外掛模組所使用的 JSON 格式和 JavaScript API。

JavaScript 外掛模組是唯讀內容源。Mankai 從網址或貼上的 JSON 載入清單。

建立 JavaScript 來源外掛模組時，可以使用 [mankai-app/plugin](https://github.com/mankai-app/plugin) 範本作為起點。

:::caution[可信外掛模組]

請僅安裝可信的外掛模組，因為外掛模組可以在應用程式的外掛模組執行環境中發起網路請求並執行任意 JavaScript 程式碼。

:::

<span id="manifest"></span>

## 清單

清單是一個 JSON 物件。解碼器只要求提供 `id` 欄位，但仍需提供實際使用的操作所要求的回呼腳本。

若要在 JSON 編輯器中啟用驗證和自動完成，請在清單最上層設定 `"$schema": "https://mankai.app/js-plugin.schema.json"`。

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

<span id="metadata-fields"></span>

<span id="source-localizations"></span>

<span id="來源中繼資料本地化"></span>

### 中繼資料欄位

| 欄位              | 類型                                 | 說明                                                                                                               |
| :---------------- | :----------------------------------- | :----------------------------------------------------------------------------------------------------------------- |
| `id`              | `string`                             | 穩定且全域唯一的外掛模組識別碼，也用於劃分永久儲存的範圍。                                                         |
| `name`            | `string`                             | 顯示名稱，省略時使用 ID。                                                                                          |
| `version`         | `string`                             | 在應用程式中顯示並用於檢查更新的外掛模組版本。                                                                     |
| `description`     | `string`                             | 在來源設定中顯示的簡短描述。                                                                                       |
| `authors`         | `string[]`                           | 外掛模組作者，預設值為 `[]`。                                                                                      |
| `repository`      | `string`                             | 原始碼或專案的網址。                                                                                               |
| `icon`            | `string`                             | 自訂來源圖示的 HTTP(S) 圖片網址。                                                                                  |
| `homePage`        | `string`                             | 來源網站的 HTTP(S) 網址，網站連結優先使用此值而非 `repository`。                                                   |
| `updatesUrl`      | `string`                             | 用於檢查更新的清單網址。                                                                                           |
| `listFilters`     | `Filter[]`                           | 為 `getList` 提供的篩選器，預設值為 `[]`。參閱[篩選器](#filters)。                                                 |
| `searchFilters`   | `Filter[]`                           | 為 `search` 提供的篩選器，預設值為 `[]`。參閱[篩選器](#filters)。                                                  |
| `scripts`         | `Record<string, string>`             | 以以下腳本名稱為鍵的 JavaScript 原始碼，未知的鍵會被忽略。                                                         |
| `authentication`  | `Authentication`                     | 可選的登入方式。                                                                                                   |
| `configs`         | `Config[]`                           | 使用者可調整並供腳本讀取的設定值，預設值為 `[]`。                                                                  |
| `getImageHeaders` | `Record<string, string>`             | 如果存在，Mankai 會使用這些標頭下載圖片並略過 `getImage`。                                                         |
| `cooldown`        | `Cooldown`                           | 可選的請求節流和圖片並行限制。                                                                                     |
| `capabilities`    | `PluginCapability[]`                 | 外掛模組支援的操作。                                                                                               |
| `localizations`   | `Record<string, PluginLocalization>` | 按語言標籤提供可選的來源中繼資料覆寫值。參閱[來源中繼資料本地化](/zh-tw/api/localizations/#source-localizations)。 |

<span id="script-format"></span>

### 腳本格式

每個腳本值都是包含獨立 ECMAScript 模組的字串，模組須將一個函式設為預設匯出。函式可以是同步或非同步函式，Mankai 會等待回傳結果。

```js
export default async function isOnline() {
  const response = await fetch('https://example.com/')
  return response.ok
}
```

將回呼模組放入清單之前，請先將本機相依項目打包進各自的模組。

模組層級的變數可在同一回呼的多次呼叫之間保留值。需要在不同回呼之間共用或在應用程式重啟後使用的資料，請使用[持久化儲存](#persistent-storage)。

:::caution[回呼錯誤]

如果缺少腳本、模組載入失敗或預設匯出無效，Mankai 會在呼叫對應的回呼時回報錯誤。外掛模組應提供所宣告能力對應的回呼。圖片也可使用 `getImageHeaders` 取得。

:::

<span id="authentication"></span>

## 驗證

在清單中設定 `authentication` 後，Mankai 會顯示登入操作。無須登入的來源可省略此欄位。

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

選擇 `basic` 時，Mankai 會顯示使用者名稱和密碼輸入欄位。設定 `useEmail: true` 可以將第一個欄位標為**電郵地址**。選擇 `web` 時，請提供登入頁面的絕對 HTTP(S) URL。

使用 `oauth` 時，請為 `url` 及需要填寫的 `tokenUrl` 指定絕對 HTTP(S) URL。請參閱 [OAuth 設定](/zh-tw/api/http-api/#oauth)。

請提供所選方式的登入腳本和兩個工作階段腳本。每個腳本都使用與其他回呼相同的匯出格式。

| 腳本                                   | 規格                                                                                                                    |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `loginBasic(identifier, password)`     | 接收兩個字串。向來源傳送登入請求並儲存工作階段狀態，成功時傳回 `true`，憑證遭拒時傳回 `false`。                         |
| `loginWeb(cookies)`                    | 接收應用程式內瀏覽器的 Cookie 陣列。辨識並儲存有效的工作階段後傳回 `true`，瀏覽器隨即關閉。仍需等待登入時傳回 `false`。 |
| `loginOAuth(callbackUrl, accessToken)` | 接收回呼 URL 和存取權杖。儲存工作階段，成功時傳回 `true`，失敗時傳回 `false`。                                          |
| `isLoggedIn()`                         | 傳回布林值，表示來源是否有有效的工作階段。Mankai 用此值顯示驗證狀態。                                                   |
| `logout()`                             | 清除來源的工作階段。Mankai 隨後檢查 `isLoggedIn()` 是否傳回 `false`。                                                   |

Mankai 會在瀏覽器的 Cookie 變更時檢查。陣列起初可能是空的，其中只包含網域與登入 URL 或清單中的原始 `homePage` 相符且未過期的 Cookie。帶有 Secure 屬性的 Cookie 僅在符合 HTTPS URL 時傳入。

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

外掛模組負責管理工作階段儲存、有效期和請求標頭。使用[持久化儲存](#persistent-storage)在不同回呼間共用工作階段狀態。呼叫 `fetch` 或使用 `getImage` 回呼讀取受保護的圖片時，請提供所需憑證。若圖片請求標頭取決於使用者的工作階段，請省略 `getImageHeaders`，讓 Mankai 呼叫 `getImage`。

<span id="callback-scripts"></span>

## 回呼腳本

:::note[預設能力]

省略 `capabilities` 時，Mankai 預設啟用 `onlineCheck`、`suggestions`、`list`、`search`、`mangaDetails`、`batchMangas`、`chapter` 和 `image`。如果外掛模組提供 `getMangaUpdates`，請將 `mangaUpdates` 與已實作的操作一併明確列出。

:::

:::note[更新檢查]

支援 `batchMangas` 或 `mangaUpdates` 的外掛模組可以參與書庫更新檢查。如果需要外掛模組透過專用的 `getMangaUpdates` 回呼決定哪些漫畫應標記為有更新，請包含 `mangaUpdates`。省略 `mangaUpdates` 時，Mankai 使用預設行為，呼叫 `getMangas`、更新回傳的中繼資料並比較回傳的最新章節。預設行為要求支援 `batchMangas`。

:::

鍵與函式簽名如下。

| 鍵                 | 函式簽名                       | 回傳值                                                             |
| :----------------- | :----------------------------- | :----------------------------------------------------------------- |
| `isOnline`         | `isOnline()`                   | `boolean`                                                          |
| `getSuggestion`    | `getSuggestion(query)`         | `string[]`                                                         |
| `search`           | `search(query, page, filters)` | `Manga[]`                                                          |
| `getList`          | `getList(page, filters)`       | `Manga[]`                                                          |
| `getMangas`        | `getMangas(ids)`               | `Manga[]`                                                          |
| `getMangaUpdates`  | `getMangaUpdates(mangas)`      | 包含更新標記、中繼資料局部更新與進度更新的 `MangaUpdateResponse[]` |
| `getDetailedManga` | `getDetailedManga(id)`         | `DetailedManga`                                                    |
| `getChapter`       | `getChapter(manga, chapter)`   | `ChapterImage[]`                                                   |
| `getImage`         | `getImage(url)`                | Base64 圖片資料或圖片代理請求物件                                  |

以下說明各參數與回傳結果。

### `isOnline`

當內容源可存取且可用時回傳 `true`，否則回傳 `false`。拋出例外或回傳非布林值會被視為外掛模組呼叫失敗。

### `getSuggestion(query)`

回傳適合用作搜尋建議的字串陣列。清單中的鍵使用單數形式 `getSuggestion`。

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

搜尋符合 `query` 的漫畫。`page` 是從 1 開始的頁碼。`filters` 是符合 `searchFilters` 的 `FilterValue[]` 陣列（沒有啟用篩選器時為 `[]`）。篩選值格式請參閱[篩選器](#filters)。回傳輕量的 `Manga` 物件陣列。

### `getList(page, filters)`

回傳內容源的分頁清單。`page` 是從 1 開始的頁碼，`filters` 是符合 `listFilters` 的 `FilterValue[]` 陣列（沒有啟用篩選器時為 `[]`）。回傳輕量的 `Manga` 物件陣列。

### `getMangas(ids)`

根據請求的字串 ID 回傳輕量漫畫物件。如果內容源已不再包含某些 ID，回傳的條目數可以少於請求數。

### `getMangaUpdates(mangas)`

每個請求條目包含漫畫 ID、Mankai 目前已知的最新章節，以及在該漫畫存在本機閱讀進度時的可選 `progress`（包含 `chapterId`、可選的 `chapterTitle`、從 0 開始的 `chapterIndex` 以及 `chapterCount`）。此回呼讓外掛模組控制更新行為。如果希望使用 Mankai 預設的批次比較方式，請省略 `mangaUpdates` 能力。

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

例如，外掛模組可以回傳 `{ id: "completed-series", updates: false, manga: { id: "completed-series", status: 2 } }`，只更新狀態而不顯示未讀更新，也可以包含 `progress: { chapterCount: 24 }` 來更新現有閱讀進度的章節總數。

### `getDetailedManga(id)`

回傳完整的 `DetailedManga` 物件，其屬性值應可用 JSON 表示。

### `getChapter(manga, chapter)`

依閱讀順序回傳頁面圖片，型別為 `ChapterImage[]`。`manga` 是 `getDetailedManga` 回傳的完整物件，`chapter` 是所選章節物件。請使用絕對網址。Mankai 呼叫 `getImage(url)` 時會傳入 `url` 字串。

```ts
interface ChapterImage {
  url: string
  id?: string
  meta?: string
}
```

請使用在來源內唯一且穩定的 `id`。Mankai 用它識別圖片並查找快取。省略 `id` 時使用 `url`。

此範例將上游回傳的圖片網址陣列轉換為物件陣列。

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

未提供 `getImageHeaders` 時，Mankai 對封面和章節頁面呼叫此腳本。接受以下兩種結果。

1. 包含原始圖片位元組的 Base64 字串，不要包含 `data:image/...;base64,` 前綴。
2. 指定 Mankai 下載圖片所用網址和請求標頭的物件。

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

如果清單包含 `getImageHeaders`，Mankai 會使用這些標頭下載所有圖片。

```json
{
  "getImageHeaders": {
    "Referer": "https://example.com/",
    "User-Agent": "Mozilla/5.0"
  }
}
```

:::note[圖片請求優先順序]

此模式優先於 `getImage` 腳本，請求標頭同時適用於封面和章節頁面。

:::

<span id="data-types"></span>

## 資料類型

回呼結果接受以下結構，可選屬性可以省略。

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

:::note[省略的欄位]

漫畫詳細資訊中省略的 `authors`、`genres` 和 `chapters` 預設為空陣列。

:::

<span id="manga-localizations"></span>

<span id="漫畫與章節本地化"></span>

型別和選擇規則請參閱[漫畫與章節本地化](/zh-tw/api/localizations/#manga-localizations)。語言選擇不會為回呼增加參數。

<span id="genres"></span>

### 漫畫類型

當漫畫的 `genres` 包含以下預先定義的值時，Mankai 會顯示對應的本地化名稱。`genres` 中的其他字串會作為自訂類型標籤原樣顯示。

```text
action, romance, yuri, boysLove, otokonoko, schoolLife, adventure,
harem, speculativeFiction, war, suspense, fanFiction, comedy, magic, horror,
historical, sports, mature, mecha
```

<span id="statuses"></span>

### 狀態

| 名稱        | 值  |
| :---------- | :-- |
| `unknown`   | `0` |
| `onGoing`   | `1` |
| `completed` | `2` |

<span id="reading-directions"></span>

### 閱讀方向

| 名稱          | 值  |
| :------------ | :-- |
| `leftToRight` | `1` |
| `rightToLeft` | `2` |
| `vertical`    | `3` |

<span id="runtime-helpers"></span>

## 執行階段輔助函式

每個回呼模組都可以使用以下輔助函式。

### `fetch(url, options)`

同一外掛模組的 `fetch` 請求與圖片下載共用 Cookie。

請使用絕對 HTTP(S) 網址。支援以下請求選項。

```ts
interface FetchOptions {
  method?: string // Defaults to "GET"
  headers?: Record<string, string> | Headers
  body?: string
}
```

回傳的回應具有以下屬性和方法。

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

:::note[fetch 錯誤處理]

非 2xx 回應會正常完成，此時 `ok === false`，請使用 `ok` 或 `status` 處理。網路錯誤和無效網址會使 Promise 進入拒絕狀態。若回應為二進位內容，請使用 `arrayBuffer()`。

:::

### `console.log(...values)`

將訊息寫入 Mankai 的 JavaScript 外掛模組日誌。

```js
console.log('searching', query)
```

<span id="s2ttext-and-t2stext"></span>

### `s2t(text)` 與 `t2s(text)`

這些非同步輔助函式使用 OpenCC 轉換中文文字。

```js
const traditional = await s2t('简体转繁体')
const simplified = await t2s('繁體轉簡體')
```

`s2t` 將簡體中文轉換為繁體中文，`t2s` 執行反向轉換。

### `getConfigs()`

以陣列形式回傳各設定控制項的鍵和目前值，包括群組和頁面內的控制項。群組和頁面用於安排介面。請在回呼函式中呼叫 `getConfigs()`，以便每次呼叫時讀取最新設定。

```ts
interface ConfigValue {
  key: string
  value: unknown
}
```

範例：

```js
function configValue(key) {
  return getConfigs().find((config) => config.key === key)?.value
}

const username = configValue('username')
```

<span id="persistent-storage"></span>

### 永久儲存

這些輔助函式在以外掛模組 `id` 為範圍的鍵值儲存中儲存字串值。

```ts
getValue(key: string): Promise<string | null>;
setValue(key: string, value: string): Promise<void>;
removeValue(key: string): Promise<boolean>;
```

三個輔助函式都應使用 `await`。應用程式重啟和外掛模組更新後，值仍然保留。刪除外掛模組時，這些值也會刪除。

```js
const token = await getValue('token')
if (!token) {
  await setValue('token', 'new-token')
}
await removeValue('temporary-value')
```

<span id="filters"></span>

## 篩選器

在清單中使用 `listFilters` 和 `searchFilters` 宣告 Mankai 為 `getList` 和 `search` 顯示的篩選器。Mankai 會將目前啟用的篩選值以 `FilterValue[]` 陣列傳入回呼。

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

Mankai 會依各篩選器的 `defaultValue` 初始化啟用值，並省略未設定 `defaultValue` 的空篩選器（包括值為 `false` 的布林值、空的 `multiSelect` 陣列以及空的區間）。數值和區間邊界會限制在 `min` 和 `max` 之間並依 `step` 對齊。

在單一篩選器中加入 `localizations` 即可翻譯標籤和選項名稱。請參閱[篩選器本地化](/zh-tw/api/localizations/#filter-localizations)。

<span id="configuration"></span>

## 設定

透過 `configs` 宣告設定控制項與版面配置。Mankai 使用 `defaultValue` 初始化控制項，儲存使用者在來源設定中的修改，並透過 `getConfigs()` 提供目前值。未設定 `defaultValue` 的控制項在賦值前不會出現在 `getConfigs()` 中。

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

### 設定控制項

| 類型               | 值       | 選項                                                                                                                                               |
| :----------------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------- |
| `text`、`password` | 字串     | `text` 設定預留位置文字、自動大寫、自動修正和鍵盤行為。                                                                                            |
| `number`、`slider` | 數字     | `number` 設定 `min`、`max` 和 `step`。滑桿的預設範圍為 `0` 到 `1`，預設增量為 `1`。                                                                |
| `boolean`          | 布林值   | 切換開關。                                                                                                                                         |
| `select`           | 字串     | 從 `choices.values` 選擇一個值。                                                                                                                   |
| `multiSelect`      | 字串陣列 | 從 `choices.values` 選擇零個或多個不同的值。                                                                                                       |
| `editableList`     | 字串陣列 | `list.placeholder` 為新增項目的輸入欄提供預留位置文字。`list.lineLimit` 限制項目數量，也適用於 `defaultValue`。                                    |
| `color`            | 字串     | sRGB 十六進位色彩。顏色選擇器預設儲存大寫的 `#RRGGBB`。將 `color.supportsOpacity` 設為 `true` 後，會儲存為 `#RRGGBBAA`。輸入時可以省略開頭的 `#`。 |

`select` 和 `multiSelect` 的 `choices.values` 至少要有一個字串，且值不得重複。可透過 `choices.names` 為各值指定顯示標籤。預設值必須取自已宣告的選項。指定 `list.lineLimit` 時須使用正整數。`text.keyboardType` 和 `text.returnKeyType` 分別使用 `UIKeyboardType` 和 `UIReturnKeyType` 的 `0` 到 `12` 的整數值。

### 版面配置和顯示條件

每個項目都需要非空白的 `key` 和字串 `name`。整個設定樹的鍵應保持唯一。`group` 可以包含控制項和頁面。若不需要群組標題，可將 `name` 設為空字串。`group.footer` 顯示在群組項目下方。`page` 需要非空白名稱，且只能包含群組。頁面圖示可使用 SF Symbols 符號和十六進位背景色，也可使用不含憑證、查詢字串和片段的絕對 HTTP(S) 圖片網址。群組和頁面應省略 `defaultValue`。

任何項目都可透過 `visibility.requiresTrue` 或 `visibility.requiresFalse` 參照布林控制項的鍵。同時指定兩項時，須使用不同的鍵，且兩個條件都符合時才顯示該項目。隱藏的控制項會保留目前值。

在各項目中加入 `localizations` 即可翻譯標籤。請參閱[設定本地化](/zh-tw/api/localizations/#configuration-localizations)。

:::note[透過 URL 覆寫設定]

透過 URL 匯入外掛模組時，與控制項鍵相符的查詢參數會覆寫其預設值，包括群組和頁面內的控制項。參數值會去除前後空白。布林值將 `true`（不區分大小寫）和 `1` 視為真。數字和滑桿會解析有限數值，忽略無法解析的值。對於 `multiSelect` 和 `editableList`，請傳入百分比編碼的 JSON 字串陣列。無法解析為陣列的非空值會變成單一項目的陣列，空值會變成 `[]`。文字、密碼、單選值和色彩保留為字串。

:::

## 冷卻時間

冷卻時間以毫秒為單位。

```ts
interface Cooldown {
  default?: number
  getImage?: number
  getImageConcurrency?: number
}
```

| 欄位                  | 說明                                                       |
| :-------------------- | :--------------------------------------------------------- |
| `default`             | 搜尋、清單、詳細資訊和章節請求等非圖片操作之間的最小間隔。 |
| `getImage`            | 圖片請求之間的最小間隔，圖片請求與其他操作分開排程。       |
| `getImageConcurrency` | 同時進行的圖片請求數量上限，小於 `1` 的值表示不設定限制。  |

使用這些欄位遵守內容源的請求頻率限制，例如：

```json
{
  "cooldown": {
    "default": 500,
    "getImage": 100,
    "getImageConcurrency": 2
  }
}
```
