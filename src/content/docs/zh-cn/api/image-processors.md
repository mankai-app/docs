---
title: 图片处理器 API
description: 构建 Mankai 远程 HTTP 图片处理器和自定义 Core ML 模型条目的 API 规范。
---

本规范定义 Mankai 使用的远程 HTTP 图片处理器和自定义 Core ML 模型条目。两者均在**设置 → 图片处理**中配置。

应用中的设置和使用方法请参阅[图片处理](/zh-cn/guides/image-processing/)。

## 远程图片处理器

用户在**设置 → 图片处理**中添加服务器基础网址。Mankai 读取处理器元数据、显示服务器定义的配置字段，并在处理器启用时将阅读器中的每张图片发送到服务器。

<span id="endpoints"></span>

### 端点

| 方法   | 路径            | 认证 | 用途                   |
| :----- | :-------------- | :--- | :--------------------- |
| `GET`  | `/`             | 无需 | 返回处理器元数据和配置 |
| `POST` | `/process`      | 可选 | 处理一张图片           |
| `POST` | `/auth/login`   | 无需 | 启用认证时登录         |
| `POST` | `/auth/refresh` | 无需 | 刷新访问令牌           |

用户输入的网址是基础网址。例如输入 `https://images.example.com/mankai` 后，处理端点为 `https://images.example.com/mankai/process`。

<span id="processor-information"></span>

### 处理器信息（`GET /`）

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

### 图片处理（`POST /process`）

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

### 认证（可选）

将 `authenticationEnabled` 设为 `true`，即可让 `POST /process` 要求 JWT Bearer 认证。Mankai 会显示用户名和密码字段，并使用[默认密码登录的令牌流程](/zh-cn/api/http-api/#authentication-optional)。

#### `POST /auth/login`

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

#### `POST /auth/refresh`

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

<span id="core-ml-models"></span>

## Core ML 模型

Mankai 支持运行自定义的设备端 Core ML 图片模型。用户可在**设置 → 图片处理 → + → Core ML** 中输入元数据网址或粘贴 JSON，或将模型文件夹放入 Mankai 的 `models` 文件夹中以添加条目。

### 模型元数据

自定义 Core ML 条目是一个符合 `CoreMLModelMetadata` 结构的单个 JSON 对象。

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

| 字段            | 必填 | 说明                                                                                                                                   |
| :-------------- | :--- | :------------------------------------------------------------------------------------------------------------------------------------- |
| `id`            | 是   | 稳定唯一的模型标识符，同时用作 Mankai `models` 文件夹下的子文件夹名称。                                                                |
| `type`          | 否   | 默认为 `general`。设为 `upscale` 会显示**图片放大灵敏度**设置并跳过已足够适配屏幕的图片。`general` 会处理每一页，没有额外配置。        |
| `name`          | 否   | 显示在处理器列表中的名称。未提供时回退为 `id`。                                                                                        |
| `description`   | 否   | 显示在处理器列表中的简短说明。                                                                                                         |
| `localizations` | 否   | 按语言标签索引的 `name` 和 `description` 翻译映射。请参阅[Core ML 模型本地化](/zh-cn/api/localizations/#core-ml-model-localizations)。 |
| `contextPixel`  | 否   | 每个图块周围的重叠宽度（以输入像素为单位）。默认为 `16`。                                                                              |
| `speed`         | 否   | 相对速度标签（`fast`、`medium` 或 `slow`），在模型列表中以标签形式显示。                                                               |
| `mlpackage`     | 否   | 模型文件夹内以及 ZIP 归档根目录中的 `.mlpackage` 目录名。必须以 `.mlpackage` 结尾，默认为 `<id>.mlpackage`。                           |
| `downloadUrl`   | 否   | ZIP 归档的 HTTP 或 HTTPS 网址，归档根目录须直接包含 `.mlpackage` 目录。当模型尚未保存在设备上时必填。                                  |

### 模型要求

- **包格式**：提供 Core ML `.mlpackage` 包。
- **单图像输入与输出**：模型必须只声明一个 `image` 类型的输入和一个 `image` 类型的输出，且两者都具有固定的正宽度和正高度。彩色和灰度输入均受支持。
- **输出缩放**：缩放倍率会根据模型的输入与输出尺寸自动推断。

### 打包与安装

将 `.mlpackage` 目录直接压缩为 ZIP 归档，使其位于归档根目录且不包含额外的外层目录。将该归档托管在返回 `2xx` 状态码的 HTTP 或 HTTPS 网址，并将该网址填写到 `downloadUrl`。Mankai 会在首次使用时按需下载模型。

如需不通过下载网址直接在本地安装，请通过“文件”应用将 `<mlpackage>` 放入 Mankai 文件夹下的 `models/<id>/`。可在同一目录中放入包含 `CoreMLModelMetadata` 的 `model.json` 以提供元数据。如果省略 `model.json`，Mankai 会查找 `<id>.mlpackage` 并以文件夹名作为 `id`。

### 添加自定义条目

- **URL**：在返回 `2xx` 状态码的 HTTP 或 HTTPS 网址提供单个 `CoreMLModelMetadata` JSON 对象。在 Mankai 的自定义 Core ML 界面选择 **URL** 并输入该网址。
- **JSON**：在自定义 Core ML 界面选择 **JSON** 并粘贴单个 `CoreMLModelMetadata` JSON 对象。
- **本地文件夹**：通过“文件”应用将 `<id>` 文件夹复制到 Mankai 的 `models` 文件夹中，该模型会带**本地**标签显示在 **Core ML** 列表下。

:::note[处理失败]

如果下载或处理失败，Mankai 会保留未经处理的阅读器图片。

:::
