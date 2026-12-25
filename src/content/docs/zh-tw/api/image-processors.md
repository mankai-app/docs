---
title: 圖片處理器 API
description: 建置 Mankai 遠端 HTTP 圖片處理器和自訂 Core ML 模型項目的 API 規範。
---

本規範定義 Mankai 使用的遠端 HTTP 圖片處理器和自訂 Core ML 模型項目。兩者皆在**設定 → 圖片處理**中設定。

應用程式中的設定和使用方法請參閱[圖片處理](/zh-tw/guides/image-processing/)。

## 遠端圖片處理器

使用者在**設定 → 圖片處理**中新增伺服器基礎網址。Mankai 讀取處理器中繼資料、顯示伺服器定義的設定欄位，並在處理器啟用時將閱讀器中的每張圖片發送到伺服器。

<span id="endpoints"></span>

### 端點

| 方法   | 路徑            | 認證 | 用途                     |
| :----- | :-------------- | :--- | :----------------------- |
| `GET`  | `/`             | 無需 | 回傳處理器中繼資料和設定 |
| `POST` | `/process`      | 可選 | 處理一張圖片             |
| `POST` | `/auth/login`   | 無需 | 啟用認證時登入           |
| `POST` | `/auth/refresh` | 無需 | 更新存取權杖             |

使用者輸入的網址是基礎網址。例如輸入 `https://images.example.com/mankai` 後，處理端點為 `https://images.example.com/mankai/process`。

<span id="processor-information"></span>

### 處理器資訊（`GET /`）

:::note[無需認證的中繼資料端點]

中繼資料端點必須在無需認證的情況下可用。

:::

**回應 — `200 OK`**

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

