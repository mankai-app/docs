---
title: 画像処理 API
description: メタデータ、設定、マルチパートリクエスト、認証を含む、リモート画像処理サービスの完全な API 仕様です。
sidebar:
  order: 5
---

この仕様は、Mankai のリモート画像処理サービスが使用する HTTP API を定義します。利用者は、**設定 → 画像処理**でサーバーのベース URL を追加します。Mankai は処理サービスのメタデータを読み込み、サーバーが定義した設定項目を表示します。処理サービスを有効にすると、リーダーの各画像をサーバーに送信します。

アプリでの設定方法と使い方は、[画像処理](/ja/guides/image-processing/)を参照してください。

## エンドポイント

| メソッド | パス            | 認証 | 目的                                       |
| :------- | :-------------- | :--- | :----------------------------------------- |
| `GET`    | `/`             | 不要 | 処理サービスのメタデータと設定を返します。 |
| `POST`   | `/process`      | 任意 | 1 枚の画像を処理します。                   |
| `POST`   | `/auth/login`   | 不要 | 認証が有効な場合にログインします。         |
| `POST`   | `/auth/refresh` | 不要 | アクセストークンを更新します。             |

利用者が入力する URL はベース URL です。たとえば `https://images.example.com/mankai` を入力すると、画像処理のエンドポイントは `https://images.example.com/mankai/process` になります。

## 処理サービスの情報

### `GET /`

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

## 画像処理

### `POST /process`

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

## 認証（任意）

`authenticationEnabled` を `true` にすると、`POST /process` に JWT の Bearer 認証が必要になります。Mankai はユーザー名とパスワードの入力欄を表示し、[既定のパスワードログインのトークンフロー](/ja/api/http-api/#authentication-optional)を使用します。

### `POST /auth/login`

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

### `POST /auth/refresh`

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
