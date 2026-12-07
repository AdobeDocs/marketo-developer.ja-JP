---
title: フラグメント
feature: REST API
description: Marketo Asset REST APIを使用して、フラグメントを取得し、コンテンツと承認状態を管理して、依存関係を調べます。
exl-id: 9dd532d1-1dd7-4581-86dd-1943fab66cbb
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
source-wordcount: '1401'
ht-degree: 8%
---
# フラグメント

フラグメントは、電子メールなどの他のアセットで参照できる、再利用可能なコンテンツアセットです。

完全なAPI スキーマについては、[&#x200B; フラグメントエンドポイントのリファレンス &#x200B;](https://developer.adobe.com/marketo-apis/api/asset#tag/Fragments-(New))を参照してください。

新しい電子メールデザイナーで作成されたフラグメントは、[&#x200B; スニペットを取得](https://developer.adobe.com/marketo-apis/api/asset#operation/getSnippetUsingGET) （`GET /rest/asset/v1/snippets.json`）など、v1 スニペットエンドポイントの応答に表示される場合があります。 一部のフィールドはnullまたは不完全である可能性があります。 アセットの詳細については、この記事のエンドポイントを使用してください。 フラグメントを一覧表示するには、[&#x200B; フィルターエンドポイント &#x200B;](#filter) （`GET /rest/asset/v2/fragment/filter`）を使用します。

フラグメントは、アセット `id` （例：`699d6a06ee4ffd32f6a3604a`）によって識別されます。 パスと次のフィールドで、このIDを使用します。

* `contentId`
* `assetId`
* `assetIds`

フラグメントのMarketo IDは`externalId`で返されます。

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
| [IDでフラグメントを取得](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_fragment) | フラグメントのワークスペースでのAssetsの読み取り専用またはAssetsの読み取り/書き込み |
| [一括取得フラグメント &#x200B;](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_fragment) | 各フラグメントのワークスペースでの読み取り専用Assetsまたは読み取り書き込みAssets |
| [&#x200B; リストフラグメント &#x200B;](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_fragment) | 要求されたワークスペース （または`folderId`のワークスペース）の読み取り専用Assetsまたは読み取り書き込みAssets |
| [&#x200B; フラグメントを作成](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_fragment) | 宛先ワークスペースでのAssetsの読み書き |
| [&#x200B; フラグメントの更新](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_fragment) | フラグメントのワークスペースでのAssetsの読み書き |
| [&#x200B; コピーフラグメント &#x200B;](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_fragment) | ソースフラグメントのワークスペースと宛先ワークスペースの両方でのAssetsの読み取りと書き込み |
| [&#x200B; フラグメントステータスの更新](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_fragment) | フラグメントのワークスペースでのAssetsの読み書き |
| [&#x200B; フラグメントを削除](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_fragment) | フラグメントのワークスペースでのAssetsの読み書き |
| [&#x200B; フラグメントの一括削除](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_fragment) | 各フラグメントのワークスペースでのAssetsの読み書き |
| [によって使用されるGet フラグメント：](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_fragment) | 読み取り専用のAssetsまたは読み取り専用のAssets |
| [一括取得フラグメントは](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_fragment)様が使用しています | 読み取り専用のAssetsまたは読み取り専用のAssets |

リクエストが`workspaceId`を`folderId`と共に提供する場合、`workspaceId`はそのフォルダーのワークスペースと一致する必要があります。

## 応答

正常な応答には、`success`、`requestId`、およびほとんどのエンドポイントに対して`result`が含まれます。 ほとんどのエンドポイントは、`result`を[&#x200B; フラグメントオブジェクト &#x200B;](#fragment-object)の配列として返します。 フィルターエンドポイントは[&#x200B; ページオブジェクト &#x200B;](#filter)を返し、削除エンドポイントは`result`を返しません。

### フラグメントオブジェクト

フラグメントオブジェクトには、次のフィールドが含まれます。

| フィールド | タイプ | 説明 |
| --- | --- | --- |
| `id` | string | フラグメントのアセット ID。 |
| `name` | string | フラグメント名： |
| `description` | string | フラグメントの説明： |
| `appType` | string | アセットのアプリケーションタイプ。 |
| `metadata` | オブジェクト | アセットの監査情報。 [&#x200B; メタデータ &#x200B;](#metadata)を参照してください。 |
| `settings` | オブジェクト | フラグメント設定： `fragmentType` （文字列）、`fragmentSubType` （文字列）および`supportedChannels` （文字列の配列）が含まれます。 |
| `thumbnail` | オブジェクト | `url`が含まれます：サムネイル画像（通常はbase64でエンコードされたデータ URI）。 |
| `status` | string | フラグメントのステータス。 |
| `state` | string | このバージョンのフラグメントの状態。 |
| `virtualId` | string | フラグメントのすべてのバージョンで共有される識別子。 |
| `associatedStates` | 配列 | アセットのバージョン/ステート（ドラフトや承認など）。 各エントリには、`contentId`、`externalId`および`state`が含まれています。 |
| `appData` | オブジェクト | フラグメントの場所。 `editorType`、`folderId`、`workspaceId`が含まれます。 |
| `externalId` | string | フラグメントのMarketo ID。 |
| `editorContext` | オブジェクト | エディターのコンテキスト： `dynamicContent` （オブジェクト）が含まれています。 |
| `scriptEngine` | string | フラグメントに使用されるスクリプトエンジン。 |
| `themeId` | string | フラグメントに関連付けられたテーマのID。 |
| `data` | オブジェクト | フラグメントのコンテンツ： `html.body` （文字列）、`text.body` （文字列）、`text.syncFromHtml` （ブール値）が含まれます。 返品者：<ul><li>IDで取得</li><li>一括取得</li><li>作成</li><li>更新</li><li>複製</li><li>フラグメントステータスの更新</li></ul>フィルターによって返されません。 |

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

アセット ID、IDのリスト、フィルターエンドポイントを使用して、フラグメントメタデータを取得できます。

### ID 別

コンテンツを含む単一のフラグメントを返します。

#### リクエスト

```http
GET /rest/asset/v2/fragment/{id}
x-app-type: marketo
```

#### 応答

```json
{
  "success": true,
  "requestId": "fa0f#1900ab15001",
  "result": [
    {
      "id": "699d6a06ee4ffd32f6a3604a",
      "name": "Test Fragment - 1",
      "description": "Test fragment",
      "appType": "marketo",
      "metadata": {
        "createdBy": "defaultUser",
        "createdAt": "2026-02-24T09:06:14Z+0000",
        "createdById": "apiuser@example.com",
        "createdByAepId": "defaultUser",
        "modifiedBy": "defaultUser",
        "modifiedAt": "2026-02-24T09:06:14Z+0000",
        "modifiedById": "apiuser@example.com",
        "modifiedByAepId": "defaultUser"
      },
      "settings": {
        "fragmentType": "visual",
        "supportedChannels": [
          "email"
        ]
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "699d6a06ee4ffd32f6a36049",
      "associatedStates": [
        {
          "contentId": "699d6a06ee4ffd32f6a3604a",
          "externalId": "1",
          "state": "draft"
        }
      ],
      "appData": {
        "workspaceId": "1",
        "folderId": "1364"
      },
      "externalId": "1",
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<div><h1>Fragment content</h1></div>"
        },
        "text": {
          "body": "Fragment content",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### 一括取得

1つのリクエストで、コンテンツを含むIDで複数のフラグメントを取得します。 `assetIds`が必要です。 各リクエストは、最大20個のアセットを受け入れます。

#### リクエスト

```http
POST /rest/asset/v2/fragment/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ]
}
```

#### 応答

応答の形式は[By ID](#by-id)と同じで、`result`のアセットごとに[&#x200B; フラグメントオブジェクト &#x200B;](#fragment-object)が1つあります。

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
| `name` | string | フラグメント名で結果をフィルタリングします。 |
| `fragmentType` | string | フラグメントタイプ別に結果をフィルタリングします。 |
| `sortKey` | string | 結果の並べ替えに使用するフィールドを選択します。 |
| `sortOrder` | string | 並べ替え方向を`ASC`または`DESC`に設定します。 |
| `isCreatedByMe` | boolean | 現在のユーザーが作成したアセットに結果を制限します。 |
| `isModifiedByMe` | boolean | 結果を、現在のユーザーが最後に変更したアセットに制限します。 |
| `scriptEngine` | string | スクリプトエンジン設定で結果をフィルタリングします。 |
| `isValueNonNullable` | string | 値がnull不可であるかどうかに基づいてフィルタリングします。 |
| `includeArchived` | boolean | アーカイブされたアセットが結果に含まれます。 |

名前でフラグメントを検索するには、`name` パラメーターを使用します。

#### リクエスト

```http
GET /rest/asset/v2/fragment/filter?workspaceId=1&fragmentType=visual&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### 応答

`result`は、`totalItems`、`pageSize`、`currentPage`および`items`配列[&#x200B; フラグメントオブジェクト &#x200B;](#fragment-object)を含むページオブジェクトです。 項目に`data`が含まれていません。

```json
{
  "success": true,
  "requestId": "f9cc#1900ab1504a",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "699d6a06ee4ffd32f6a3604a",
        "name": "Test Fragment - 1",
        "description": "Test fragment",
        "appType": "marketo",
        "metadata": {
          "createdBy": "defaultUser",
          "createdAt": "2026-02-24T09:06:14Z+0000",
          "createdById": "apiuser@example.com",
          "createdByAepId": "defaultUser",
          "modifiedBy": "defaultUser",
          "modifiedAt": "2026-02-24T09:06:14Z+0000",
          "modifiedById": "apiuser@example.com",
          "modifiedByAepId": "defaultUser"
        },
        "settings": {
          "fragmentType": "visual",
          "supportedChannels": [
            "email"
          ]
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "699d6a06ee4ffd32f6a36049",
        "associatedStates": [
          {
            "contentId": "699d6a06ee4ffd32f6a3604a",
            "externalId": "1",
            "state": "draft"
          }
        ],
        "appData": {
          "workspaceId": "1",
          "folderId": "1364"
        },
        "externalId": "1",
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## 作成

フラグメントを作成するには、JSON ペイロードを送信します。 `name`、`appData`および`settings`が必要です。 `appData`には`folderId`または`workspaceId`のうち少なくとも1つが含まれている必要があり、`settings`には`fragmentType`と`supportedChannels`が含まれている必要があります。

### フィールドを作成

リクエストは次のフィールドを受け入れます。

| フィールド | タイプ | 説明 |
| --- | --- | --- |
| `name` | string | 必須。 フラグメント名： |
| `description` | string | フラグメントの説明： |
| `appData` | オブジェクト | 必須。 フラグメントの保存場所と編集方法：`editorType`、`folderId`、`workspaceId`。 |
| `settings` | オブジェクト | 必須。`fragmentType` （必須）フラグメントカテゴリを識別します。 `fragmentSubType`は、フラグメント形式をさらに定義します。`supportedChannels` （必須）フラグメントを使用できるチャネルを一覧表示します。 |
| `data` | オブジェクト | フラグメントコンテンツ : `html.body`、`text.body`、`text.syncFromHtml`。 |
| `editorContext` | オブジェクト | エディターコンテキスト：`dynamicContent`。 |

### リクエスト

```http
POST /rest/asset/v2/fragment
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test Fragment - 1",
  "description": "Test fragment",
  "appData": {
    "workspaceId": "1",
    "folderId": "1364"
  },
  "settings": {
    "fragmentType": "visual",
    "supportedChannels": [
      "email"
    ]
  },
  "data": {
    "html": {
      "body": "<div><h1>Fragment content</h1></div>"
    }
  }
}
```

### 応答

作成したフラグメントを[&#x200B; フラグメントオブジェクト &#x200B;](#fragment-object)として、[ID](#by-id)と同じ形式で返します。

## 更新

フラグメントを更新するには、アセット IDを指定し、変更するフィールドを送信します。 すべてのプロパティはオプションであり、`settings` フィールドは必須ではありません。 リクエストは、[Create](#create)の説明に従って、次のフィールドを受け入れます。

* `name`
* `description`
* `data`
* `editorContext`
* `settings`

### リクエスト

```http
POST /rest/asset/v2/fragment/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test Fragment - 1 v2",
  "description": "Updated test fragment",
  "data": {
    "html": {
      "body": "<div><h1>Updated fragment content</h1></div>"
    }
  }
}
```

### 応答

更新されたフラグメントを[&#x200B; フラグメントオブジェクト &#x200B;](#fragment-object)として、[ID](#by-id)と同じ形式で返します。

## 状態を管理

フラグメントでは、ドラフトと承認されたライフサイクルを使用します。 フラグメントの承認状態を変更するには、状態遷移エンドポイントを使用します。 `contentId`と`action`が必要です。

有効な`action`値は次のとおりです。

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### リクエスト

```http
POST /rest/asset/v2/fragment/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "699d6a06ee4ffd32f6a3604a",
  "action": "approve"
}
```

### 応答

移行後のフラグメントを[&#x200B; フラグメントオブジェクト &#x200B;](#fragment-object)として、[ID](#by-id)と同じ形式で返します。

## 複製

既存のフラグメントのコピーを作成するには、コピーエンドポイントを使用します。 `assetId`、`newAsset.name`および`newAsset.appData`が必要です。 `newAsset.description`はオプションです。

`newAsset.appData`は、宛先フォルダーまたはワークスペースを識別します。 `folderId`または`workspaceId`の少なくとも1つを含める必要があります。 両方を指定した場合、`workspaceId`はフォルダーのワークスペースと一致する必要があります。

### リクエスト

```http
POST /rest/asset/v2/fragment/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d6a06ee4ffd32f6a3604a",
  "newAsset": {
    "name": "Test Fragment - 1 copy",
    "description": "Cloned fragment",
    "appData": {
      "workspaceId": "1",
      "folderId": "1364"
    }
  }
}
```

### 応答

新しいフラグメントを[&#x200B; フラグメントオブジェクト &#x200B;](#fragment-object)として、[ID](#by-id)と同じ形式で返します。

## 削除

フラグメントを削除するには、そのアセット IDを指定します。

### リクエスト

```http
POST /rest/asset/v2/fragment/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

このエンドポイントは、パス内のフラグメント IDを取得し、リクエスト本文を定義しません。

### 応答

```json
{
  "success": true,
  "requestId": "2e6b#1900ab15112"
}
```

### 一括削除

1回のリクエストでIDごとに複数のフラグメントを削除します。 `assetIds`が必要です。 各リクエストは、最大20個のアセットを受け入れます。

他のアセットがアセットを参照している場合でもアセットを削除するには、`ignoreUsedBy`を`true`に設定します。

#### リクエスト

```http
POST /rest/asset/v2/fragment/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ],
  "ignoreUsedBy": false
}
```

#### 応答

```json
{
  "success": true,
  "requestId": "4f8d#1900ab15123"
}
```

## 使用者

フラグメントを参照するアセットを取得するには、`usedby` エンドポイントを使用します。 `assetId`が必要です。 `pageIndex`、`pageSize`、`type`はオプションです。

### リクエスト

```http
POST /rest/asset/v2/fragment/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d6a06ee4ffd32f6a3604a",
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
  "requestId": "6a1c#1900ab15134",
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

指定された各フラグメントが使用されているかどうか、および使用されている場所の数（`count`）を返します。 参照アセット自体は返されません。 `assetIds`が必要です。 各リクエストは、最大50個のアセットを受け付けます。

#### リクエスト

```http
POST /rest/asset/v2/fragment/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ]
}
```

#### 応答

```json
{
  "success": true,
  "requestId": "8c3e#1900ab15145",
  "result": [
    {
      "id": "699d6a06ee4ffd32f6a3604a",
      "name": "Test Fragment - 1",
      "count": 1,
      "used": true
    },
    {
      "id": "699d6a06ee4ffd32f6a36050",
      "name": "Test Fragment - 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## メモ

* 一括取得と一括削除は、1回のリクエストにつき最大20個のアセットを受け付けます。 で使用される一括は、最大50を受け入れます。
* フィルターエンドポイントの`pageSize`の最大値は50です。
* 使用可能なフィールドの完全なスキーマには、[&#x200B; エンドポイント参照](https://developer.adobe.com/marketo-apis/api/asset#tag/Fragments-(New))を使用します。
