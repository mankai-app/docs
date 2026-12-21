---
title: 远程图片处理器
description: 远程图片处理器的元数据、配置、图片处理与可选 JWT 认证 API。
---

本规范定义 Mankai 远程图片处理器使用的 HTTP API。用户在**设置 → 图片处理**中添加服务器基础网址。Mankai 读取处理器元数据、显示服务器定义的配置字段，并在处理器启用时将阅读器中的每张图片发送到服务器。

应用中的设置和使用方法请参阅[图片处理](/zh-cn/guides/image-processing/)。

<span id="endpoints"></span>

## 端点

| 方法   | 路径            | 认证 | 用途                   |
| :----- | :-------------- | :--- | :--------------------- |
| `GET`  | `/`             | 无需 | 返回处理器元数据和配置 |
| `POST` | `/process`      | 可选 | 处理一张图片           |
| `POST` | `/auth/login`   | 无需 | 启用认证时登录         |
| `POST` | `/auth/refresh` | 无需 | 刷新访问令牌           |

用户输入的网址是基础网址。例如输入 `https://images.example.com/mankai` 后，处理端点为 `https://images.example.com/mankai/process`。

<span id="processor-information"></span>

## 处理器信息

### `GET /`

:::note[无需认证的元数据端点]

元数据端点必须在无需认证的情况下可用。

:::

**响应 — `200 OK`**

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

`configs` 使用通用[配置格式](/zh-cn/api/javascript-plugins/#configuration)，支持嵌套的组和页面、显示条件及逐项翻译。控件键在整个处理器内应保持唯一。元数据的翻译方式请参阅[远程图片处理器本地化](/zh-cn/api/localizations/#remote-image-processor-localizations)。

<span id="image-processing"></span>

## 图片处理

### `POST /process`

请求使用 `multipart/form-data`，以保留图片的二进制形式。必须包含以下三个指定名称的部分。

| 部分      | 内容类型           | 值                                      |
| :-------- | :----------------- | :-------------------------------------- |
| `image`   | `image/png`        | 当前处理流水线中的图片，以 PNG 文件提供 |
| `configs` | `application/json` | 服务器定义的控件的覆盖值                |
| `context` | `application/json` | 阅读器显示尺寸，以逻辑点为单位          |

`configs` 是一个扁平数组，包含用户修改的控件值，以及添加处理器时通过匹配的查询参数指定的值。缺少某个键时，请使用元数据中的 `defaultValue`。组和页面内的控件也会使用自己的键。`multiSelect` 和 `editableList` 的值是字符串数组。

```ts
interface ConfigValue {
  key: string
  value: string | number | boolean | string[]
}

type ConfigValues = ConfigValue[]
```

`context` 部分采用以下结构。

```ts
interface ProcessContext {
  pointSize: {
    width: number
    height: number
  }
}
```

服务器必须直接返回处理后的图片，并使用 `2xx` 状态码和 `image/*` 类型的 `Content-Type`。允许 PNG、JPEG、WebP、HEIF 以及客户端平台支持的其他图片格式。响应会传递给下一个已配置的图片处理器，因此服务器应保留足够的分辨率和画质。

:::note[处理失败]

非 `2xx` 响应可以返回简短的纯文本或 JSON 错误体。Mankai 会将本次处理视为失败，并继续使用未经此次处理的阅读器图片。

:::

<span id="authentication-optional"></span>

## 认证（可选）

将 `authenticationEnabled` 设为 `true`，即可让 `POST /process` 要求 JWT Bearer 认证。Mankai 会显示用户名和密码字段，并使用[默认密码登录的令牌流程](/zh-cn/api/http-api/#authentication-optional)。

### `POST /auth/login`

**请求体**

```json
{
  "username": "user",
  "password": "secret"
}
```

**响应 — `200 OK`**

```json
{
  "refreshToken": "long-lived refresh token"
}
```

Mankai 会立即将非空的 `refreshToken` 发送到 `POST /auth/refresh`，以获取访问令牌。

### `POST /auth/refresh`

**请求体**

```json
{
  "refreshToken": "long-lived refresh token"
}
```

**响应 — `200 OK`**

```json
{
  "accessToken": "new short-lived JWT"
}
```

:::note[认证行为]

返回非空的 `accessToken`。如果轮换刷新令牌，可以同时返回新的 `refreshToken`。Mankai 在 `POST /process` 中发送 `Authorization: Bearer <accessToken>`。遇到 `401` 或 `403` 时，Mankai 会刷新令牌并重试一次多部分请求。如果刷新端点返回 `401` 或 `403`，Mankai 会尝试用已配置的凭据重新登录。元数据、登录和刷新端点应接受不带 Bearer 令牌的请求。

省略 `authenticationEnabled` 或将其设为 `false` 时，无需实现认证端点，Mankai 发送 `POST /process` 时也不会附带 `Authorization` 标头。

:::