`configs` 使用共通的[設定格式](/zh-tw/api/javascript-plugins/#configuration)，支援巢狀群組與頁面、顯示條件和逐項翻譯。控制項的鍵在整個處理器內應保持唯一。中繼資料的翻譯方式請參閱[遠端圖片處理器本地化](/zh-tw/api/localizations/#remote-image-processor-localizations)。

<span id="image-processing"></span>

### 圖片處理（`POST /process`）

請求使用 `multipart/form-data`，以保留圖片的二進位形式。必須包含以下三個指定名稱的部分。

| 部分      | 內容類型           | 值                                    |
| :-------- | :----------------- | :------------------------------------ |
| `image`   | `image/png`        | 目前處理流程中的圖片，以 PNG 檔案提供 |
| `configs` | `application/json` | 伺服器定義的控制項覆寫值              |
| `context` | `application/json` | 閱讀器顯示尺寸，以邏輯點為單位        |

`configs` 是一個扁平陣列，包含使用者修改的控制項值，以及新增處理器時透過相符查詢參數指定的值。缺少某個鍵時，請使用中繼資料中的 `defaultValue`。群組和頁面內的控制項也會使用自己的鍵。`multiSelect` 和 `editableList` 的值是字串陣列。

```ts
interface ConfigValue {
  key: string
  value: string | number | boolean | string[]
}

type ConfigValues = ConfigValue[]
```

`context` 部分採用以下結構。

```ts
interface ProcessContext {
  pointSize: {
    width: number
    height: number
  }
}
```

伺服器必須直接回傳處理後的圖片，並使用 `2xx` 狀態碼和 `image/*` 類型的 `Content-Type`。允許 PNG、JPEG、WebP、HEIF 以及用戶端平台支援的其他圖片格式。回應會傳遞給下一個已設定的圖片處理器，因此伺服器應保留足夠的解析度和畫質。

:::note[處理失敗]

非 `2xx` 回應可以回傳簡短的純文字或 JSON 錯誤內文。Mankai 會將本次處理視為失敗，並繼續使用未經此次處理的閱讀器圖片。

:::

<span id="authentication-optional"></span>

### 認證（可選）

將 `authenticationEnabled` 設為 `true`，即可讓 `POST /process` 要求 JWT Bearer 認證。Mankai 會顯示使用者名稱和密碼欄位，並使用[預設密碼登入的權杖流程](/zh-tw/api/http-api/#authentication-optional)。

#### `POST /auth/login`

**請求內文**

```json
{
  "username": "user",
  "password": "secret"
}
```

**回應 — `200 OK`**

```json
{
  "refreshToken": "long-lived refresh token"
}
```

Mankai 會立即將非空的 `refreshToken` 傳送到 `POST /auth/refresh`，以取得存取權杖。

#### `POST /auth/refresh`

**請求內文**

```json
{
  "refreshToken": "long-lived refresh token"
}
```

**回應 — `200 OK`**

```json
{
  "accessToken": "new short-lived JWT"
}
```

:::note[認證行為]

傳回非空的 `accessToken`。若更換更新權杖，可以同時傳回新的 `refreshToken`。Mankai 在 `POST /process` 中傳送 `Authorization: Bearer <accessToken>`。遇到 `401` 或 `403` 時，Mankai 會更新權杖並重試一次多部分請求。若更新端點傳回 `401` 或 `403`，Mankai 會嘗試使用已設定的憑證重新登入。中繼資料、登入與更新端點須接受未附 Bearer 權杖的請求。

省略 `authenticationEnabled` 或將其設為 `false` 時，無需實作認證端點，Mankai 發送 `POST /process` 時也不會附帶 `Authorization` 標頭。

:::

<span id="core-ml-models"></span>

## Core ML 模型

Mankai 支援執行自訂的裝置端 Core ML 圖片模型。使用者可在**設定 → 圖片處理 → + → Core ML** 中輸入中繼資料網址或貼上 JSON，或將模型資料夾放入 Mankai 的 `models` 資料夾中以新增項目。

### 模型中繼資料

自訂 Core ML 項目是一個符合 `CoreMLModelMetadata` 結構的單一 JSON 物件。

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

| 欄位            | 必填 | 說明                                                                                                                                     |
| :-------------- | :--- | :--------------------------------------------------------------------------------------------------------------------------------------- |
| `id`            | 是   | 穩定唯一的模型識別碼，同時用作 Mankai `models` 資料夾下的子資料夾名稱。                                                                  |
| `type`          | 否   | 預設為 `general`。設為 `upscale` 會顯示**圖片放大敏感度**設定並略過已足以配合螢幕顯示的圖片。`general` 會處理每一頁，沒有額外設定。      |
| `name`          | 否   | 顯示在處理器清單中的名稱。未提供時回退為 `id`。                                                                                          |
| `description`   | 否   | 顯示在處理器清單中的簡短說明。                                                                                                           |
| `localizations` | 否   | 依語言標籤索引的 `name` 和 `description` 翻譯對應表。請參閱[Core ML 模型本地化](/zh-tw/api/localizations/#core-ml-model-localizations)。 |
| `contextPixel`  | 否   | 每個圖塊周圍的重疊寬度（以輸入像素為單位）。預設為 `16`。                                                                                |
| `speed`         | 否   | 相對速度標籤（`fast`、`medium` 或 `slow`），在模型清單中以標籤形式顯示。                                                                 |
| `mlpackage`     | 否   | 模型資料夾內以及 ZIP 封存檔根目錄中的 `.mlpackage` 目錄名稱。必須以 `.mlpackage` 結尾，預設為 `<id>.mlpackage`。                         |
| `downloadUrl`   | 否   | ZIP 封存檔的 HTTP 或 HTTPS 網址，封存檔根目錄須直接包含 `.mlpackage` 目錄。當模型尚未儲存在裝置上時必填。                                |

### 模型需求

- **套件格式**：提供 Core ML `.mlpackage` 套件。
- **單一影像輸入與輸出**：模型必須只宣告一個 `image` 類型的輸入和一個 `image` 類型的輸出，且兩者皆具固定的正寬度與正高度。彩色和灰階輸入皆受支援。
- **輸出縮放**：縮放倍率會依模型的輸入與輸出尺寸自動推斷。

### 封裝與安裝

將 `.mlpackage` 目錄直接壓縮為 ZIP 封存檔，使其位於封存檔根目錄且不包含額外的外層目錄。將該封存檔託管於回傳 `2xx` 狀態碼的 HTTP 或 HTTPS 網址，並將該網址填入 `downloadUrl`。Mankai 會在首次使用時按需下載模型。

若要不透過下載網址直接在本地安裝，請透過「檔案」App 將 `<mlpackage>` 放入 Mankai 資料夾下的 `models/<id>/`。可在同一目錄放入包含 `CoreMLModelMetadata` 的 `model.json` 以提供中繼資料。若省略 `model.json`，Mankai 會尋找 `<id>.mlpackage` 並以資料夾名稱作為 `id`。

### 新增自訂項目

- **網址**：在回傳 `2xx` 狀態碼的 HTTP 或 HTTPS 網址提供單一 `CoreMLModelMetadata` JSON 物件。在 Mankai 的自訂 Core ML 畫面選擇**網址**並輸入該網址。
- **JSON**：在自訂 Core ML 畫面選擇 **JSON** 並貼上單一 `CoreMLModelMetadata` JSON 物件。
- **本機資料夾**：透過「檔案」App 將 `<id>` 資料夾複製到 Mankai 的 `models` 資料夾中，該模型會帶**本機**標籤顯示於 **Core ML** 清單下。

:::note[處理失敗]

若下載或處理失敗，Mankai 會保留未經處理的閱讀器圖片。

:::
