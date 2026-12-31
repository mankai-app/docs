---
title: Editor API
description: The optional HTTP endpoints for editing manga, chapter groups, chapters, covers, and page images.
sidebar:
  order: 4
---

Implement these endpoints to support the in-app editor in [Mankai](https://github.com/mankai-app/mankai).

This API extends the [Mankai Compatible API](/api/http-api/), which defines shared types such as `Manga`, `Chapter`, `Status`, and `Genre`.

Set `editorEnabled: true` in `GET /` to advertise editor support. Return `204 No Content` on successful deletes, reorders, and image uploads.

## Manga management

### `POST /edit/manga`

Insert or update a manga entry. If the request body's `id` field is omitted, the server should generate a new ID. Otherwise, update the existing manga with that ID.

**Request body**

```ts
interface MangaRequest {
  id?: string // Omit for new manga — the server may generate its own ID.
  title?: string
  status?: Status
  readingDirection?: ReadingDirection
  description?: string
  authors: string[]
  genres: string[] // Built-in Genre values or custom genre labels
  remarks?: string
}
```

**Response — `200 OK`**

```ts
interface MangaResponse {
  id: string
}
```

### `DELETE /edit/manga/:id`

Delete a manga and all of its associated chapter groups, chapters, and images.

**Path parameters**

| Parameter | Type     | Description     |
| :-------- | :------- | :-------------- |
| `id`      | `string` | The manga's ID. |

### `POST /edit/manga/:id/cover`

Insert or update the cover image for a manga. Send the raw image bytes in the request body. The server should infer the format from the request's `Content-Type` header, such as `image/png` or `image/jpeg`.

**Path parameters**

| Parameter | Type     | Description     |
| :-------- | :------- | :-------------- |
| `id`      | `string` | The manga's ID. |

**Request body**

Raw image data, such as PNG or JPEG.

## Chapter group management

A chapter group is a named container for a set of related chapters (for example, a "Season 1" group, or chapters belonging to the same scanlation team).

:::note[Editable chapter group IDs]

For editable manga, every chapter group returned by `GET /manga/:id` must include its `id`. The app uses this ID for update and delete operations. Read-only implementations may omit chapter group IDs.

:::

### `POST /edit/chapter-group`

Insert or update a chapter group. Omit `id` to create a new group. Otherwise, update the existing group with that ID.

**Request body**

```ts
interface ChapterGroupRequest {
  id?: string // Omit to create a new chapter group.
  mangaId: string
  title: string
}
```

**Response — `200 OK`**

```ts
interface ChapterGroupUpsertResponse {
  id: string
}
```

### `DELETE /edit/chapter-group/:id`

Delete a chapter group and all of its chapters and images.

**Path parameters**

| Parameter | Type     | Description             |
| :-------- | :------- | :---------------------- |
| `id`      | `string` | The chapter group's ID. |

### `GET /edit/chapter-group/:id/chapters`

Retrieve the ordered list of chapters that belong to a chapter group.

**Path parameters**

| Parameter | Type     | Description             |
| :-------- | :------- | :---------------------- |
| `id`      | `string` | The chapter group's ID. |

**Response — `200 OK`**

```ts
type ChaptersResponse = Chapter[]

interface Chapter {
  id: string
  title?: string
  locked?: boolean
  localizations?: Record<string, ChapterLocalization>
}
```

See [Manga and chapter localizations](/api/localizations/#manga-localizations) for the `ChapterLocalization` type.

## Chapter management

### `POST /edit/chapter`

Insert or update a chapter. Omit `id` to create a new chapter. Otherwise, update the existing chapter with that ID.

**Request body**

```ts
interface ChapterUpsertRequest {
  id?: string // Omit to create a new chapter.
  title: string
  chapterGroupId: string
}
```

**Response — `200 OK`**

```ts
interface ChapterUpsertResponse {
  id: string
}
```

### `DELETE /edit/chapter/:id`

Delete a chapter and all of its associated images.

**Path parameters**

| Parameter | Type     | Description       |
| :-------- | :------- | :---------------- |
| `id`      | `string` | The chapter's ID. |

### `POST /edit/chapter/order`

Set the order of chapters within a single chapter group. Send every chapter ID in that group exactly once, from first to last.

**Request body**

```ts
type ChapterOrderRequest = string[] // Ordered list of chapter IDs
```

### `POST /edit/chapter/:id/images`

Append images to the end of a chapter in request order. Each entry in the `images` array is the image bytes encoded as Base64.

**Path parameters**

| Parameter | Type     | Description       |
| :-------- | :------- | :---------------- |
| `id`      | `string` | The chapter's ID. |

**Request body**

```ts
interface ChapterImagesRequest {
  images: string[] // Array of image data, each encoded in base64.
}
```

If an upload exceeds a size limit, return `413 Content Too Large` before appending any images from that request. Mankai splits rejected batches with multiple images and retries the smaller batches in order.

### `POST /edit/images/delete`

Delete one or more page images by identifier. For each image returned by [the chapter endpoint](/api/http-api/#get-mangaidchapterchapterid), Mankai sends the `id` when present or the full `url` string when `id` is omitted. Provide stable IDs unique within the source so the editor can identify each image.

**Request body**

```ts
type DeleteImagesRequest = string[]
```

### `POST /edit/images/order`

Set the order of page images within a single chapter. Send each image’s identifier as described above, exactly once, from first to last.

**Request body**

```ts
type ImageOrderRequest = string[]
```
