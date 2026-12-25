---
title: 画像処理 API
description: リモート HTTP 画像処理サービスとカスタム Core ML モデルの仕様です。
sidebar:
  order: 5
---

この仕様は、Mankai で使用するリモート HTTP 画像処理サービスとカスタム Core ML モデルのエントリー形式を定義します。どちらも**設定 → 画像処理**で設定します。

アプリでの設定方法と使い方は、[画像処理](/ja/guides/image-processing/)を参照してください。

## リモート画像処理サービス

利用者は、**設定 → 画像処理**でサーバーのベース URL を追加します。Mankai は処理サービスのメタデータを読み込み、サーバーが定義した設定項目を表示します。処理サービスを有効にすると、リーダーの各画像をサーバーに送信します。

### エンドポイント

| メソッド | パス            | 認証 | 目的                                       |
| :------- | :-------------- | :--- | :----------------------------------------- |
| `GET`    | `/`             | 不要 | 処理サービスのメタデータと設定を返します。 |
| `POST`   | `/process`      | 任意 | 1 枚の画像を処理します。                   |
| `POST`   | `/auth/login`   | 不要 | 認証が有効な場合にログインします。         |
| `POST`   | `/auth/refresh` | 不要 | アクセストークンを更新します。             |

利用者が入力する URL はベース URL です。たとえば `https://images.example.com/mankai` を入力すると、画像処理のエンドポイントは `https://images.example.com/mankai/process` になります。

### 処理サービスの情報（`GET /`）

:::note[認証不要のメタデータ]

メタデータのエンドポイントは、認証なしで利用できる必要があります。

:::

**レスポンス — `200 OK`**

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

