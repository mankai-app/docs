---
title: Mankai 互換 API
description: Mankai の HTTP プラグインが認証、漫画、チャプター画像、ライブラリ更新、検索、検索候補に使用する互換サーバー API の仕様です。
sidebar:
  order: 3
---

[Mankai](https://github.com/mankai-app/mankai) の HTTP プラグインがサーバーと通信できるようにするには、以下の互換 API を実装してください。サーバーが対応する操作について、エンドポイントのパス、リクエストボディ、レスポンス形式をこの仕様に合わせます。

実装例は [mankai-app/server](https://github.com/mankai-app/server) を参照してください。

ユーザーは**設定 → ソース**から **Mankai 互換**ソースを追加してサーバーに接続します。アプリ側の設定手順は、[ソースの追加](/ja/guides/sources/#ソースを追加する)を参照してください。

> アプリ内エディターにも対応させる場合は、[エディター API](/ja/api/editor-api/)にも従う必要があります。

## サーバー情報

### `GET /`

サーバーの情報を取得します。Mankai がログイン方式を判別できるよう、このエンドポイントはログイン前にアクセスできるようにしてください。

**レスポンス — `200 OK`**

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

`default` は、画像以外のプラグイン呼び出し間に設ける最小待機時間です。省略可能で、単位はミリ秒です。`getImage` は画像の呼び出しに対して別の最小待機時間を設定します。`getImageConcurrency` を指定すると、画像リクエストの同時実行数を制限できます。

`listFilters` と `searchFilters` は、`GET /manga` と `GET /search` で Mankai が表示するフィルターを宣言します。フィルターの形式と値のエンコードについては、[フィルター](#filters)を参照してください。

任意の `localizations` マップで、アプリの言語に応じたソースメタデータを上書きできます。対応フィールドとフォールバックの規則は、[ソースメタデータのローカライズ](/ja/api/localizations/#source-localizations)を参照してください。

:::note[機能と更新確認]

`capabilities` を省略すると、Mankai は `onlineCheck`、`suggestions`、`list`、`search`、`mangaDetails`、`batchMangas`、`chapter`、`image` を有効にします。サーバーが `POST /manga/updates` を提供する場合は、実装する操作とともに `mangaUpdates` を明示的に指定してください。

`batchMangas` または `mangaUpdates` のいずれかを持つプラグインは、ライブラリの更新確認に対応できます。`POST /manga/updates` を通じて、どの漫画を更新ありとして扱うかサーバー側で制御する場合は、`mangaUpdates` を含めてください。Mankai の標準の動作を使用する場合は、`mangaUpdates` を含めないでください。標準の動作では `POST /manga` を呼び出し、返されたメタデータでローカルの情報を更新し、最新チャプターを保存済みの情報と比較します。この動作には `batchMangas` が必要です。

:::

<span id="authentication-optional"></span>

## 認証（任意）

`GET /` の `authentication` でログイン方式を指定します。公開ソースではこのフィールドを省略します。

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

ログイン URL には絶対 HTTP(S) URL、または API のベース URL からの相対 URL を指定できます。Mankai はベース URL をディレクトリとして扱います。たとえば `https://example.com/api/` に対して、`auth/login` は `https://example.com/api/auth/login`、`/login` は `https://example.com/login` になります。

### パスワードでログイン (`basic`)

Mankai はユーザー名とパスワードを Bearer トークンに交換します。`useEmail: true` を指定すると、メールアドレスの入力欄を表示し、ログインリクエストでは `email` を使用します。

#### `POST /auth/login`

既定では API のベース URL 配下の `auth/login` に送信します。別のログイン先を使用する場合は `authentication.url` を指定してください。`application/json` のボディで `password` と `username`（既定）、または `password` と `email`（`useEmail` が `true` の場合）を受け付けます。

**リクエストボディ**

```ts
type LoginRequest =
  { username: string; password: string } | { email: string; password: string }
```

**レスポンス — `200 OK`**

```ts
interface LoginResponse {
  refreshToken: string
}
```

Mankai はログイン直後に、空でない `refreshToken` を使って `POST /auth/refresh` を呼び出します。ログインレスポンスの `accessToken` は省略できます。

#### `POST /auth/refresh`

有効なリフレッシュトークンを、新しいアクセストークンに交換します。Mankai は常に API のベース URL 配下の `auth/refresh` に JSON を送信します。

**リクエストボディ**

```ts
interface RefreshRequest {
  refreshToken: string
}
```

**レスポンス — `200 OK`**

```ts
interface RefreshResponse {
  accessToken: string
  refreshToken?: string
}
```

空でない `accessToken` を返してください。リフレッシュトークンを更新する場合は、空でない新しい `refreshToken` も返します。省略すると Mankai は以前の値を使い続けます。

Mankai は認証済みの API リクエストに `Authorization: Bearer <accessToken>` を付けます。`401` または `403` を受け取ると、アクセストークンを更新し、元のリクエストを 1 回再試行します。更新先で `401` または `403` が返ると、保存済みの認証情報で再ログインを試みます。ログイン先と更新先では Bearer トークンなしのリクエストを受け付けてください。

### Web ログイン (`web`)

`url` に、Mankai のアプリ内ブラウザで開くログインページを指定します。ログイン後、サイトは既定で `mankai-session` という名前のセッションクッキーを設定します。別の名前を使う場合は `cookieKey` に指定してください。

```json
{
  "authentication": {
    "method": "web",
    "url": "/login",
    "cookieKey": "reader-session"
  }
}
```

クッキーには空でない値が必要で、API のベース URL に対して有効である必要があります。API を含むようにドメインとパスを設定し、`Secure` クッキーには HTTPS を使用します。たとえば、API が `/api/` 配下にある場合、同じホストのログインページで `Path=/` を設定できます。

Mankai は条件に合うクッキーを検出するとログインページを閉じ、そのクッキーを API リクエストに付けます。セッションが無効または期限切れの場合は `401` を返すと、ユーザーに再ログインを求めることができます。

<span id="oauth"></span>

### OAuth ログイン (`oauth`)

`authentication.method` を `oauth` に設定すると、ユーザーはシステムブラウザでプロバイダーにログインできます。

- `url` はプロバイダーの認可 URL です。
- `callbackScheme` は登録済みのリダイレクト URI のカスタムスキームです。
- 認可コードでログインする場合は `pkce` を `true` に、プロバイダーがアクセストークンを直接返す場合は `false` に設定します。
- `tokenUrl` はプロバイダーのトークンエンドポイントです。`pkce` が `true` の場合に必須です。

認可 URL とトークン URL には、絶対 HTTP(S) URL または API のベース URL からの相対 URL を指定できます。

どのログイン方式でも、ソースのセッションが必要な画像には、API からの相対 URL または API のベース URL 配下の絶対 URL を指定します。外部画像の URL は別のリクエストで取得されます。

## 漫画

これらのエンドポイントは、漫画とチャプターのデータを返します。一覧、検索、一括取得で使用する漫画の簡易データには、共通の `Manga` 型を使用します。詳細取得のエンドポイントは、より多くの情報を含む `MangaResponse` 型を返します。

漫画、詳細な漫画情報、チャプター、チャプターグループには `localizations` を返せます。グループにはコンテンツの `language` も指定できます。型と選択規則は、[漫画とチャプターのローカライズ](/ja/api/localizations/#manga-localizations)を参照してください。これらのエンドポイントに言語クエリパラメーターは追加されません。

### `GET /manga`

ページ分割された漫画の一覧を取得します。`listFilters` で宣言した任意のフィルターを指定できます。

**クエリパラメーター**

| パラメーター | 型       | 既定値 | 必須   | 説明                                                                                              |
| :----------- | :------- | :----- | :----- | :------------------------------------------------------------------------------------------------ |
| `page`       | `number` | `1`    | いいえ | 取得するページの番号です。                                                                        |
| `filters`    | `string` | 省略   | いいえ | `listFilters` に対応する JSON エンコード済みの `FilterValue[]` 配列です。未指定時は省略されます。 |

**レスポンス — `200 OK`**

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

指定した漫画の一覧について、簡易データを取得します。たとえばユーザーのライブラリを更新する際に、各作品について `GET /manga/:id` を呼び出すと時間がかかりすぎる場合など、一括取得に適しています。

**リクエストボディ**

```ts
type MangaRequest = string[] // Array of manga IDs
```

**レスポンス — `200 OK`**

[`GET /manga`](#get-manga) と同じ `MangaListResponse` 型を返します。

### `POST /manga/updates`

複数の漫画について、Mankai が現在把握している最新チャプターと比較して更新を確認します。保存済みの読書進捗がある場合は、各リクエスト項目に `progress`（`chapterId`、任意の `chapterTitle`、0 始まりの `chapterIndex`、`chapterCount`）も含まれます。

このエンドポイントでは、更新の判定をサーバー側で制御できます。Mankai の標準の一括比較を使用する場合は、`mangaUpdates` 機能を含めないでください。

**リクエストボディ**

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

**レスポンス — `200 OK`**

`MangaUpdateResponse[]` を返してください。各結果には必ず `id` と `updates` を含めます。保存済みの漫画を更新ありとするかどうかは、`updates` フラグだけで決まります。`updates` が `false` の結果も含め、メタデータを更新したい場合は `manga` を含め、既存のデータを維持する場合は省略します。保存済みの読書進捗の `chapterIndex` や `chapterCount` を更新する場合は `progress` を含めます。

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

説明、作者、ジャンル、およびチャプターグループごとにまとめたすべてのチャプターを含む、1 つの漫画の詳細情報を取得します。`chapters` の要素の順番が、チャプターグループの表示順になります。チャプターグループのタイトルは、同じ漫画の中で一意である必要があります。

**パスパラメーター**

| パラメーター | 型       | 説明             |
| :----------- | :------- | :--------------- |
| `id`         | `string` | 漫画の ID です。 |

**レスポンス — `200 OK`**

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

指定したチャプターのページ画像を読む順に返します。各 `url` には絶対 URL または API のベース URL を基準とする相対 URL を指定します。

**パスパラメーター**

| パラメーター | 型       | 説明                   |
| :----------- | :------- | :--------------------- |
| `id`         | `string` | 漫画の ID です。       |
| `chapterId`  | `string` | チャプターの ID です。 |

**レスポンス — `200 OK`**

```ts
type ChapterResponse = ChapterImage[]

interface ChapterImage {
  url: string
  id?: string
  meta?: string
}
```

画像の識別やキャッシュには、ソース内で一意かつ変わらない `id` を使います。`id` を省略した場合は `url` が使われます。

## 検索

### `GET /search`

`searchFilters` で宣言した任意のフィルターを指定して漫画を検索します。

**クエリパラメーター**

| パラメーター | 型       | 既定値 | 必須   | 説明                                                                                                |
| :----------- | :------- | :----- | :----- | :-------------------------------------------------------------------------------------------------- |
| `query`      | `string` | `null` | はい   | 検索する文字列です。                                                                                |
| `page`       | `number` | `1`    | いいえ | 取得するページの番号です。                                                                          |
| `filters`    | `string` | 省略   | いいえ | `searchFilters` に対応する JSON エンコード済みの `FilterValue[]` 配列です。未指定時は省略されます。 |

**レスポンス — `200 OK`**

[`GET /manga`](#get-manga) と同じ `MangaListResponse` 型を返します。

<span id="filters"></span>

## フィルター

`GET /` の `listFilters` と `searchFilters` で、[`GET /manga`](#get-manga) と [`GET /search`](#get-search) で利用できるフィルターを宣言します。Mankai はこれらの定義からフィルター画面を表示し、有効な値を JSON エンコードした `FilterValue[]` 配列として `filters` クエリパラメーターで送信します。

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

Mankai は各フィルターの `defaultValue` で初期値を設定し、`defaultValue` のない未設定フィルター（`false` の `boolean`、空の `multiSelect` 配列、空の `range` を含む）を省略します。数値や範囲の境界は `min` と `max` の範囲に収められ、`step` に合わせて丸められます。有効なフィルターがない場合、`filters` クエリパラメーターは省略されます。

ラベルや選択肢の表示名を翻訳するには、各フィルターに `localizations` を追加します。[フィルターのローカライズ](/ja/api/localizations/#filter-localizations)を参照してください。

## 検索候補

### `GET /suggestion`

検索文字列の入力補完候補を取得します。通常は、検索バーに入力している途中の候補表示に使用します。

**クエリパラメーター**

| パラメーター | 型       | 既定値 | 必須 | 説明                           |
| :----------- | :------- | :----- | :--- | :----------------------------- |
| `query`      | `string` | `null` | はい | 候補を取得する検索文字列です。 |

**レスポンス — `200 OK`**

```ts
// Array of suggested manga titles.
type SuggestionResponse = string[]
```
