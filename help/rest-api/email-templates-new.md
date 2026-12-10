---
title: メールテンプレート
feature: REST API
description: Marketo Asset REST APIを使用して、メールテンプレートの取得、コンテンツと承認状態の管理、依存関係の検査を行います。
exl-id: 50bb0047-d6ea-4c94-a900-18c37b17a147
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
source-git-commit: 741b289cb5f7ee7fb3d3fe73730b56b86cd0d955
workflow-type: tm+mt
source-wordcount: '1435'
ht-degree: 8%
---
# メールテンプレート

メールテンプレートは、メール作成時に使用される構造と再利用可能なレイアウトを定義します。

完全なAPI スキーマについては、[電子メールテンプレートエンドポイントのリファレンス &#x200B;](https://developer.adobe.com/marketo-apis/api/asset#tag/Email-Templates-(New))を参照してください。

新しい電子メールデザイナーで作成された電子メールテンプレートは、[電子メールテンプレートの取得](https://developer.adobe.com/marketo-apis/api/asset#operation/getEmailTemplatesUsingGET) （`GET /rest/asset/v1/emailTemplates.json`）など、v1 メールテンプレートエンドポイントの応答に表示されます。 一部のフィールドがnullまたは不完全です。 アセットの詳細については、この記事のエンドポイントを使用してください。 メールテンプレートを一覧表示するには、[&#x200B; フィルターエンドポイント &#x200B;](#filter) （`GET /rest/asset/v2/emailtemplate/filter`）を使用します。

アセット `id` （例：`699d693f27db741b95231274`）は、電子メールテンプレートを識別します。 パスと次のフィールドで、このIDを使用します。

* `contentId`
* `assetId`
* `assetIds`

テンプレートのMarketo IDが`externalId`で返されます。

## リクエストヘッダー

リクエストを認証するには、`Authorization` ヘッダーにアクセストークンを送信します。 詳しくは、[認証](authentication.md)を参照してください。 リクエストには`x-app-type` ヘッダーも必要です。`marketo`に設定します。

電子メールテンプレートは、アセット `id` （例：`699d693f27db741b95231274`）によって識別されます。 パスと次のフィールドで、このIDを使用します。

* `contentId`
* `assetId`
* `assetIds`

テンプレートのMarketo IDが`externalId`で返されます。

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
| [IDで電子メールテンプレートを取得](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_emailtemplate) | テンプレートのワークスペースでの読み取り専用Assetsまたは読み取り書き込みAssets |
| [電子メールテンプレートの一括取得](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_emailtemplate) | 各テンプレートのワークスペースでの読み取り専用Assetsまたは読み取り書き込みAssets |
| [&#x200B; メールテンプレートのリスト &#x200B;](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_emailtemplate) | 要求されたワークスペース （または`folderId`のワークスペース）の読み取り専用Assetsまたは読み取り書き込みAssets |
| [電子メールテンプレートの作成](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_emailtemplate) | 宛先ワークスペースでのAssetsの読み書き |
| [電子メールテンプレートの更新](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_emailtemplate) | テンプレートのワークスペースでのAssetsの読み書き |
| [電子メールテンプレートの複製](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_emailtemplate) | ソーステンプレートのワークスペースと宛先ワークスペースの両方でのAssetsの読み取りと書き込み |
| [電子メールテンプレートの状態を更新](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_emailtemplate) | テンプレートのワークスペースでのAssetsの読み書き |
| [電子メールテンプレートの削除](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_emailtemplate) | テンプレートのワークスペースでのAssetsの読み書き |
| [電子メールテンプレートの一括削除](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_emailtemplate) | 各テンプレートのワークスペースでのAssetsの読み書き |
| [様が使用している電子メールテンプレートを取得](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_emailtemplate) | 読み取り専用のAssetsまたは読み取り専用のAssets |
| [一括取得メールテンプレートは](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_emailtemplate)様が使用しています | 読み取り専用のAssetsまたは読み取り専用のAssets |

リクエストが`workspaceId`を`folderId`と共に提供する場合、`workspaceId`はそのフォルダーのワークスペースと一致する必要があります。

## 応答

正常な応答には、`success`、`requestId`、およびほとんどのエンドポイントに対して`result`が含まれます。 ほとんどのエンドポイントは、`result`を[電子メールテンプレートオブジェクト &#x200B;](#email-template-object)の配列として返します。 フィルターエンドポイントは[&#x200B; ページオブジェクト &#x200B;](#filter)を返し、削除エンドポイントは`result`を返しません。

### メールテンプレートオブジェクト

メールテンプレートオブジェクトには、次のフィールドが含まれます。

| フィールド | タイプ | 説明 |
| --- | --- | --- |
| `id` | string | メールテンプレートのアセット ID。 |
| `name` | string | メールテンプレート名。 |
| `description` | string | メールテンプレートの説明： |
| `appType` | string | アセットのアプリケーションタイプ。 |
| `metadata` | オブジェクト | アセットの監査情報。 [&#x200B; メタデータ &#x200B;](#metadata)を参照してください。 |
| `status` | string | メールテンプレートのステータス。 |
| `state` | string | このバージョンのメールテンプレートの状態。 |
| `virtualId` | string | メールテンプレートのすべてのバージョンで共有される識別子。 |
| `associatedStates` | 配列 | アセットのバージョン/ステート（ドラフトや承認など）。 各エントリには、`contentId`、`externalId`および`state`が含まれています。 |
| `version` | 整数 | メールテンプレートのバージョン番号。 |
| `appData` | オブジェクト | メールテンプレートの場所。 `editorType`、`folderId`、`workspaceId`が含まれます。 |
| `externalId` | string | メールテンプレートのMarketo ID。 |
| `scriptEngine` | string | メールテンプレートに使用されるスクリプトエンジン。 |
| `data` | オブジェクト | メールテンプレートコンテンツ： `html.body` （文字列）、`text.body` （文字列）、`text.syncFromHtml` （ブール値）が含まれます。 返品者：<ul><li>IDで取得</li><li>一括取得</li><li>作成</li><li>更新</li><li>複製</li><li>メールテンプレートステータスの更新</li></ul>フィルターによって返されません。 |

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

アセット ID、IDのリスト、フィルターエンドポイントを使用して、メールテンプレートのメタデータを取得できます。

### ID 別

コンテンツを含む単一のメールテンプレートを返します。

#### リクエスト

```http
GET /rest/asset/v2/emailtemplate/{id}
x-app-type: marketo
```

#### 応答

```json
{
  "success": true,
  "requestId": "14f9e#1900ab14001",
  "result": [
    {
      "id": "699d693f27db741b95231274",
      "name": "Cloned Email Template - 1",
      "description": "Clone of original",
      "appType": "marketo",
      "metadata": {
        "createdBy": "defaultUser",
        "createdAt": "2026-02-24T09:02:55Z+0000",
        "createdById": "apiuser@example.com",
        "createdByAepId": "defaultUser",
        "modifiedBy": "defaultUser",
        "modifiedAt": "2026-02-24T09:02:55Z+0000",
        "modifiedById": "apiuser@example.com",
        "modifiedByAepId": "defaultUser"
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "699d693f27db741b95231273",
      "associatedStates": [
        {
          "contentId": "699d693f27db741b95231274",
          "externalId": "1038",
          "state": "draft"
        }
      ],
      "version": 0,
      "appData": {
        "workspaceId": "1",
        "folderId": "1360"
      },
      "externalId": "1038",
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<html><body><table><tr><td>Template content</td></tr></table></body></html>"
        },
        "text": {
          "body": "Template content",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### 一括取得

1つのリクエストで、コンテンツを含むIDで複数のメールテンプレートを取得します。 `assetIds`が必要です。 各リクエストは、最大20個のアセットを受け入れます。

#### リクエスト

```http
POST /rest/asset/v2/emailtemplate/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d693f27db741b95231274",
    "699d693f27db741b95231280"
  ]
}
```

#### 応答

応答の形式は[By ID](#by-id)と同じで、`result`のアセットごとに[電子メールテンプレートオブジェクト &#x200B;](#email-template-object)が1つあります。

### フィルター

フィルターエンドポイントは、ワークスペース内を検索します。 `workspaceId` パラメーターが必要です。

| パラメーター | タイプ | 説明 |
| --- | --- | --- |
| `workspaceId` | string | 必須。 フィルターリクエストの範囲に使用されるWorkspace ID。 |
| `folderId` | string | 結果を1つのフォルダーまたはプログラムにフィルタリングします。 |
| `folderType` | string | `folderId`の種類：`Folder`または`Program`。 |
| `status` | 文字列の配列 | 1つ以上のステータスでフィルタリングする繰り返しパラメーター。 |
| `pageIndex` | 整数 | ページ分割された結果のゼロベースのページインデックス。 |
| `pageSize` | 整数 | ページごとに返される結果の最大数。 最大値は50です。 |
| `createdAtStart` | string | このタイムスタンプ以降に作成されたアセットを返します。 |
| `createdAtEnd` | string | このタイムスタンプの前に作成されたアセットを返します。 |
| `modifiedAtStart` | string | このタイムスタンプ以降に変更されたアセットを返します。 |
| `modifiedAtEnd` | string | このタイムスタンプ以前に変更されたアセットを返します。 |
| `name` | string | メールテンプレート名で結果をフィルタリングします。 |
| `sortKey` | string | 結果の並べ替えに使用するフィールドを選択します。 |
| `sortOrder` | string | 並べ替え方向を`ASC`または`DESC`に設定します。 |
| `isCreatedByMe` | boolean | 現在のユーザーが作成したアセットに結果を制限します。 |
| `isModifiedByMe` | boolean | 結果を、現在のユーザーが最後に変更したアセットに制限します。 |
| `scriptEngine` | string | スクリプトエンジン設定で結果をフィルタリングします。 |
| `isValueNonNullable` | string | 値がnull不可であるかどうかに基づいてフィルタリングします。 |
| `includeArchived` | boolean | アーカイブされたアセットが結果に含まれます。 |

名前でテンプレートを検索するには、`name` パラメーターを使用します。

#### リクエスト

```http
GET /rest/asset/v2/emailtemplate/filter?workspaceId=1&folderId=1360&folderType=Folder&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### 応答

`result`は、`totalItems`、`pageSize`、`currentPage`および`items`配列[電子メールテンプレートオブジェクト &#x200B;](#email-template-object)を含むページオブジェクトです。 項目に`data`が含まれていません。

```json
{
  "success": true,
  "requestId": "33c4#1900ab1402f",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "699d693f27db741b95231274",
        "name": "Cloned Email Template - 1",
        "description": "Clone of original",
        "appType": "marketo",
        "metadata": {
          "createdBy": "defaultUser",
          "createdAt": "2026-02-24T09:02:55Z+0000",
          "createdById": "apiuser@example.com",
          "createdByAepId": "defaultUser",
          "modifiedBy": "defaultUser",
          "modifiedAt": "2026-02-24T09:02:55Z+0000",
          "modifiedById": "apiuser@example.com",
          "modifiedByAepId": "defaultUser"
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "699d693f27db741b95231273",
        "associatedStates": [
          {
            "contentId": "699d693f27db741b95231274",
            "externalId": "1038",
            "state": "draft"
          }
        ],
        "version": 0,
        "appData": {
          "workspaceId": "1",
          "folderId": "1360"
        },
        "externalId": "1038",
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## 作成

メールテンプレートを作成するには、JSON ペイロードを送信します。 `name`と`appData`が必要です。 `appData`には、`folderId`または`workspaceId`のうち1つ以上を含める必要があります。

### フィールドを作成

リクエストは次のフィールドを受け入れます。

| フィールド | タイプ | 説明 |
| --- | --- | --- |
| `name` | string | 必須。 メールテンプレート名。 |
| `description` | string | メールテンプレートの説明： |
| `appData` | オブジェクト | 必須。 テンプレートの保存場所と編集方法：`editorType`、`folderId`、`workspaceId`。 |
| `data` | オブジェクト | メールテンプレートコンテンツ：`html.body`、`text.body`、`text.syncFromHtml`。 |
| `editorContext` | オブジェクト | エディターコンテキスト：`dynamicContent`。 |

### リクエスト

```http
POST /rest/asset/v2/emailtemplate
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Newsletter Template",
  "description": "Core responsive template",
  "appData": {
    "workspaceId": "1",
    "folderId": "1360"
  },
  "data": {
    "html": {
      "body": "<html><body><table><tr><td>Template content</td></tr></table></body></html>"
    },
    "text": {
      "syncFromHtml": true
    }
  }
}
```

### 応答

作成した電子メールテンプレートを[電子メールテンプレートオブジェクト &#x200B;](#email-template-object)として、[ID](#by-id)と同じ形式で返します。

## 更新

テンプレートを更新するには、アセット IDを指定し、変更するフィールドを送信します。 すべてのプロパティはオプションです。 リクエストは、[Create](#create)の説明に従って、次のフィールドを受け入れます。

* `name`
* `description`
* `data`
* `editorContext`

### リクエスト

```http
POST /rest/asset/v2/emailtemplate/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Newsletter Template v2",
  "description": "Updated responsive template"
}
```

### 応答

更新された電子メールテンプレートを[電子メールテンプレートオブジェクト &#x200B;](#email-template-object)として、[ID](#by-id)と同じ形式で返します。

## 状態を管理

メールテンプレートでは、ドラフトと承認されたライフサイクルを使用します。 テンプレートの承認状態を変更するには、状態遷移エンドポイントを使用します。 `contentId`と`action`が必要です。

有効な`action`値は次のとおりです。

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### リクエスト

```http
POST /rest/asset/v2/emailtemplate/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "699d693f27db741b95231274",
  "action": "approve"
}
```

### 応答

移行後の電子メールテンプレートを[電子メールテンプレートオブジェクト &#x200B;](#email-template-object)として、[ID](#by-id)と同じ形式で返します。

## 複製

既存のテンプレートのコピーを作成するには、コピーエンドポイントを使用します。 `assetId`、`newAsset.name`および`newAsset.appData`が必要です。 `newAsset.description`はオプションです。

`newAsset.appData`は、宛先フォルダーまたはワークスペースを識別します。 `folderId`または`workspaceId`の少なくとも1つを含める必要があります。 両方を指定した場合、`workspaceId`はフォルダーのワークスペースと一致する必要があります。

### リクエスト

```http
POST /rest/asset/v2/emailtemplate/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d693f27db741b95231274",
  "newAsset": {
    "name": "Cloned Email Template - 2",
    "description": "Clone of original",
    "appData": {
      "workspaceId": "1",
      "folderId": "1360"
    }
  }
}
```

### 応答

新しい電子メールテンプレートを[電子メールテンプレートオブジェクト &#x200B;](#email-template-object)として、[ID](#by-id)と同じ形式で返します。

## 削除

テンプレートを削除するには、そのアセット IDを指定します。

### リクエスト

```http
POST /rest/asset/v2/emailtemplate/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