`configs` は共通の[設定形式](/ja/api/javascript-plugins/#configuration)を使います。入れ子のグループとページ、表示条件、項目ごとの翻訳に対応しています。設定項目のキーは処理サービス全体で一意にしてください。メタデータの翻訳については、[リモート画像処理サービスのローカライズ](/ja/api/localizations/#remote-image-processor-localizations)を参照してください。

### 画像処理（`POST /process`）

画像をバイナリのまま送信するため、リクエストには `multipart/form-data` を使用します。以下の 3 つのパートだけを含めてください。

| パート    | コンテンツタイプ   | 値                                                  |
| :-------- | :----------------- | :-------------------------------------------------- |
| `image`   | `image/png`        | パイプライン内の現在の画像を表す PNG ファイルです。 |
| `configs` | `application/json` | サーバーが定義した設定項目の上書き値です。          |
| `context` | `application/json` | 論理ポイント単位で表したリーダーの表示サイズです。  |

`configs` は、ユーザーが変更した値や、処理サービスの追加時に設定キーと一致するクエリパラメーターで指定した値を含む平坦な配列です。キーがない場合は、メタデータの `defaultValue` を使ってください。グループやページ内の項目も、個別のキーで渡されます。`multiSelect` と `editableList` の値は文字列の配列です。

```ts
interface ConfigValue {
  key: string
  value: string | number | boolean | string[]
}

type ConfigValues = ConfigValue[]
```

`context` パートは次の形式です。

```ts
interface ProcessContext {
  pointSize: {
    width: number
    height: number
  }
}
```

サーバーは、処理済みの画像を直接返す必要があります。ステータスコードは `2xx`、`Content-Type` は `image/*` としてください。PNG、JPEG、WebP、HEIF、およびクライアントのプラットフォームが対応するその他の画像形式を使用できます。処理済みの画像は、次の画像処理サービスに渡されるため、実用的な解像度と画質を維持してください。

:::note[画像処理の失敗]

`2xx` 以外のレスポンスでは、短いプレーンテキストまたは JSON のエラーボディを返すことができます。Mankai はその処理を失敗として扱い、未処理の画像を引き続きリーダーで表示できるようにします。

:::

### 認証（任意）

`authenticationEnabled` を `true` にすると、`POST /process` に JWT の Bearer 認証が必要になります。Mankai はユーザー名とパスワードの入力欄を表示し、[既定のパスワードログインのトークンフロー](/ja/api/http-api/#authentication-optional)を使用します。

#### `POST /auth/login`

**リクエストボディ**

```json
{
  "username": "user",
  "password": "secret"
}
```

**レスポンス — `200 OK`**

```json
{
  "refreshToken": "long-lived refresh token"
}
```

Mankai は空でない `refreshToken` をすぐに `POST /auth/refresh` に送り、アクセストークンを取得します。

#### `POST /auth/refresh`

**リクエストボディ**

```json
{
  "refreshToken": "long-lived refresh token"
}
```

**レスポンス — `200 OK`**

```json
{
  "accessToken": "new short-lived JWT"
}
```

:::note[認証の動作]

空でない `accessToken` を返してください。リフレッシュトークンを更新する場合は、新しい `refreshToken` も返します。Mankai は `POST /process` に `Authorization: Bearer <accessToken>` を付けます。`401` または `403` を受け取ると、トークンを更新し、マルチパートリクエストを 1 回再試行します。更新先で `401` または `403` が返ると、設定済みの認証情報で再ログインを試みます。メタデータ、ログイン、トークン更新の各エンドポイントでは、Bearer トークンなしのリクエストを受け付けてください。

`authenticationEnabled` を省略するか `false` にした場合、認証用エンドポイントの実装は不要です。Mankai は `Authorization` ヘッダーなしで `POST /process` を送信します。

:::

<span id="core-ml-models"></span>

## Core ML モデル

Mankai はカスタムのオンデバイス Core ML 画像モデルを実行できます。利用者は**設定 → 画像処理 → + → Core ML** でメタデータ URL の指定や JSON の貼り付けを行うか、Mankai の `models` フォルダにモデルフォルダを配置して追加します。

### モデルメタデータ

カスタム Core ML エントリーは、`CoreMLModelMetadata` に一致する単一の JSON オブジェクトです。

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

| フィールド      | 必須   | 説明                                                                                                                                                                                              |
| :-------------- | :----- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `id`            | はい   | モデルの一意の識別子であり、Mankai の `models` フォルダ内のサブフォルダ名にも使われます。                                                                                                         |
| `type`          | いいえ | 既定値は `general` です。`upscale` を指定すると**アップスケールの感度**が表示され、画面表示に十分な大きさの画像がスキップされます。`general` はすべてのページに適用され、追加の設定はありません。 |
| `name`          | いいえ | プロセッサ一覧に表示される名前です。省略時は `id` が使われます。                                                                                                                                  |
| `description`   | いいえ | プロセッサ一覧に表示される短い説明です。                                                                                                                                                          |
| `localizations` | いいえ | 言語タグをキーとする `name` と `description` の翻訳マップです。[Core ML モデルのローカライズ](/ja/api/localizations/#core-ml-model-localizations)を参照してください。                             |
| `contextPixel`  | いいえ | 各タイル周囲の重複幅（入力ピクセル単位）です。既定値は `16` です。                                                                                                                                |
| `speed`         | いいえ | モデル一覧でタグとして表示される相対速度（`fast`、`medium`、`slow`）です。                                                                                                                        |
| `mlpackage`     | いいえ | モデルフォルダ内および ZIP アーカイブ直下の `.mlpackage` バンドルのディレクトリ名です。末尾は `.mlpackage` である必要があります。既定値は `<id>.mlpackage` です。                                 |
| `downloadUrl`   | いいえ | アーカイブ直下に `.mlpackage` バンドルを含む ZIP アーカイブの HTTP または HTTPS URL です。モデルがデバイスに存在しない場合に必要です。                                                            |

### モデルの要件

- **パッケージ形式**: Core ML の `.mlpackage` バンドルを用意してください。
- **単一の画像入出力**: 正の固定幅と固定高さを持つ `image` 型の入力を 1 つ、`image` 型の出力を 1 つだけ定義している必要があります。カラーとグレースケールの入力に対応します。
- **出力倍率**: 倍率はモデルの入力サイズと出力サイズから自動判定されます。

### パッケージングとインストール

`.mlpackage` ディレクトリを、余分な親フォルダを挟まずにアーカイブ直下へ配置して ZIP 圧縮してください。`2xx` ステータスを返す HTTP または HTTPS URL で配信し、`downloadUrl` にその URL を設定します。Mankai は初回使用時にオンデマンドでモデルをダウンロードします。

ダウンロード URL を使わずにローカル導入する場合は、ファイルアプリで Mankai のフォルダ内の `models/<id>/` に `<mlpackage>` を配置してください。メタデータを指定するには同じフォルダに `CoreMLModelMetadata` の `model.json` を置きます。`model.json` を省略した場合は、`id` をフォルダ名として `<id>.mlpackage` が読み込まれます。

### カスタムエントリーの追加方法

- **URL**: `2xx` ステータスを返す HTTP または HTTPS URL で単一の `CoreMLModelMetadata` JSON オブジェクトを配信します。Mankai のカスタム Core ML 画面で **URL** を選び、その URL を入力します。
- **JSON**: カスタム Core ML 画面で **JSON** を選び、単一の `CoreMLModelMetadata` JSON オブジェクトを貼り付けます。
- **ローカルフォルダ**: ファイルアプリで `<id>` フォルダを Mankai の `models` フォルダにコピーすると、**Core ML** の一覧に**ローカル**タグ付きで表示されます。

:::note[処理の失敗]

ダウンロードや処理に失敗した場合、Mankai は未処理のリーダー画像を引き続き表示できるようにします。

:::
