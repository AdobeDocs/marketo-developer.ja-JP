---
title: メール
feature: REST API
description: Marketo Asset REST APIを使用して、電子メールの取得、コンテンツと承認状態の管理、依存関係の検査を行います。
exl-id: b41a3ae5-2b25-4103-84b4-320fc2c44bd6
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
subfeature_v2:
  - id: cf1396d8-ab85-4e93-b35d-d9b573024abf
    internal-label: REST APIs
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 653aace6d3cef4cb20c1e395a52bc85a03d2ee12
workflow-type: tm+mt
source-wordcount: '1631'
ht-degree: 11%
---
# メール

メールは、メッセージのメタデータとコンテンツ設定を定義するアセットレコードです。 また、設定と承認状態を定義します。

完全なAPI スキーマについては、[電子メールエンドポイントのリファレンス &#x200B;](https://developer.adobe.com/marketo-apis/api/asset#tag/Emails-(New))を参照してください。

新しい電子メールデザイナーで作成された電子メールは、[電子メールの取得](https://developer.adobe.com/marketo-apis/api/asset#operation/getEmailUsingGET) （`GET /rest/asset/v1/emails.json`）など、v1 メールエンドポイントの応答に表示される場合があります。 一部のフィールドはnullまたは不完全である可能性があります。 アセットの詳細については、この記事のエンドポイントを使用してください。 メールを一覧表示するには、[&#x200B; フィルターエンドポイント &#x200B;](#filter) （`GET /rest/asset/v2/email/filter`）を使用します。

電子メールは、Marketoの電子メール ID （`146`など）で識別されます。 パスと次のフィールドで、このIDを使用します。

* `contentId`
* `assetId`
* `assetIds`

## リクエストヘッダー {#access}

リクエストを認証するには、`Authorization` ヘッダーにアクセストークンを送信します。 詳しくは、[認証](authentication.md)を参照してください。 リクエストには`x-app-type` ヘッダーも必要です。`marketo`に設定します。

```text
Authorization: Bearer <access_token>
x-app-type: marketo
```

## 権限

APIのみのユーザーの場合、権限はワークスペースごとにチェックされます。 API ロールは、アセットを含むワークスペースで権限を付与する必要があります。

| エンドポイント | 必要な権限 |
| --- | --- |
| [IDで電子メールを取得](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_email) | メールのワークスペースでの読み取り専用Assetsまたは読み取り/書き込みAssets |
| [電子メールの一括取得](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_email) | 各電子メールのワークスペースでの読み取り専用Assetsまたは読み取り/書き込みAssets |
| [&#x200B; メールを一覧表示](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_email) | 要求されたワークスペース （または`folderId`のワークスペース）の読み取り専用Assetsまたは読み取り書き込みAssets |
| [&#x200B; メールの作成](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_email) | 宛先ワークスペースでのAssetsの読み書き |
| [電子メールの更新](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_email) | メールのワークスペースでのAssetsの読み書き |
| [電子メールの複製](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_email) | ソースメールのワークスペースと宛先ワークスペースの両方でAssetsを読み取り/書き込み |
| [電子メールステータスの更新](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_email) | メールのワークスペースでのAssetsの読み書き |
| [電子メールを削除](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_email) | メールのワークスペースでのAssetsの読み書き |
| [電子メールの一括削除](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_email) | 各メールのワークスペースでのAssetsの読み書き |
| [様が使用した電子メールを取得](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_email) | 読み取り専用のAssetsまたは読み取り専用のAssets |
| [一括取得メールの使用者](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_email) | 読み取り専用のAssetsまたは読み取り専用のAssets |

リクエストが`workspaceId`を`folderId`または`programId`と共に提供する場合、`workspaceId`はそのフォルダーまたはプログラムのワークスペースと一致する必要があります。

## 応答

正常な応答には、`success`、`requestId`、およびほとんどのエンドポイントに対して`result`が含まれます。 ほとんどのエンドポイントは、`result`を[&#x200B; メールオブジェクト &#x200B;](#email-object)の配列として返します。 フィルターエンドポイントは[&#x200B; ページオブジェクト &#x200B;](#filter)を返し、削除エンドポイントは`result`を返しません。

### メールオブジェクト

メールオブジェクトには、次のフィールドが含まれます。

| フィールド | タイプ | 説明 |
| --- | --- | --- |
| `id` | string | メールのMarketo ID。 |
| `name` | string | E メール名。 |
| `description` | string | メールの説明： |
| `appType` | string | アセットのアプリケーションタイプ。 |
| `headers` | オブジェクト | メッセージヘッダー： [&#x200B; ヘッダー](#headers)を参照してください。 |
| `metadata` | オブジェクト | アセットの監査情報。 [&#x200B; メタデータ &#x200B;](#metadata)を参照してください。 |
| `settings` | オブジェクト | メール設定： [設定](#settings)を参照してください。 |
| `status` | string | メールのステータス： |
| `state` | string | このバージョンのメールの状態です。 |
| `virtualId` | string | 電子メールのすべてのバージョンで共有される識別子。 |
| `associatedStates` | 配列 | アセットのバージョン/ステート（ドラフトや承認など）。 各エントリには、`contentId`、`externalId`および`state`が含まれています。 |
| `appData` | オブジェクト | メールの場所とプログラムコンテキスト。 [&#x200B; アプリデータ &#x200B;](#app-data)を参照してください。 |
| `templateId` | string | メールの基になるメールテンプレートのID。 |
| `externalId` | string | メールの外部識別子。 |
| `editorContext` | オブジェクト | エディターのコンテキスト： `dynamicContent` （オブジェクト）が含まれています。 |
| `scriptEngine` | string | メールに使用されるスクリプトエンジン。 |
| `data` | オブジェクト | メールコンテンツ： `html.body` （文字列）、`text.body` （文字列）、`text.syncFromHtml` （ブール値）が含まれます。 返品者：<ul><li>IDで取得</li><li>一括取得</li><li>作成</li><li>更新</li><li>複製</li><li>メールステータスを更新</li></ul>フィルターによって返されません。 |

#### ヘッダー

メッセージヘッダーには、次のフィールドが含まれます。

| フィールド | タイプ | 説明 |
| --- | --- | --- |
| `subject` | string | メールの件名： 作成時に必須。 |
| `fromName` | string | 送信者名： |
| `fromEmail` | string | 送信者のメールアドレス： |
| `replyEmail` | string | 返信先メールアドレス： |
| `preheader` | string | プリヘッダーテキスト。 |
| `ccEmails` | 文字列の配列 | CC受信者： |

#### メタデータ

メタデータには、次の監査フィールドが含まれます。

| フィールド | タイプ |
| --- | --- |
| `createdBy` | 文字列 |
| `createdAt` | 文字列 |
| `createdById` | 文字列 |
| `createdByAepId` | 文字列 |
| `modifiedBy` | 文字列 |
| `modifiedAt` | 文字列 |
| `modifiedById` | 文字列 |
| `modifiedByAepId` | string |

#### 設定

次の表は、リクエストで受け入れられ、応答で返される設定を示しています。

| フィールド | タイプ | リクエスト | 応答 |
| --- | --- | --- | --- |
| `isOperational` | boolean | はい | はい |
| `isTextOnly` | boolean | はい | はい |
| `isWebPageView` | boolean | はい | はい |
| `enableUrlTracking` | boolean | はい | はい |
| `brandedDomain` | 文字列 | はい | はい |
| `dedicatedIp` | 文字列 | はい | いいえ |
| `disableOpenTracking` | boolean | いいえ | はい |

#### アプリデータ

アプリデータには、メールの場所とプログラムのコンテキストが記載されています。

| フィールド | タイプ | リクエスト | 応答 | 説明 |
| --- | --- | --- | --- | --- |
| `editorType` | 文字列 | はい | はい | エディターの種類： |
| `workspaceId` | 文字列 | はい | はい | Workspace ID。 |
| `folderId` | 文字列 | はい | はい | フォルダーID。 |
| `programId` | 文字列 | はい | はい | プログラム ID。 応答では、メールがプログラムの下にあるときにのみ表示されます。 |
| `programName` | 文字列 | いいえ | はい | プログラム名： メールがプログラムの下にあるときにのみ表示されます。 |
| `programType` | 文字列 | いいえ | はい | プログラムの種類： メールがプログラムの下にあるときにのみ表示されます。 |

### エラー

エラー応答には、`success`、`requestId`および`errors`配列が含まれています。 各エントリには、次のフィールドを含めることができます。

| フィールド | タイプ | 説明 |
| --- | --- | --- |
| `key` | string | エラーキー。 |
| `message` | string | エラーメッセージ。 |
| `code` | string | エラーコード。 |
| `dynamicMessage` | string | 動的な値を含むエラーメッセージ。 |
| `type` | string | エントリの重要度：`info`、`warning`、または`error`。 |
| `source` | string | エントリの起源。 以下に例を示します。<ul><li>`validation`</li><li>`template`</li><li>`fragment`</li><li>`message_render`</li><li>`asset_publish`</li></ul> |
| `errorMessage` | string | エラーメッセージ。 |
| `errorPosition` | オブジェクト | エントリが参照するコンテンツの場所（スクリプト/検証エラーの場合）。 |

## クエリ

Marketoのメール ID、IDのリスト、フィルターエンドポイントを使用して、メールメタデータを取得します。

### ID 別

コンテンツを含む1通のメールを返します。

#### リクエスト

```http
GET /rest/asset/v2/email/{id}
x-app-type: marketo
```

#### 応答

```json
{
  "success": true,
  "requestId": "7b3c#1900ab12cd3",
  "result": [
    {
      "id": "146",
      "name": "Test email",
      "appType": "marketo",
      "headers": {
        "subject": "Test email",
        "fromEmail": "sender@example.com",
        "fromName": "Example Sender",
        "replyEmail": "sender@example.com"
      },
      "metadata": {
        "createdBy": "Example User",
        "createdAt": "2026-06-25T11:39:46Z+0000",
        "createdById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
        "createdByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e",
        "modifiedBy": "Example User",
        "modifiedAt": "2026-08-07T09:42:08Z+0000",
        "modifiedById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
        "modifiedByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e"
      },
      "settings": {
        "isOperational": false,
        "isWebPageView": false,
        "isTextOnly": false,
        "disableOpenTracking": false,
        "enableUrlTracking": false,
        "brandedDomain": "www.example.com"
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "6a3d138255aab02cd7ace5fb",
      "associatedStates": [
        {
          "contentId": "146",
          "externalId": "146",
          "state": "draft"
        }
      ],
      "appData": {
        "workspaceId": "1",
        "folderId": "11715"
      },
      "templateId": "BodeaNewsletter",
      "externalId": "146",
      "editorContext": {
        "dynamicContent": {}
      },
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<html><body><h1>Test email</h1></body></html>"
        },
        "text": {
          "body": "Test email",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### 一括取得

コンテンツを含む1つのリクエストで、IDで複数のメールを取得します。 `assetIds`が必要です。 各リクエストは、最大20個のアセットを受け入れます。

#### リクエスト

```http
POST /rest/asset/v2/email/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ]
}
```

#### 応答

応答の形式は[By ID](#by-id)と同じで、`result`のアセットごとに[&#x200B; メールオブジェクト &#x200B;](#email-object)が1つあります。

### フィルター

フィルターエンドポイントは、ワークスペース内を検索し、追加のクエリパラメーターをサポートします。 `workspaceId`が必要です。

| パラメーター | タイプ | 説明 |
| --- | --- | --- |
| `workspaceId` | string | 必須。 フィルターリクエストの範囲に使用されるWorkspace ID。 |
| `folderId` | string | 結果を1つのフォルダーまたはプログラムにフィルタリングします。 |
| `folderType` | string | `folderId`の種類：`Folder`または`Program`。 |
| `status` | 文字列の配列 | 1つ以上のメールステータスでフィルタリングする繰り返しパラメーター。 |
| `pageIndex` | 整数 | ページ分割された結果のゼロベースのページインデックス。 |
| `pageSize` | 整数 | ページごとに返される結果の最大数。 最大値は50です。 |
| `createdAtStart` | string | このタイムスタンプ以降に作成されたアセットを返します。 |
| `createdAtEnd` | string | このタイムスタンプの前に作成されたアセットを返します。 |
| `modifiedAtStart` | string | このタイムスタンプ以降に変更されたアセットを返します。 |
| `modifiedAtEnd` | string | このタイムスタンプ以前に変更されたアセットを返します。 |
| `name` | string | メール名で結果をフィルタリングします。 |
| `sortKey` | string | 結果の並べ替えに使用するフィールドを選択します。 |
| `sortOrder` | string | 並べ替え方向を`ASC`または`DESC`に設定します。 |
| `isCreatedByMe` | boolean | 現在のユーザーが作成したアセットに結果を制限します。 |
| `isModifiedByMe` | boolean | 結果を、現在のユーザーが最後に変更したアセットに制限します。 |
| `templateId` | string | テンプレート IDで結果をフィルタリングします。 |
| `scriptEngine` | string | スクリプトエンジン設定で結果をフィルタリングします。 |
| `isValueNonNullable` | string | 値がnull不可であるかどうかに基づいてフィルタリングします。 |
| `includeArchived` | boolean | アーカイブされたアセットが結果に含まれます。 |

名前でメールを検索するには、`name` パラメーターを使用します。

#### リクエスト

```http
GET /rest/asset/v2/email/filter?workspaceId=1&folderId=11715&folderType=Folder&status=draft&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### 応答

`result`は、`totalItems`、`pageSize`、`currentPage`および`items`配列[電子メールオブジェクト &#x200B;](#email-object)を含むページオブジェクトです。 項目に`data`が含まれていません。

`totalItems` カウントには、A/B テストのバリエーションが含まれています。 ただし、A/B テストのバリアント メール自体は`items`には返されません。

```json
{
  "success": true,
  "requestId": "5dd1#1900ab13011",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "146",
        "name": "Test email",
        "appType": "marketo",
        "headers": {
          "subject": "Test email",
          "fromEmail": "sender@example.com",
          "fromName": "Example Sender",
          "replyEmail": "sender@example.com"
        },
        "metadata": {
          "createdBy": "Example User",
          "createdAt": "2026-06-25T11:39:46Z+0000",
          "createdById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
          "createdByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e",
          "modifiedBy": "Example User",
          "modifiedAt": "2026-08-07T09:42:08Z+0000",
          "modifiedById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
          "modifiedByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e"
        },
        "settings": {
          "isOperational": false,
          "isWebPageView": false,
          "isTextOnly": false,
          "disableOpenTracking": false,
          "enableUrlTracking": false,
          "brandedDomain": "www.example.com"
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "6a3d138255aab02cd7ace5fb",
        "associatedStates": [
          {
            "contentId": "146",
            "externalId": "146",
            "state": "draft"
          }
        ],
        "appData": {
          "workspaceId": "1",
          "folderId": "11715"
        },
        "templateId": "BodeaNewsletter",
        "externalId": "146",
        "editorContext": {
          "dynamicContent": {}
        },
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## 作成

メールを作成するには、JSON ペイロードを送信します。 `name`、`appData`および`headers`が必要です。 `headers.subject`が必要です。`appData`には、`folderId`、`workspaceId`、または`programId`のうち少なくとも1つが含まれている必要があります。

### フィールドを作成

リクエストは次のフィールドを受け入れます。

| フィールド | タイプ | 説明 |
| --- | --- | --- |
| `name` | string | 必須。 E メール名。 |
| `description` | string | メールの説明： |
| `appData` | オブジェクト | 必須。 メールの作成場所と編集方法。 リクエストフィールドについては、[&#x200B; アプリデータ &#x200B;](#app-data)を参照してください。 |
| `headers` | オブジェクト | 必須。 メッセージヘッダー： `subject`が必要です。 フィールドについては、[&#x200B; ヘッダー](#headers)を参照してください。 |
| `settings` | オブジェクト | メール設定： リクエストフィールドについては、[設定](#settings)を参照してください。 |
| `data` | オブジェクト | 電子メールコンテンツ：`html.body`、`text.body`、`text.syncFromHtml`。 |
| `editorContext` | オブジェクト | エディターコンテキスト：`dynamicContent`。 |
| `templateId` | string | メールの作成元のメールテンプレートのID。 指定すると、テンプレートのコンテンツは、リクエストで送信された`data`をすべて上書きします。 |

### リクエスト

```http
POST /rest/asset/v2/email
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test email",
  "appData": {
    "workspaceId": "1",
    "folderId": "11715"
  },
  "headers": {
    "subject": "Test email",
    "fromName": "Example Sender",
    "fromEmail": "sender@example.com",
    "replyEmail": "sender@example.com"
  },
  "settings": {
    "isOperational": false,
    "isTextOnly": false,
    "isWebPageView": false,
    "enableUrlTracking": false
  },
  "templateId": "BodeaNewsletter"
}
```

### 応答

作成された電子メールを[電子メールオブジェクト &#x200B;](#email-object)として返します。形式は[By ID](#by-id)と同じです。

## 更新

メールを更新するには、Marketoのメール IDを指定し、変更するフィールドを送信します。 すべてのプロパティはオプションで、ヘッダーフィールドは必要ありません。 リクエストは、[Create](#create)の説明に従って、次のフィールドを受け入れます。

* `name`
* `description`
* `headers`
* `settings`
* `data`
* `editorContext`
* `templateId`

`templateId`が指定されると、テンプレートのコンテンツは、メールの既存のコンテンツと、リクエストで送信された`data`の両方を上書きします。

### リクエスト

```http
POST /rest/asset/v2/email/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "description": "Updated test email",
  "headers": {
    "subject": "Test email - updated",
    "preheader": "Read the latest release notes"
  },
  "settings": {
    "enableUrlTracking": true
  }
}
```

### 応答

更新された電子メールを[電子メールオブジェクト &#x200B;](#email-object)として返します。形式は[ID](#by-id)と同じです。

## 状態を管理

電子メールは、ドラフトと承認されたライフサイクルを使用します。 メールの承認状態を変更するには、状態遷移エンドポイントを使用します。 `contentId`と`action`が必要です。

有効な`action`値は次のとおりです。

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### リクエスト

```http
POST /rest/asset/v2/email/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "146",
  "action": "approve"
}
```

### 応答

移行後の電子メールを[電子メールオブジェクト &#x200B;](#email-object)として、[ID](#by-id)と同じ形式で返します。

## 複製

既存のメールのコピーを作成するには、コピーエンドポイントを使用します。 `assetId`、`newAsset.name`および`newAsset.appData`が必要です。 `newAsset.description`はオプションです。

`newAsset.appData`は、宛先フォルダー、プログラム、またはワークスペースを識別します。 `folderId`、`workspaceId`、または`programId`のうち1つ以上を含める必要があります。 `workspaceId`が`folderId`または`programId`と共に提供される場合、そのフォルダーまたはプログラムのワークスペースと一致する必要があります。

### リクエスト

```http
POST /rest/asset/v2/email/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "146",
  "newAsset": {
    "name": "Test email - copy",
    "description": "Cloned from Test email",
    "appData": {
      "workspaceId": "1",
      "folderId": "11715"
    }
  }
}
```

### 応答

新しい電子メールを[電子メールオブジェクト &#x200B;](#email-object)として、[ID](#by-id)と同じ形式で返します。

## 削除

メールを削除するには、そのMarketo メール IDを指定します。

### リクエスト

```http
POST /rest/asset/v2/email/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

このエンドポイントは、パス内のアセット `id`を受け取り、リクエスト本文を定義しません。

### 応答

```json
{
  "success": true,
  "requestId": "4c1a#1900ab13a02"
}
```

### 一括削除

1回のリクエストでIDごとに複数のメールを削除します。 `assetIds`が必要です。 各リクエストは、最大20個のアセットを受け入れます。

他のアセットがアセットを参照している場合でもアセットを削除するには、`ignoreUsedBy`を`true`に設定します。

#### リクエスト

```http
POST /rest/asset/v2/email/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ],
  "ignoreUsedBy": false
}
```

#### 応答

```json
{
  "success": true,
  "requestId": "8e2d#1900ab13b44"
}
```

## 使用者

メールを参照するアセットを取得するには、`usedby` エンドポイントを使用します。 `assetId`が必要です。 `pageIndex`、`pageSize`、`type`はオプションです。

### リクエスト

```http
POST /rest/asset/v2/email/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "146",
  "pageIndex": 0,
  "pageSize": 20,
  "type": "all"
}
```

### 応答

`result`は参照元アセットの配列です。 各エントリには、次のフィールドが含まれます。

* `id`
* `name`
* `appData`、`editorType`、`folderId`、`workspaceId`を含む
* `channel`
* `contentType`
* `externalId`

`pageDetails`には`totalItems`、`pageSize`、`currentPage`が含まれています。

次の応答は、他のアセットが参照していないメールに対するものです。

```json
{
  "success": true,
  "requestId": "a71f#1900ab13c55",
  "result": [],
  "pageDetails": {
    "totalItems": 0,
    "pageSize": 20,
    "currentPage": 0
  }
}
```

### 一括使用者

指定された各電子メールが使用されているかどうか、および使用されている場所の数（`count`）を返します。 参照アセット自体は返されません。 `assetIds`が必要です。 各リクエストは、最大50個のアセットを受け付けます。

#### リクエスト

```http
POST /rest/asset/v2/email/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ]
}
```

#### 応答

```json
{
  "success": true,
  "requestId": "c93b#1900ab13d66",
  "result": [
    {
      "id": "146",
      "name": "Test email",
      "count": 0,
      "used": false
    },
    {
      "id": "147",
      "name": "Test email 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## メモ

* 一括取得と一括削除は、1回のリクエストにつき最大20個のアセットを受け付けます。 で使用される一括は、最大50を受け入れます。
* フィルターエンドポイントの`pageSize`の最大値は50です。
* 使用可能なフィールドの完全なスキーマには、[&#x200B; エンドポイント参照](https://developer.adobe.com/marketo-apis/api/asset#tag/Emails-(New))を使用します。
