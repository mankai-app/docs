---
title: 深層連結
description: 建立用於新增來源、開啟漫畫詳細資訊或設定同步的 Mankai 連結。
sidebar:
  order: 7
---

Mankai 的深層連結使用 `mankai://` 協定。主機名稱決定應用程式執行的操作。

| 主機名稱      | 功能                           |
| ------------- | ------------------------------ |
| `add-plugins` | 預覽並新增一個或多個來源。     |
| `open-manga`  | 開啟漫畫詳細資訊頁面。         |
| `setup-sync`  | 提示使用者確認並套用同步設定。 |

在已安裝 Mankai 的裝置上開啟連結。在應用程式內，可以透過**設定**中的**掃描 QR 碼**掃描代碼、選擇 QR 碼圖片或貼上連結。

需要對 URL 進行 Base62 編碼時，依照 `0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz` 的字元順序轉換完整 URL 的 UTF-8 位元組。

## 新增來源

建立 **Add to Mankai** 連結，讓使用者預覽並安裝你的來源。

```text
mankai://add-plugins?<type>=<base62-url>&<type>=<base62-url>
```

每個查詢參數的名稱表示來源類型，值是完整來源 URL 的 Base62 編碼。一個連結可包含多個參數，也可以重複同一類型。

| 參數       | 來源            | 要編碼的 URL                                                 | 可選的 URL 查詢設定                                  |
| ---------- | --------------- | ------------------------------------------------------------ | ---------------------------------------------------- |
| `js`       | JavaScript      | [JSON 清單](/zh-tw/api/javascript-plugins/)的 URL            | 清單中宣告的設定鍵                                   |
| `http`     | Mankai 相容     | 傳回伺服器中繼資料的[相容 API](/zh-tw/api/http-api/)基礎 URL | `username` 或 `email`，以及 `password`（密碼登入）   |
| `komga`    | Komga 伺服器    | 伺服器基礎 URL                                               | `name`、`username`、`password`、`apiKey`、`authMode` |
| `kavita`   | Kavita 伺服器   | 伺服器基礎 URL                                               | `name`、`username`、`password`、`apiKey`、`authMode` |
| `suwayomi` | Suwayomi 伺服器 | 伺服器基礎 URL                                               | `name`、`username`、`password`、`authMode`           |

使用絕對 HTTP 或 HTTPS URL。檔案系統來源及 SMB、FTP、SFTP、FTPS、NFS、WebDAV、OPDS 等檔案共用無法透過此連結安裝。

### 來源設定

先將可選設定加入來源 URL，再進行編碼。`apiKey`、`authMode` 等設定鍵區分大小寫。對於伺服器來源，Mankai 會擷取設定，並從伺服器端點移除查詢字串、URL 中的憑證和片段。對於 JavaScript 來源，Mankai 會透過完整的清單 URL 取得內容，並套用與清單設定鍵相符的查詢參數。

對於使用[密碼登入](/zh-tw/api/http-api/#authentication-optional)的 Mankai 相容來源，預設使用 `username`。若伺服器中繼資料設有 `useEmail: true`，請使用 `email`。使用網頁登入或 OAuth 的來源以及啟用驗證的 JavaScript 外掛模組可在安裝後登入。開啟**設定 → 來源**，選取該來源，再使用**憑證**。

Komga 和 Kavita 的 `authMode` 支援 `password` 和 `api_key`。省略時，若 URL 提供非空的 `apiKey`，Mankai 會選用 `api_key`，否則選用 `password`。

:::note[Suwayomi 驗證]

Suwayomi 的 `authMode` 支援 `none`、`basic_auth`、`simple_login` 和 `ui_login`，預設為 `none`。對於需要驗證的伺服器，請將 `authMode` 設為與伺服器一致的驗證模式。

:::

### 分享連結

將完整的匯入 URL 用作連結元素的 `href` 或 QR 碼文字。直接寫入 HTML 時，請將分隔查詢參數的 & 符號跳脫。同時提供文字連結，方便使用者在同一裝置上開啟或貼上。

:::caution[分享連結中的憑證]

連結或 QR 碼中的憑證可以被接收者讀取。公開連結應省略密碼和 API 金鑰，讓使用者在新增後透過**設定 → 來源**填寫。

:::

### 預覽與安裝

Mankai 會按指定類型載入各來源。JavaScript 清單和 Mankai 相容伺服器中繼資料必須可存取，才能載入預覽。成功載入的來源會自動選取。使用者可以取消選取不需要的來源，再點一下**新增**。

無效項目會被略過。如果沒有可用項目，Mankai 會提示連結無效。未支援的類型或無法載入的來源會顯示失敗預覽，且無法選取。

:::note[重複的來源 ID]

如果來源 ID 與已安裝來源或另一個所選來源重複，Mankai 會詢問使用者選擇**覆寫**還是**取消**。避免在同一連結中包含 ID 相同而設定不同的來源。

:::

## 開啟漫畫詳細資訊

```text
mankai://open-manga?<source-id>=<manga-id>
```

使用一個查詢參數。名稱是來源 ID，值是該來源中的漫畫 ID。請對兩個 ID 中需要跳脫的字元進行百分比編碼。

使用者可以透過漫畫詳細資訊頁面中的**共用**產生此連結。接收者的裝置需要有相同 ID 的來源，且該來源需支援漫畫詳細資訊。

## 設定同步

```text
mankai://setup-sync?<engine>=<base62-url>
```

使用一個查詢參數。名稱指定同步引擎，值是包含設定的完整 HTTP 或 HTTPS URL 的 Base62 編碼。

Mankai 會顯示同步引擎和伺服器網址供使用者確認。點一下**儲存設定**。如果已有同步設定，點一下**取代**。伺服器設定和登入步驟見[跨裝置同步](/zh-tw/guides/sync/)。

### 自訂伺服器

同步伺服器網址使用 `http` 參數。若要在套用連結時登入，請在編碼前將 `username` 和 `password` 一起加入伺服器網址的查詢字串。也可以在伺服器網址的使用者資訊部分提供這兩項憑證。公開分享時請省略憑證，讓使用者在**設定 → 同步**中登入。

### Supabase

專案網址使用 `supabase` 參數。編碼前，將可發布金鑰作為 `key` 查詢參數加入專案網址。套用連結後，使用者可在**設定 → 同步**中選擇登入提供者。
