---
title: 编辑器 API
description: 支持 Mankai 应用内编辑器的漫画、章节组、章节和图片管理 API。
---

本规范说明服务器为支持 [Mankai](https://github.com/mankai-app/mankai) 应用内编辑器而必须实现的端点。

阅读前请先熟悉 [Mankai 兼容 API 规范](/zh-cn/api/http-api/)。本文引用的所有共享类型，如 `Manga`、`Chapter`、`Status` 和 `Genre`，都在该规范中定义。

在 `GET /` 中返回 `editorEnabled: true`，表示服务器支持编辑器。删除、排序和图片上传成功时返回 `204 No Content`。

<span id="manga-management"></span>

## 漫画管理

### `POST /edit/manga`

新增或更新漫画条目。如果请求体省略 `id` 字段，服务器应生成新 ID。否则更新该 ID 对应的现有漫画。

**请求体**

```ts
interface MangaRequest {
  id?: string // Omit for new manga — the server may generate its own ID.
  title?: string
  status?: Status
  readingDirection?: ReadingDirection
  description?: string
  authors: string[]
  genres: Genre[]
  remarks?: string
}
```

**响应 — `200 OK`**

```ts
interface MangaResponse {
  id: string
}
```

### `DELETE /edit/manga/:id`

删除漫画及其所有关联的章节组、章节和图片。

**路径参数**

| 参数 | 类型     | 说明      |
| :--- | :------- | :-------- |
| `id` | `string` | 漫画 ID。 |

### `POST /edit/manga/:id/cover`

新增或更新漫画封面。请求体应为原始图片字节，服务器应根据请求的 `Content-Type` 标头推断格式，例如 `image/png` 或 `image/jpeg`。

**路径参数**

| 参数 | 类型     | 说明      |
| :--- | :------- | :-------- |
| `id` | `string` | 漫画 ID。 |

**请求体**

原始图片数据，例如 `image/png` 或 `image/jpeg`。

<span id="chapter-group-management"></span>

## 章节组管理

章节组是带名称的相关章节集合，例如“第一季”或由同一汉化组提供的章节。

:::note[可编辑章节组的 ID]

对于可编辑漫画，`GET /manga/:id` 返回的每个章节组都必须包含 `id`。应用使用此 ID 执行更新和删除操作。只读实现可以省略章节组 ID。

:::

### `POST /edit/chapter-group`

新增或更新章节组。省略 `id` 可创建新组，否则更新该 ID 对应的现有组。

**请求体**

```ts
interface ChapterGroupRequest {
  id?: string // Omit to create a new chapter group.
  mangaId: string
  title: string
}
```

**响应 — `200 OK`**

```ts
interface ChapterGroupUpsertResponse {
  id: string
}
```

### `DELETE /edit/chapter-group/:id`

删除章节组及其所有章节和图片。

**路径参数**

| 参数 | 类型     | 说明        |
| :--- | :------- | :---------- |
| `id` | `string` | 章节组 ID。 |

### `GET /edit/chapter-group/:id/chapters`

获取属于指定章节组的有序章节列表。

**路径参数**

| 参数 | 类型     | 说明        |
| :--- | :------- | :---------- |
| `id` | `string` | 章节组 ID。 |

**响应 — `200 OK`**

```ts
type ChaptersResponse = Chapter[]

interface Chapter {
  id: string
  title?: string
  locked?: boolean
  localizations?: Record<string, ChapterLocalization>
}
```

`ChapterLocalization` 的类型请参阅[漫画与章节本地化](/zh-cn/api/localizations/#manga-localizations)。

<span id="chapter-management"></span>

## 章节管理

### `POST /edit/chapter`

新增或更新章节。省略 `id` 可创建新章节，否则更新该 ID 对应的现有章节。

**请求体**

```ts
interface ChapterUpsertRequest {
  id?: string // Omit to create a new chapter.
  title: string
  chapterGroupId: string
}
```

**响应 — `200 OK`**

```ts
interface ChapterUpsertResponse {
  id: string
}
```

### `DELETE /edit/chapter/:id`

删除章节及其所有关联图片。

**路径参数**

| 参数 | 类型     | 说明      |
| :--- | :------- | :-------- |
| `id` | `string` | 章节 ID。 |

### `POST /edit/chapter/order`

设置同一章节组内的章节顺序。按从首章到末章的顺序提交该组中的所有章节 ID，每个 ID 仅出现一次。

**请求体**

```ts
type ChapterOrderRequest = string[] // Ordered list of chapter IDs
```

### `POST /edit/chapter/:id/images`

按请求中的顺序在章节末尾追加图片。`images` 数组中的每一项都是以 Base64 编码的图片字节。

**路径参数**

| 参数 | 类型     | 说明      |
| :--- | :------- | :-------- |
| `id` | `string` | 章节 ID。 |

**请求体**

```ts
interface ChapterImagesRequest {
  images: string[] // Array of image data, each encoded in base64.
}
```

如果上传超出大小限制，请在追加该请求中的任何图片之前返回 `413 Content Too Large`。Mankai 会将被拒绝的多图请求拆分为更小的批次，并按原顺序重试。

### `POST /edit/images/delete`

按 ID 删除一张或多张页面图片。Mankai 将 [`GET /manga/:id/chapter/:chapterId`](/zh-cn/api/http-api/#get-mangaidchapterchapterid) 返回的网址中的文件名去掉扩展名后用作 ID。例如，`/image/chapter/page-01.webp` 对应的 ID 是 `page-01`。可编辑的页面图片应使用唯一且稳定的文件名主体。

**请求体**

```ts
type DeleteImagesRequest = string[]
```

### `POST /edit/images/order`

设置同一章节内的页面图片顺序。按从第一页到最后一页的顺序提交该章节中的所有图片 ID，每个 ID 仅出现一次。

**请求体**

```ts
type ImageOrderRequest = string[]
```
