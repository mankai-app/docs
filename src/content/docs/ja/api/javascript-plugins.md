---
title: JavaScript プラグイン
description: JavaScript ソースの JSON マニフェスト、コールバック、認証、実行環境の補助関数、設定、リクエスト間隔のリファレンスです。
sidebar:
  order: 2
---

この仕様は、オンラインのソースから [Mankai](https://github.com/mankai-app/mankai) に漫画を提供するプラグインの JSON 形式と JavaScript API を説明します。

JavaScript プラグインは読み取り専用のソースです。Mankai は URL または貼り付けられた JSON からマニフェストを読み込みます。

JavaScript ソースプラグインの作成には、[mankai-app/plugin](https://github.com/mankai-app/plugin) テンプレートを利用できます。

:::caution[信頼できるプラグイン]

プラグインはネットワークリクエストを送信し、アプリのプラグイン実行環境で任意の JavaScript を実行できるため、信頼できるものだけをインストールしてください。

:::

## マニフェスト

マニフェストは JSON オブジェクトです。デコーダーが必須とするフィールドは `id` だけですが、利用する操作に必要なコールバックスクリプトも用意する必要があります。

JSON エディターで検証や補完を利用するには、マニフェストの最上位に `"$schema": "https://mankai.app/js-plugin.schema.json"` を指定します。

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

<span id="ソースメタデータのローカライズ"></span>

### メタデータのフィールド

| フィールド        | 型                                   | 説明                                                                                                                        |
| :---------------- | :----------------------------------- | :-------------------------------------------------------------------------------------------------------------------------- |
| `id`              | `string`                             | 変更されない、全体で一意なプラグイン識別子です。永続ストレージの保存範囲の識別にも使います。                                |
| `name`            | `string`                             | 表示名です。省略すると ID を使います。                                                                                      |
| `version`         | `string`                             | アプリに表示され、更新の比較に使われるプラグインのバージョンです。                                                          |
| `description`     | `string`                             | ソース設定に表示する短い説明です。                                                                                          |
| `authors`         | `string[]`                           | プラグインの作者です。既定値は `[]` です。                                                                                  |
| `repository`      | `string`                             | ソースコードまたはプロジェクトの URL です。                                                                                 |
| `icon`            | `string`                             | ソースのカスタムアイコンを指定する HTTP(S) URL です。                                                                       |
| `homePage`        | `string`                             | ソースのウェブサイトの HTTP(S) URL です。ウェブサイトへのリンクには `repository` より優先して使われます。                   |
| `updatesUrl`      | `string`                             | 更新確認に使うマニフェストの URL です。                                                                                     |
| `listFilters`     | `Filter[]`                           | `getList` で提供するフィルターです。既定値は `[]` です。[フィルター](#filters)を参照してください。                          |
| `searchFilters`   | `Filter[]`                           | `search` で提供するフィルターです。既定値は `[]` です。[フィルター](#filters)を参照してください。                           |
| `scripts`         | `Record<string, string>`             | 下記のスクリプト名をキーとする JavaScript ソースです。未知のキーは無視されます。                                            |
| `authentication`  | `Authentication`                     | 任意のログイン方式。                                                                                                        |
| `configs`         | `Config[]`                           | ユーザーが変更でき、スクリプトから参照できる設定です。既定値は `[]` です。                                                  |
| `getImageHeaders` | `Record<string, string>`             | 指定すると、Mankai はこのヘッダーを使って画像を取得し、`getImage` を省略します。                                            |
| `cooldown`        | `Cooldown`                           | 任意のリクエスト間隔と画像の同時取得数の制限です。                                                                          |
| `capabilities`    | `PluginCapability[]`                 | プラグインが対応する操作です。                                                                                              |
| `localizations`   | `Record<string, PluginLocalization>` | 言語タグごとのソースメタデータの上書きです。[ローカライズ](/ja/api/localizations/#source-localizations)を参照してください。 |

### スクリプトの形式

各スクリプトの値は、関数をデフォルトエクスポートする自己完結型の ECMAScript モジュールを含む文字列です。関数は同期でも非同期でも構いません。Mankai は結果を待ちます。

```js
export default async function isOnline() {
  const response = await fetch('https://example.com/')
  return response.ok
}
```

ローカルの依存関係は、マニフェストに含める前に各コールバックモジュールにバンドルしてください。

モジュールレベルの変数は、同じコールバックの呼び出し間で値を保持できます。複数のコールバックで共有するデータやアプリの再起動後も必要なデータには、[永続ストレージ](#persistent-storage)を使ってください。

:::caution[コールバックのエラー]

スクリプトの欠落、モジュールの読み込み失敗、無効なデフォルトエクスポートは、該当するコールバックの呼び出し時にエラーになります。プラグインが宣言する各機能に対応するコールバックを用意してください。画像の取得には `getImageHeaders` も使えます。

:::

<span id="authentication"></span>

## 認証

マニフェストの `authentication` を設定すると、Mankai にログイン操作が表示されます。ログインが不要なソースでは省略します。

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

`basic` はユーザー名とパスワードの入力欄を表示します。`useEmail: true` を指定すると、最初の欄が**メールアドレス**になります。`web` ではログインページの絶対 HTTP(S) URL を指定します。

`oauth` では、`url` と、必要な場合は `tokenUrl` に絶対 HTTP(S) URL を指定します。[OAuth の設定](/ja/api/http-api/#oauth)を参照してください。

選択した方式のログインスクリプトと、セッションを扱う 2 つのスクリプトを用意します。各スクリプトには、他のコールバックと同じエクスポート形式を使ってください。

| スクリプト                             | 仕様                                                                                                                                                              |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `loginBasic(identifier, password)`     | 2 つの文字列を受け取ります。ソースにログインリクエストを送り、セッションを保存して、成功時は `true`、認証情報が拒否された場合は `false` を返します。              |
| `loginWeb(cookies)`                    | アプリ内ブラウザからクッキーの配列を受け取ります。有効なセッションを確認して保存したら `true` を返してブラウザを閉じます。ログインを待つ間は `false` を返します。 |
| `loginOAuth(callbackUrl, accessToken)` | コールバック URL とアクセストークンを受け取ります。セッションを保存し、成功時は `true`、失敗時は `false` を返します。                                             |
| `isLoggedIn()`                         | 有効なセッションがあるかを真偽値で返します。Mankai はこの値を認証状態の表示に使います。                                                                           |
| `logout()`                             | ソースのセッションを消去します。Mankai は実行後に `isLoggedIn()` が `false` を返すことを確認します。                                                              |

Mankai はブラウザのクッキーが変わるたびに確認します。最初の配列は空の場合もあります。ログイン URL またはマニフェストの元の `homePage` とドメインが一致する、期限内のクッキーが配列に含まれます。Secure 属性付きのクッキーは HTTPS の場合に渡されます。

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

セッションの保存、有効期限、リクエストヘッダーはプラグインが管理します。[永続ストレージ](#persistent-storage) を使うとコールバック間でセッションを共有できます。`fetch` の呼び出しや認証が必要な画像を取得する `getImage` コールバックには、必要な認証情報を付けてください。セッションごとに画像のヘッダーが変わる場合は `getImageHeaders` を省略し、Mankai が `getImage` を呼び出せるようにします。

## コールバックスクリプト

:::note[既定の機能]

`capabilities` を省略すると、Mankai は `onlineCheck`、`suggestions`、`list`、`search`、`mangaDetails`、`batchMangas`、`chapter`、`image` を有効にします。プラグインが `getMangaUpdates` を提供する場合は、実装する操作とともに `mangaUpdates` を明示的に指定してください。

:::

:::note[更新確認]

`batchMangas` または `mangaUpdates` を持つプラグインは、ライブラリの更新確認に対応できます。専用の `getMangaUpdates` コールバックで、どの漫画を更新ありとするかをプラグイン側で制御する場合は、`mangaUpdates` を含めます。Mankai の標準動作を使う場合は、`mangaUpdates` を含めません。標準動作では `getMangas` を呼び出し、返されたメタデータでローカルの情報を更新し、最新チャプターを保存済みの情報と比較します。この動作には `batchMangas` が必要です。

:::

キーと関数シグネチャは次のとおりです。

| キー               | 関数シグネチャ                 | 戻り値                                                               |
| :----------------- | :----------------------------- | :------------------------------------------------------------------- |
| `isOnline`         | `isOnline()`                   | `boolean`                                                            |
| `getSuggestion`    | `getSuggestion(query)`         | `string[]`                                                           |
| `search`           | `search(query, page, filters)` | `Manga[]`                                                            |
| `getList`          | `getList(page, filters)`       | `Manga[]`                                                            |
| `getMangas`        | `getMangas(ids)`               | `Manga[]`                                                            |
| `getMangaUpdates`  | `getMangaUpdates(mangas)`      | 更新フラグ・メタデータの差分・進捗更新を含む `MangaUpdateResponse[]` |
| `getDetailedManga` | `getDetailedManga(id)`         | `DetailedManga`                                                      |
| `getChapter`       | `getChapter(manga, chapter)`   | `ChapterImage[]`                                                     |
| `getImage`         | `getImage(url)`                | Base64 画像データ、または画像プロキシリクエストのオブジェクト        |

各引数と戻り値の詳細を以下に説明します。

### `isOnline`

ソースに接続でき、利用可能な場合は `true`、それ以外は `false` を返します。例外を投げた場合や、真偽値以外を返した場合は、プラグイン呼び出しの失敗として扱われます。

### `getSuggestion(query)`

検索候補として使える文字列の配列を返します。マニフェストのキーは単数形の `getSuggestion` です。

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

`query` に一致する漫画を検索します。`page` は 1 から始まるページ番号です。`filters` は `searchFilters` に対応する `FilterValue[]` 配列です（有効なフィルターがない場合は `[]`）。値の形式については、[フィルター](#filters)を参照してください。簡易情報を持つ `Manga` オブジェクトの配列を返します。

### `getList(page, filters)`

ソースからページ単位の一覧を返します。`page` は 1 から始まるページ番号で、`filters` は `listFilters` に対応する `FilterValue[]` 配列です（有効なフィルターがない場合は `[]`）。簡易情報を持つ `Manga` オブジェクトの配列を返します。

### `getMangas(ids)`

指定された文字列 ID に対応する、漫画の簡易オブジェクトの配列を返します。一部の ID がソースに存在しなくなっている場合は、要求数より少ない項目を返しても構いません。

### `getMangaUpdates(mangas)`

各リクエスト項目には、漫画の ID と、Mankai が現在把握している最新チャプターが含まれます。保存済みの読書進捗がある場合は、現在のチャプター情報を含む `progress`（`chapterId`、任意の `chapterTitle`、0 始まりの `chapterIndex`、`chapterCount`）も含まれます。このコールバックで、プラグイン側から更新動作を制御できます。Mankai の標準の一括比較を使う場合は、`mangaUpdates` 機能を指定しないでください。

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

`MangaUpdateResponse[]` を返します。各結果には `id` と `updates` が必要です。保存済みの漫画を更新ありとするかどうかは、`updates` フラグだけで決まります。`updates` が `false` の結果も含め、メタデータを更新したい場合は `manga` を含め、既存のデータを維持する場合は省略します。保存済みの読書進捗の `chapterIndex` や `chapterCount` を更新する場合は `progress` を含めます。

:::note[部分的な更新]

`manga` を指定する場合は `id` を含めてください。`manga` のそれ以外のプロパティは部分的な更新として扱われ、Mankai は既存のローカル漫画データに対し `null` 以外のプロパティだけを適用します（省略または `null` のプロパティは既存の値を変更しません）。`manga.latestChapter` が次回の更新確認の比較基準として保存されるのは、`updates` が `true` の場合のみです。`progress` については、対象の漫画に保存済みの読書進捗がある場合に限り、`null` 以外かつ 0 以上の `chapterIndex` および `chapterCount` を適用します（省略、`null`、または負の値は既存の値を変更しません）。レスポンスに含まれない漫画のデータは変更されません。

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

たとえば `{ id: "completed-series", updates: false, manga: { id: "completed-series", status: 2 } }` を返すと、未読の更新として表示せずに状態を更新できます。既存の読書進捗のチャプター数を更新したい場合は、`progress: { chapterCount: 24 }` を含めます。

### `getDetailedManga(id)`

JSON で表現できる値を含む完全な `DetailedManga` オブジェクトを返します。

### `getChapter(manga, chapter)`

ページ画像を読む順に `ChapterImage[]` で返します。`manga` は `getDetailedManga` が返した完全なオブジェクトで、`chapter` は選択されたチャプターのオブジェクトです。絶対 URL を使ってください。Mankai が `getImage(url)` を呼び出すときは、`url` の文字列を渡します。

```ts
interface ChapterImage {
  url: string
  id?: string
  meta?: string
}
```

画像の識別やキャッシュには、ソース内で一意かつ変わらない `id` を使います。`id` を省略した場合は `url` が使われます。

この例では、取得元が返す画像 URL の配列からオブジェクトの配列を作成します。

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

`getImageHeaders` がない場合、Mankai は表紙とチャプターのページに対してこのスクリプトを呼び出します。次のいずれかを返せます。

1. 画像のバイト列を Base64 でエンコードした文字列です。`data:image/...;base64,` の接頭辞は含めないでください。
2. Mankai が画像の取得に使う URL とヘッダーを指定するオブジェクトです。

   ```ts
   interface ImageProxyRequest {
     url: string
     headers: Record<string, string>
   }
   ```

例を示します。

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

マニフェストに `getImageHeaders` がある場合、Mankai はすべての画像を指定されたヘッダー付きで取得します。

```json
{
  "getImageHeaders": {
    "Referer": "https://example.com/",
    "User-Agent": "Mozilla/5.0"
  }
}
```

:::note[画像リクエストの優先順位]

この方式は `getImage` スクリプトより優先されます。ヘッダーは表紙とチャプターのページの両方に適用されます。

:::

## データ型

コールバックの戻り値は、以下の形式に対応しています。任意のプロパティは省略できます。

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

:::note[省略されたフィールド]

詳細な漫画情報で `authors`、`genres`、`chapters` を省略すると、空の配列になります。

:::

<span id="manga-localizations"></span>

<span id="漫画とチャプターのローカライズ"></span>

型と選択規則は、[漫画とチャプターのローカライズ](/ja/api/localizations/#manga-localizations)を参照してください。言語選択によってコールバックの引数が増えることはありません。

### ジャンル

漫画の `genres` に次の定義済みの値を含めると、Mankai はローカライズされた名前を表示します。それ以外の文字列はカスタムジャンルのラベルとしてそのまま表示されます。

```text
action, romance, yuri, boysLove, otokonoko, schoolLife, adventure,
harem, speculativeFiction, war, suspense, fanFiction, comedy, magic, horror,
historical, sports, mature, mecha
```

### 状態

| 名前        | 値  |
| :---------- | :-- |
| `unknown`   | `0` |
| `onGoing`   | `1` |
| `completed` | `2` |

### 閲覧方向

| 名前          | 値  |
| :------------ | :-- |
| `leftToRight` | `1` |
| `rightToLeft` | `2` |
| `vertical`    | `3` |

## 実行環境の補助関数

すべてのコールバックモジュールで以下の補助関数を使えます。

### `fetch(url, options)`

Mankai は、同じプラグインの `fetch` と画像のダウンロードでクッキーを共有します。

絶対 HTTP(S) URL を指定します。対応するリクエストオプションは以下のとおりです。

```ts
interface FetchOptions {
  method?: string // Defaults to "GET"
  headers?: Record<string, string> | Headers
  body?: string
}
```

返されるレスポンスには、以下のプロパティとメソッドがあります。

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

:::note[fetch のエラー処理]

`2xx` 以外のレスポンスでも Promise は成功し、`ok` が `false` になります。`ok` または `status` を使って処理してください。ネットワークエラーや無効な URL による失敗では、Promise が拒否されます。バイナリのレスポンスには `arrayBuffer()` を使ってください。

:::

### `console.log(...values)`

Mankai の JavaScript プラグインログにメッセージを出力します。

```js
console.log('searching', query)
```

### `s2t(text)` と `t2s(text)`

これらの非同期補助関数は、OpenCC を使って中国語の文字を変換します。

```js
const traditional = await s2t('简体转繁体')
const simplified = await t2s('繁體轉簡體')
```

`s2t` は簡体字から繁体字に変換し、`t2s` はその逆に変換します。

### `getConfigs()`

設定項目のキーと現在値を配列で返します。グループやページ内の設定項目も含まれます。グループとページは画面の構成に使います。呼び出しごとに最新の値を取得するには、コールバック内で `getConfigs()` を呼び出してください。

```ts
interface ConfigValue {
  key: string
  value: unknown
}
```

例を示します。

```js
function configValue(key) {
  return getConfigs().find((config) => config.key === key)?.value
}

const username = configValue('username')
```

<span id="persistent-storage"></span>

### 永続ストレージ

以下の補助関数は、プラグインの `id` ごとに分離されたキーバリューストアに文字列を保存します。

```ts
getValue(key: string): Promise<string | null>;
setValue(key: string, value: string): Promise<void>;
removeValue(key: string): Promise<boolean>;
```

3 つの補助関数すべてに `await` を使ってください。値はアプリの再起動やプラグインの更新後も保持され、プラグインを削除すると取り除かれます。

```js
const token = await getValue('token')
if (!token) {
  await setValue('token', 'new-token')
}
await removeValue('temporary-value')
```

<span id="filters"></span>

## フィルター

マニフェストの `listFilters` と `searchFilters` で、`getList` と `search` に表示するフィルターを宣言します。Mankai は有効なフィルター値を `FilterValue[]` 配列としてコールバックに渡します。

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

| 型            | 値                 | オプション                                                                                                                         |
| :------------ | :----------------- | :--------------------------------------------------------------------------------------------------------------------------------- |
| `number`      | 数値               | `number` で任意の `min`、`max`、正の `step` を指定します。                                                                         |
| `slider`      | 数値               | `number` で任意の `min`、`max`、正の `step` を指定します。既定の範囲は `0` ～ `100`、刻み幅は `1` です。                           |
| `boolean`     | 真偽値             | オンとオフを切り替えます。                                                                                                         |
| `select`      | 文字列             | `choices.values` から 1 つの値を選びます。                                                                                         |
| `multiSelect` | 文字列の配列       | `choices.values` から重複なしで 0 個以上の値を選びます。順番は `choices.values` に揃えられます。                                   |
| `range`       | `FilterRangeValue` | 片側または両側を指定できる数値範囲（`min`、`max`）です。`number` で任意の `min`、`max`、正の `step` を指定します。                 |
| `sort`        | `FilterSortValue`  | `choices.values` から 1 つの `value` を選びます。`sort.supportsDirection: true` で `ascending`（`true` / `false`）を指定できます。 |

各フィルターには空白だけではない `key` と `name` が必要です。`select`、`multiSelect`、`sort` では `choices.values` に重複しない 1 つ以上の文字列を指定し、`choices.names` で各値の表示名を指定できます。`defaultValue` を指定する場合は、フィルターの型と宣言済みのオプションに一致する必要があります。

Mankai は各フィルターの `defaultValue` で初期値を設定し、`defaultValue` のない未設定フィルター（`false` の `boolean`、空の `multiSelect` 配列、空の `range` を含む）を省略します。数値や範囲の境界は `min` と `max` の範囲に収められ、`step` に合わせて丸められます。

ラベルや選択肢の表示名を翻訳するには、各フィルターに `localizations` を追加します。[フィルターのローカライズ](/ja/api/localizations/#filter-localizations)を参照してください。

<span id="configuration"></span>

## 設定

`configs` で設定項目と画面の構成を宣言します。Mankai は `defaultValue` で設定を初期化し、ソース設定での変更を保存して、現在値を `getConfigs()` から返します。`defaultValue` のない設定項目は、値が設定されるまで `getConfigs()` から省略されます。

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

### 設定項目

| 型                 | 値           | オプション                                                                                                                                                                 |
| :----------------- | :----------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `text`、`password` | 文字列       | `text` でプレースホルダー、自動大文字入力、自動修正、キーボードの動作を指定します。                                                                                        |
| `number`、`slider` | 数値         | `number` で `min`、`max`、`step` を指定します。スライダーの既定の範囲は `0` ～ `1`、刻み幅は `1` です。                                                                    |
| `boolean`          | 真偽値       | オンとオフを切り替えます。                                                                                                                                                 |
| `select`           | 文字列       | `choices.values` から 1 つの値を選びます。                                                                                                                                 |
| `multiSelect`      | 文字列の配列 | `choices.values` から重複なしで 0 個以上の値を選びます。                                                                                                                   |
| `editableList`     | 文字列の配列 | `list.placeholder` は新しい項目の入力欄に表示されます。`list.lineLimit` は `defaultValue` を含む項目数の上限です。                                                         |
| `color`            | 文字列       | sRGB の 16 進数カラーです。通常は大文字の `#RRGGBB` で保存され、`color.supportsOpacity` が `true` の場合は `#RRGGBBAA` で保存されます。入力時の先頭の `#` は省略できます。 |

`select` と `multiSelect` の `choices.values` には、重複しない文字列を 1 つ以上指定します。`choices.names` で各値の表示名を指定できます。既定値には宣言済みの値を使います。`list.lineLimit` を指定する場合は正の整数にします。`text.keyboardType` と `text.returnKeyType` には `UIKeyboardType` と `UIReturnKeyType` の `0` ～ `12` の整数値を指定します。

### 画面構成と表示条件

各項目には空白だけではない `key` と、文字列の `name` が必要です。設定全体でキーが重複しないようにします。`group` には設定項目とページを配置できます。見出しを省くには `name` に空文字列を指定します。`group.footer` は各項目の下に表示されます。`page` には空白だけではない名前が必要で、グループのみを配置できます。アイコンには SF Symbols の名前と 16 進数の背景色、または認証情報、クエリ、フラグメントを含まない画像の絶対 HTTP(S) URL を指定できます。グループとページでは `defaultValue` を省略します。

各項目の `visibility.requiresTrue` や `visibility.requiresFalse` に真偽値の設定キーを指定できます。両方を指定する場合は異なるキーを使い、両方の条件が成立したときに表示されます。非表示になった設定項目の値は保持されます。

ラベルを翻訳するには、各項目に `localizations` を追加します。[設定のローカライズ](/ja/api/localizations/#configuration-localizations)を参照してください。

:::note[URL による設定の上書き]

URL からプラグインをインポートするときは、キーが一致するクエリパラメーターで、グループやページ内の設定項目も含めて既定値を上書きできます。値の前後の空白は取り除かれます。真偽値では `true`（大文字・小文字を区別しない）と `1` が真になります。数値とスライダーは有限の数値として解析され、解析できない値は無視されます。`multiSelect` と `editableList` には JSON の文字列配列をパーセントエンコードして渡します。配列として解析できない空でない値は 1 要素の配列になり、空の値は `[]` になります。テキスト、パスワード、単一選択、色は文字列のままです。

:::

## リクエスト間隔と同時実行数

間隔の値はミリ秒単位です。

```ts
interface Cooldown {
  default?: number
  getImage?: number
  getImageConcurrency?: number
}
```

| フィールド            | 説明                                                                             |
| :-------------------- | :------------------------------------------------------------------------------- |
| `default`             | 検索、一覧、詳細、チャプターの取得など、画像以外の操作の最小間隔です。           |
| `getImage`            | 画像リクエストの最小間隔です。画像はほかの操作とは別にスケジュールされます。     |
| `getImageConcurrency` | 同時に処理できる画像リクエストの最大数です。`1` 未満の値では制限を設定しません。 |

これらのフィールドを使い、ソースのレート制限を守ってください。例を示します。

```json
{
  "cooldown": {
    "default": 500,
    "getImage": 100,
    "getImageConcurrency": 2
  }
}
```
