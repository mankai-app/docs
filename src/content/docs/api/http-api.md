---
title: Mankai Compatible API
description: Implement the compatible server API used by Mankai's HTTP plugin for authentication, manga, chapter images, library updates, search, and suggestions.
sidebar:
  order: 3
---

To let [Mankai](https://github.com/mankai-app/mankai)'s HTTP plugin interact with your server, implement the compatible API described below. Match the endpoint paths, request bodies, and response formats for the operations your server supports.

For an example implementation, see [mankai-app/server](https://github.com/mankai-app/server).

Users connect to your server by adding a **Mankai Compatible** source in **Settings → Sources**. See [source setup](/guides/sources/#add-a-source) for the app configuration steps.

To support the in-app editor, also implement the [Editor API](/api/editor-api/).

## Server information

### `GET /`

Retrieve information about the server. This endpoint must be accessible before sign-in so Mankai can discover the authentication method.

**Response — `200 OK`**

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

`default` is the optional minimum delay between non-image plugin calls, expressed in milliseconds. `getImage` configures a separate minimum delay between image calls. `getImageConcurrency` optionally limits the number of concurrent image requests.

`listFilters` and `searchFilters` declare the filters Mankai shows for `GET /manga` and `GET /search`. See [Filters](#filters) for the filter schema and value encoding.

The optional `localizations` map overrides source metadata for the app language. See [Source metadata localizations](/api/localizations/#source-localizations) for fallback rules and supported fields.

:::note[Capabilities and update checks]

When `capabilities` is omitted, Mankai enables `onlineCheck`, `suggestions`, `list`, `search`, `mangaDetails`, `batchMangas`, `chapter`, and `image`. Include `mangaUpdates` explicitly alongside the operations you implement if the server provides `POST /manga/updates`.

Plugins with either `batchMangas` or `mangaUpdates` can participate in library update checks. Include `mangaUpdates` when the server should control which manga are marked as updated through `POST /manga/updates`. Exclude `mangaUpdates` to use Mankai's default behavior, which calls `POST /manga`, refreshes the returned metadata, and compares the returned latest chapters. The default behavior requires `batchMangas`.

:::

## Authentication (optional)

Set `authentication` in `GET /` to advertise how users sign in. Omit the field for a public source.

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

Login URLs can be absolute HTTP(S) URLs or relative to the API base URL, which Mankai treats as a directory. For a base URL of `https://example.com/api/`, `auth/login` resolves to `https://example.com/api/auth/login` and `/login` resolves to `https://example.com/login`.

### Password sign-in (`basic`)

Mankai exchanges a username and password for bearer tokens. Set `useEmail: true` to show an email field and send `email` in the login request.

#### `POST /auth/login`

Mankai posts to `auth/login` under the API base URL by default. Set `authentication.url` to use a different login endpoint. Accept an `application/json` body with `password` and either `username` (the default) or `email` (when `useEmail` is `true`).

**Request body**

```ts
type LoginRequest =
  { username: string; password: string } | { email: string; password: string }
```

**Response — `200 OK`**

```ts
interface LoginResponse {
  refreshToken: string
}
```

Mankai uses the nonempty `refreshToken` to call `POST /auth/refresh` immediately after login. Any `accessToken` returned by the login endpoint is optional.

#### `POST /auth/refresh`

Exchange a valid refresh token for a new access token. Mankai always sends this JSON request to `auth/refresh` under the API base URL.

**Request body**

```ts
interface RefreshRequest {
  refreshToken: string
}
```

**Response — `200 OK`**

```ts
interface RefreshResponse {
  accessToken: string
  refreshToken?: string
}
```

Return a nonempty `accessToken`. To rotate the refresh token, return a new nonempty `refreshToken`. Otherwise Mankai keeps the previous one.

Mankai sends `Authorization: Bearer <accessToken>` with authenticated API requests. On `401` or `403`, it refreshes the access token and retries the original request once. If the refresh endpoint rejects the refresh token with `401` or `403`, Mankai attempts to sign in again with the saved credentials. The login and refresh endpoints must accept requests without a bearer token.

### Web sign-in (`web`)

Set `url` to the sign-in page Mankai should open in its in-app browser. After sign-in, the site must set a session cookie named `mankai-session` by default. Set `cookieKey` when the site uses a different name.

```json
{
  "authentication": {
    "method": "web",
    "url": "/login",
    "cookieKey": "reader-session"
  }
}
```

The cookie must have a nonempty value and be valid for the API base URL. Set its domain and path to cover the API and use HTTPS for a `Secure` cookie. For example, a same-host login page can set `Path=/` for an API under `/api/`.

Mankai closes the sign-in page when it finds a matching cookie and sends that cookie with API requests. Return `401` when the session is invalid or expired so Mankai can prompt the user to sign in again.

<span id="oauth"></span>

### OAuth sign-in (`oauth`)

Set `authentication.method` to `oauth` to let users sign in with their provider in the system browser.

- `url` is the provider’s authorization URL.
- `callbackScheme` is the custom scheme in the registered redirect URI.
- Set `pkce` to `true` for authorization code sign-in or `false` if the provider returns an access token directly.
- `tokenUrl` is the provider’s token endpoint and is required when `pkce` is `true`.

The authorization and token URLs can be absolute HTTP(S) URLs or relative to the API base URL.

For all sign-in methods, use API-relative URLs or URLs under the API base for images that require the source session. Mankai fetches external image URLs separately.

## Manga

These endpoints return data about manga and their chapters. Lightweight manga entries (used in lists, search, and batch lookups) use the `Manga` type defined below. The full details endpoint returns the more detailed `MangaResponse` type.

Manga, detailed manga, chapters, and chapter groups can return `localizations`. Groups can also declare their content `language`. See [Manga and chapter localizations](/api/localizations/#manga-localizations) for the types and language selection rules. No language query parameter is added to these endpoints.

### `GET /manga`

Retrieve a paginated list of manga with optional filters declared in `listFilters`.

**Query parameters**

| Parameter | Type     | Default | Required | Description                                                                                 |
| :-------- | :------- | :------ | :------- | :------------------------------------------------------------------------------------------ |
| `page`    | `number` | `1`     | No       | The page number to retrieve.                                                                |
| `filters` | `string` | Omitted | No       | JSON-encoded `FilterValue[]` array matching `listFilters`. Omitted when no filters are set. |

**Response — `200 OK`**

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

Retrieve lightweight details for a specific list of manga. This is useful for batch lookups (for example, refreshing a user's library) where calling `GET /manga/:id` for each entry would be too slow.

**Request body**

```ts
type MangaRequest = string[] // Array of manga IDs
```

**Response — `200 OK`**

Returns the same `MangaListResponse` shape as [`GET /manga`](#get-manga).

### `POST /manga/updates`

Check a batch of manga against the latest chapters currently known by Mankai. Each request entry also includes optional local reading `progress` (`chapterId`, optional `chapterTitle`, 0-based `chapterIndex`, and `chapterCount`) when the manga has saved progress.

This endpoint lets the server control update behavior. Exclude the `mangaUpdates` capability when the server should use Mankai's default batch comparison instead.

**Request body**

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

**Response — `200 OK`**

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

Retrieve full details for a single manga, including its description, authors, genres, and all chapter groups and their chapters. Chapter groups appear in the same order as the entries in `chapters`. Chapter group titles must be unique within a manga.

**Path parameters**

| Parameter | Type     | Description     |
| :-------- | :------- | :-------------- |
| `id`      | `string` | The manga's ID. |

**Response — `200 OK`**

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

Return the chapter’s page images in reading order. Each `url` is absolute or relative to the API base URL.

**Path parameters**

| Parameter   | Type     | Description       |
| :---------- | :------- | :---------------- |
| `id`        | `string` | The manga's ID.   |
| `chapterId` | `string` | The chapter's ID. |

**Response — `200 OK`**

```ts
type ChapterResponse = ChapterImage[]

interface ChapterImage {
  url: string
  id?: string
  meta?: string
}
```

Mankai uses a stable, source-unique `id` to identify and cache an image. When `id` is omitted, Mankai uses `url`.

## Search

### `GET /search`

Search for manga with optional filters declared in `searchFilters`.

**Query parameters**

| Parameter | Type     | Default | Required | Description                                                                                   |
| :-------- | :------- | :------ | :------- | :-------------------------------------------------------------------------------------------- |
| `query`   | `string` | `null`  | Yes      | The search query string.                                                                      |
| `page`    | `number` | `1`     | No       | The page number to retrieve.                                                                  |
| `filters` | `string` | Omitted | No       | JSON-encoded `FilterValue[]` array matching `searchFilters`. Omitted when no filters are set. |

**Response — `200 OK`**

Returns the same `MangaListResponse` shape as [`GET /manga`](#get-manga).

## Filters

Use `listFilters` and `searchFilters` in `GET /` to declare the filters available for [`GET /manga`](#get-manga) and [`GET /search`](#get-search). Mankai renders a filter sheet from these definitions and sends active values in the `filters` query parameter as a JSON-encoded `FilterValue[]` array.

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

Mankai initializes active filters from each filter's `defaultValue` and omits unset filters without a `defaultValue` (including `false` booleans, empty `multiSelect` arrays, and empty ranges). Numbers and range bounds are clamped to `min` and `max` and snapped to `step`. When no filters are active, the `filters` query parameter is omitted.

Add `localizations` to a filter to translate its labels and choice names. See [Filter localizations](/api/localizations/#filter-localizations).

## Suggestions

### `GET /suggestion`

Retrieve autocomplete suggestions for a search query as the user types.

**Query parameters**

| Parameter | Type     | Default | Required | Description                              |
| :-------- | :------- | :------ | :------- | :--------------------------------------- |
| `query`   | `string` | `null`  | Yes      | The query string to get suggestions for. |

**Response — `200 OK`**

```ts
// Array of suggested manga titles.
type SuggestionResponse = string[]
```
