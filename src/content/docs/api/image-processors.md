---
title: Image processor API
description: Build remote HTTP image processors and custom Core ML model entries for Mankai.
sidebar:
  order: 5
---

This specification covers remote HTTP image processors and custom Core ML model entries used by Mankai. Both are configured in **Settings → Image Processing**.

For setup and everyday use in the app, see [Image processing](/guides/image-processing/).

## Remote image processors

A user adds the server's base URL in **Settings → Image Processing**. Mankai reads the processor metadata, shows the server-defined configuration fields, and sends each reader image to the server when the processor is enabled.

### Endpoints

| Method | Path            | Authentication | Purpose                                     |
| :----- | :-------------- | :------------- | :------------------------------------------ |
| `GET`  | `/`             | Never          | Return processor metadata and configuration |
| `POST` | `/process`      | Optional       | Process one image                           |
| `POST` | `/auth/login`   | Never          | Sign in when authentication is enabled      |
| `POST` | `/auth/refresh` | Never          | Refresh an access token                     |

The URL entered by the user is the base URL. For example, entering `https://images.example.com/mankai` makes the processing endpoint `https://images.example.com/mankai/process`.

### Processor information (`GET /`)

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
```

`configs` uses the shared [configuration format](/api/javascript-plugins/#configuration), including nested groups and pages, visibility rules, and per-field translations. Keep control keys unique across the processor. For processor metadata, see [Remote image processor localizations](/api/localizations/#remote-image-processor-localizations).

### Image processing (`POST /process`)

The request uses `multipart/form-data` so the image remains binary. It contains exactly these named parts:

| Part      | Content type       | Value                                        |
| :-------- | :----------------- | :------------------------------------------- |
| `image`   | `image/png`        | The current pipeline image as a PNG file     |
| `configs` | `application/json` | Stored overrides for server-defined controls |
| `context` | `application/json` | The reader display size in logical points    |

`configs` is a flat array of control values set by the user or supplied as matching query parameters when adding the processor. Use the `defaultValue` from your metadata for any missing key. Nested controls use their own keys in this array. Values for `multiSelect` and `editableList` are string arrays.

```ts
interface ConfigValue {
  key: string
  value: string | number | boolean | string[]
}

type ConfigValues = ConfigValue[]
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

### Authentication (optional)

Set `authenticationEnabled` to `true` to require JWT bearer authentication for `POST /process`. Mankai shows username and password fields and uses the [default password token flow](/api/http-api/#authentication-optional).

#### `POST /auth/login`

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

#### `POST /auth/refresh`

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

## Core ML models

Mankai can run custom on-device Core ML image models. Users add a custom entry in **Settings → Image Processing → + → Core ML** by providing a metadata URL or pasting JSON, or by placing a model folder in Mankai's `models` folder.

### Model metadata

A custom Core ML entry is a single JSON object matching `CoreMLModelMetadata`.

```ts
interface CoreMLModelMetadata {
  id: string // Stable model identifier
  type?: 'general' | 'upscale' // Default: 'general'
  name?: string
  description?: string
  localizations?: Record<string, CoreMLModelLocalization>
  contextPixel?: number // Default: 16
  speed?: 'fast' | 'medium' | 'slow'
  mlpackage?: string // Default: '<id>.mlpackage'
  downloadUrl?: string
}
```

| Field           | Required | Description                                                                                                                                                                          |
| :-------------- | :------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`            | Yes      | Stable unique identifier for the model and its subfolder name under Mankai's `models` folder.                                                                                        |
| `type`          | No       | Defaults to `general`. Set to `upscale` to show **Upscaling Sensitivity** and skip images already large enough for the display. `general` runs on every page without extra settings. |
| `name`          | No       | Display name shown in the processor list. Falls back to `id`.                                                                                                                        |
| `description`   | No       | Short description shown in the processor list.                                                                                                                                       |
| `localizations` | No       | Translated `name` and `description` entries keyed by language tag. See [Core ML model localizations](/api/localizations/#core-ml-model-localizations).                               |
| `contextPixel`  | No       | Overlap margin in input pixels around each tile. Defaults to `16`.                                                                                                                   |
| `speed`         | No       | Relative speed label (`fast`, `medium`, or `slow`) shown as a tag in the model list.                                                                                                 |
| `mlpackage`     | No       | Directory name of the `.mlpackage` bundle inside the model folder and ZIP archive root. Must end with `.mlpackage`. Defaults to `<id>.mlpackage`.                                    |
| `downloadUrl`   | No       | HTTP or HTTPS URL of a ZIP archive containing the `.mlpackage` bundle at the archive root. Required when the model is not already present on the device.                             |

### Model requirements

- **Package format**: Provide a Core ML `.mlpackage` bundle.
- **Single image input and output**: The model must declare one `image` input and one `image` output, both with fixed positive width and height. Both color and grayscale inputs are supported.
- **Output scale**: Scaling is inferred automatically from the model's input and output dimensions.

### Packaging and installation

Compress the `.mlpackage` directory into a ZIP archive with the `.mlpackage` directory at the archive root and no extra enclosing folder. Host the archive at an HTTP or HTTPS URL returning a `2xx` status and set `downloadUrl` to that URL. Mankai downloads the model on demand when it is first used.

For local installation without a download URL, place `<mlpackage>` inside `models/<id>/` in Mankai's folder in the Files app. Include `model.json` with a `CoreMLModelMetadata` object to provide metadata. If `model.json` is omitted, Mankai looks for `<id>.mlpackage` and uses the folder name as `id`.

### Adding a custom entry

- **URL**: Serve a single `CoreMLModelMetadata` JSON object at an HTTP or HTTPS URL returning a `2xx` status. In Mankai, choose **URL** in the custom Core ML screen and enter that URL.
- **JSON**: Choose **JSON** in the custom Core ML screen and paste a single `CoreMLModelMetadata` JSON object.
- **Local folder**: Copy the `<id>` folder into Mankai's `models` folder in the Files app so it appears under **Core ML** with the **Local** tag.

:::note[Processing failures]

If downloading or processing fails, Mankai keeps the unprocessed reader image available.

:::
