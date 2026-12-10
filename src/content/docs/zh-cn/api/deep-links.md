---
title: 深层链接
description: 创建用于添加来源、打开漫画详情或配置同步的 Mankai 链接。
sidebar:
  order: 7
---

Mankai 的深层链接使用 `mankai://` 协议。主机名决定应用执行的操作。

| 主机名        | 功能                         |
| ------------- | ---------------------------- |
| `add-plugins` | 预览并添加一个或多个来源。   |
| `open-manga`  | 打开漫画详情页。             |
| `setup-sync`  | 提示用户确认并应用同步配置。 |

在已安装 Mankai 的设备上打开链接。在应用内，可以通过**设置**中的**扫描二维码**扫描代码、选择二维码图片或粘贴链接。

需要对 URL 进行 Base62 编码时，按 `0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz` 的字符顺序转换完整 URL 的 UTF-8 字节。

## 添加来源

创建 **Add to Mankai** 链接，让用户预览并安装你的来源。

```text
mankai://add-plugins?<type>=<base62-url>&<type>=<base62-url>
```

每个查询参数的名称表示来源类型，值是完整来源 URL 的 Base62 编码。一个链接可包含多个参数，也可以重复同一类型。

| 参数       | 来源            | 要编码的 URL                                               | 可选的 URL 查询设置                                  |
| ---------- | --------------- | ---------------------------------------------------------- | ---------------------------------------------------- |
| `js`       | JavaScript      | [JSON 清单](/zh-cn/api/javascript-plugins/)的 URL          | 清单中声明的配置键                                   |
| `http`     | Mankai 兼容     | 返回服务器元数据的[兼容 API](/zh-cn/api/http-api/)基础 URL | `username` 或 `email`，以及 `password`（密码登录）   |
| `komga`    | Komga 服务器    | 服务器基础 URL                                             | `name`、`username`、`password`、`apiKey`、`authMode` |
| `kavita`   | Kavita 服务器   | 服务器基础 URL                                             | `name`、`username`、`password`、`apiKey`、`authMode` |
| `suwayomi` | Suwayomi 服务器 | 服务器基础 URL                                             | `name`、`username`、`password`、`authMode`           |

使用绝对 HTTP 或 HTTPS URL。文件系统来源及 SMB、FTP、SFTP、FTPS、NFS、WebDAV、OPDS 等文件共享无法通过此链接安装。

### 来源配置

先将可选配置加入来源 URL，再进行编码。`apiKey`、`authMode` 等配置键区分大小写。对于服务器来源，Mankai 会提取配置，并从服务器端点移除查询字符串、URL 中的凭据和片段。对于 JavaScript 来源，Mankai 会通过完整的清单 URL 获取内容，并应用与清单配置键匹配的查询参数。

对于使用[密码登录](/zh-cn/api/http-api/#authentication-optional)的 Mankai 兼容来源，默认使用 `username`。如果服务器元数据设置了 `useEmail: true`，请使用 `email`。使用网页登录或 OAuth 的来源以及启用认证的 JavaScript 插件可在安装后登录。打开**设置 → 来源**，选择该来源，然后使用**凭据**。

Komga 和 Kavita 的 `authMode` 支持 `password` 和 `api_key`。省略时，如果 URL 提供了非空的 `apiKey`，Mankai 会选择 `api_key`，否则选择 `password`。

:::note[Suwayomi 认证]

Suwayomi 的 `authMode` 支持 `none`、`basic_auth`、`simple_login` 和 `ui_login`，默认为 `none`。对于需要认证的服务器，请将 `authMode` 设为与服务器一致的认证模式。

:::

### 分享链接

将完整的导入 URL 用作链接元素的 `href` 或二维码文本。直接写入 HTML 时，请转义用于分隔查询参数的与号。同时提供文本链接，方便用户在同一设备上打开或粘贴。

:::caution[分享链接中的凭据]

链接或二维码中的凭据可以被接收者读取。公开链接应省略密码和 API 密钥，让用户在添加后通过**设置 → 来源**填写。

:::

### 预览与安装

Mankai 会按指定类型加载各来源。JavaScript 清单和 Mankai 兼容服务器元数据必须可访问，才能加载预览。成功加载的来源会自动选中。用户可以取消选择不需要的来源，再轻点**添加**。

无效条目会被跳过。如果没有可用条目，Mankai 会提示链接无效。未支持的类型或无法加载的来源会显示失败预览，且无法选中。

:::note[重复的来源 ID]

如果来源 ID 与已安装来源或另一个所选来源重复，Mankai 会询问用户选择**覆盖**还是**取消**。避免在同一链接中包含 ID 相同而配置不同的来源。

:::

## 打开漫画详情

```text
mankai://open-manga?<source-id>=<manga-id>
```

使用一个查询参数。名称是来源 ID，值是该来源中的漫画 ID。对两个 ID 中需要转义的字符进行百分号编码。

用户可以通过漫画详情页中的**分享**生成此链接。接收者的设备需要有相同 ID 的来源，且该来源需要支持漫画详情。

## 配置同步

```text
mankai://setup-sync?<engine>=<base62-url>
```

使用一个查询参数。名称指定同步引擎，值是包含设置的完整 HTTP 或 HTTPS URL 的 Base62 编码。

Mankai 会显示同步引擎和服务器网址供用户确认。轻点**保存配置**。如果已有同步设置，轻点**替换**。服务器设置和登录步骤见[跨设备同步](/zh-cn/guides/sync/)。

### 自定义服务器

同步服务器网址使用 `http` 参数。要在应用链接时登录，请在编码前将 `username` 和 `password` 一起加入服务器网址的查询字符串。也可以在服务器网址的用户信息部分提供这两项凭据。公开分享时请省略凭据，让用户在**设置 → 同步**中登录。

### Supabase

项目网址使用 `supabase` 参数。编码前，将可发布密钥作为 `key` 查询参数加入项目网址。应用链接后，用户可在**设置 → 同步**中选择登录提供商。
