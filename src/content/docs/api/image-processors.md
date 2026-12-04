---
title: Image processor API
description: The complete remote image processor contract, including metadata, configuration, multipart requests, and authentication.
sidebar:
  order: 5
---

This specification defines the HTTP API used by Mankai remote image processors. A user adds the server's base URL in **Settings → Image Processing**. Mankai reads the processor metadata, shows the server-defined configuration fields, and sends each reader image to the server when the processor is enabled.

For setup and everyday use in the app, see [Image processing](/guides/image-processing/).

## Endpoints

| Method | Path            | Authentication | Purpose                                     |
| :----- | :-------------- | :------------- | :------------------------------------------ |
| `GET`  | `/`             | Never          | Return processor metadata and configuration |
| `POST` | `/process`      | Optional       | Process one image                           |
| `POST` | `/auth/login`   | Never          | Sign in when authentication is enabled      |
| `POST` | `/auth/refresh` | Never          | Refresh an access token                     |

The URL entered by the user is the base URL. For example, entering `https://images.example.com/mankai` makes the processing endpoint `https://images.example.com/mankai/process`.

## Processor information

### `GET /`

:::note[Public metadata endpoint]

The metadata endpoint must be available without authentication.

:::

**Response — `200 OK`**

```ts
interface ImageProcessorInfo {
  id: string // Stable server/processor identifier
  name?: string
  version?: string
  description?: string
  authors?: string[] // Default: []
  repository?: string
  authenticationEnabled?: boolean // Default: false
  configs?: Config[] // Default: []
  localizations?: Record<string, RemoteLocalization>
}

type ConfigType =
  'text' | 'password' | 'number' | 'slider' | 'boolean' | 'select' | 'color'

interface Config {
  key: string // Unique within this processor
  name: string // User-facing label or localization key
  description?: string
  type: ConfigType
  defaultValue: string | number | boolean
  options?: string[] // Used by "select"
  min?: number // Used by "slider"
  max?: number // Used by "slider"
  step?: number // Used by "slider"
  supportsOpacity?: boolean // Used by "color", defaults to false
}
```

Use `localizations` to translate processor metadata and configuration labels for the app language. See [Remote image processor localizations](/api/localizations/#remote-image-processor-localizations).

:::note[Color opacity]

`color` configuration fields use sRGB hex strings. By default, the picker is opaque and saves uppercase `#RRGGBB` values such as `"#F2E4C9"`. Set `supportsOpacity` to `true` to enable the opacity control and save `#RRGGBBAA` values. The leading `#` is optional on input.

:::

Example:

```json
{
  "id": "com.example.manga-denoise",
  "name": "Manga Denoise",
  "version": "1.0.0",
  "description": "Removes scan noise while preserving line art.",
  "authors": ["Example Lab"],
  "repository": "https://example.com/manga-denoise",
  "authenticationEnabled": false,
  "configs": [
    {
      "key": "strength",
      "name": "Strength",
      "description": "Higher values remove more noise.",
      "type": "slider",
      "defaultValue": 0.5,
      "min": 0,
      "max": 1,
      "step": 0.1
    },
    {
      "key": "preserveText",
      "name": "Preserve text",
      "type": "boolean",
      "defaultValue": true
    }
  ]
}
```

## Image processing

### `POST /process`

The request uses `multipart/form-data` so the image remains binary. It contains exactly these named parts:

| Part      | Content type       | Value                                           |
| :-------- | :----------------- | :---------------------------------------------- |
| `image`   | `image/png`        | The current pipeline image as a PNG file        |
| `configs` | `application/json` | All current server-defined configuration values |
| `context` | `application/json` | The reader display size in logical points       |

`configs` uses the same key/value shape as the JavaScript plugin configuration API:

```ts
interface ConfigValue {
  key: string
  value: string | number | boolean
}

type ConfigValues = ConfigValue[]
```

Example `configs` part:

```json
[
  { "key": "strength", "value": 0.8 },
  { "key": "preserveText", "value": true }
]
```

The `context` part has this shape:

```ts
interface ProcessContext {
  pointSize: {
    width: number
    height: number
  }
}
```

The server must return the processed image directly with a `2xx` status and an `image/*` `Content-Type`. PNG, JPEG, WebP, HEIF, and any other image format supported by the client platform are allowed. The response is passed to the next configured image processor, so the server should preserve enough resolution and image quality for subsequent processing and reading.

:::note[Processing failures]

For non-`2xx` responses, a short plain-text or JSON error body may be returned. Mankai treats the processing attempt as failed and keeps the unprocessed reader image available.

:::

## Authentication (optional)

Set `authenticationEnabled` to `true` to require JWT bearer authentication for `POST /process`. Mankai shows username and password fields and uses the [default password token flow](/api/http-api/#authentication-optional).

### `POST /auth/login`

**Request body**

```json
{
  "username": "user",
  "password": "secret"
}
```

**Response — `200 OK`**

```json
{
  "refreshToken": "long-lived refresh token"
}
```

Mankai immediately exchanges the nonempty `refreshToken` at `POST /auth/refresh` to obtain an access token.

### `POST /auth/refresh`

**Request body**

```json
{
  "refreshToken": "long-lived refresh token"
}
```

**Response — `200 OK`**

```json
{
  "accessToken": "new short-lived JWT"
}
```

:::note[Authentication behavior]

Return a nonempty `accessToken` and optionally a new `refreshToken` if it rotates. Mankai sends `Authorization: Bearer <accessToken>` with `POST /process`. On `401` or `403`, it refreshes the token and retries the multipart request once. If refresh returns `401` or `403`, Mankai attempts to sign in again with the configured credentials. Serve metadata, login, and refresh without requiring a bearer token.

When `authenticationEnabled` is omitted or `false`, the authentication endpoints are not required and Mankai sends `POST /process` without an `Authorization` header.

:::