このエンドポイントは、パス内のテンプレート IDを取得し、リクエスト本文を定義しません。

### 応答

```json
{
  "success": true,
  "requestId": "5b2e#1900ab140d1"
}
```

### 一括削除

1回のリクエストで、IDごとに複数のメールテンプレートを削除します。 `assetIds`が必要です。 各リクエストは、最大20個のアセットを受け入れます。

他のアセットがアセットを参照している場合でもアセットを削除するには、`ignoreUsedBy`を`true`に設定します。

#### リクエスト

```http
POST /rest/asset/v2/emailtemplate/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d693f27db741b95231274",
    "699d693f27db741b95231280"
  ],
  "ignoreUsedBy": false
}
```

#### 応答

```json
{
  "success": true,
  "requestId": "7a3c#1900ab140e2"
}
```

## 使用者

テンプレートを参照するアセットを取得するには、`usedby` エンドポイントを使用します。 `assetId`が必要です。 `pageIndex`、`pageSize`、`type`はオプションです。

### リクエスト

```http
POST /rest/asset/v2/emailtemplate/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d693f27db741b95231274",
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

```json
{
  "success": true,
  "requestId": "9d4f#1900ab140f3",
  "result": [
    {
      "id": "6a3d138255aab02cd7ace5fc",
      "name": "Test email",
      "appData": {
        "workspaceId": "1",
        "folderId": "11715"
      },
      "channel": "email",
      "contentType": "email",
      "externalId": "146"
    }
  ],
  "pageDetails": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0
  }
}
```

### 一括使用者

指定された各メールテンプレートが使用されているかどうか、および使用されている場所の数（`count`）を返します。 参照アセット自体は返されません。 `assetIds`が必要です。 各リクエストは、最大50個のアセットを受け付けます。

#### リクエスト

```http
POST /rest/asset/v2/emailtemplate/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d693f27db741b95231274",
    "699d693f27db741b95231280"
  ]
}
```

#### 応答

```json
{
  "success": true,
  "requestId": "b15e#1900ab14104",
  "result": [
    {
      "id": "699d693f27db741b95231274",
      "name": "Cloned Email Template - 1",
      "count": 1,
      "used": true
    },
    {
      "id": "699d693f27db741b95231280",
      "name": "Cloned Email Template - 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## メモ

* 一括取得と一括削除は、1回のリクエストにつき最大20個のアセットを受け付けます。 で使用される一括は、最大50を受け入れます。
* フィルターエンドポイントの`pageSize`の最大値は50です。
* 使用可能なフィールドの完全なスキーマには、[&#x200B; エンドポイント参照](https://developer.adobe.com/marketo-apis/api/asset#tag/Email-Templates-(New))を使用します。
