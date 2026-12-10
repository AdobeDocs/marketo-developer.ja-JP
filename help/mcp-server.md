---
title: Marketo Engage MCP サーバー
description: AI アシスタントをMarketo Engage MCP サーバーに接続し、クライアント資格情報を設定する方法を説明します。
exl-id: ab446e56-6250-4af5-b03e-162991d09a5c
autotag-review: '2026-06-02T13:31:15.329Z'
TQID: 'https://experienceleague.adobe.com/PJJm7yv8HmbwMB2fsnfDCXs8zprDJK5Q5z2uiiCJRZI'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: c2dbad80-0f5c-4d96-a798-2a65f93b8721
    internal-label: Assets
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
  - id: e2290edd-b061-4880-9d79-dee306cf5aa9
    internal-label: Implementation
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
source-git-commit: 65731bff35cc3480b29193e745d0d38096696787
workflow-type: tm+mt
source-wordcount: '2622'
ht-degree: 2%
---

# [!DNL Marketo Engage] MCP サーバー

モデルコンテキストプロトコル（MCP）は、AI ツールを外部サービスに接続するオープンスタンダードです。 [!DNL Marketo Engage] MCP サーバーは、AI アシスタントを[!DNL Marketo]に接続します。 このページを使用して、接続を設定および検証します。 ツールの検出、可用性の要件、マーケティングプロンプトの例については、[MCP操作とプロンプトの例](mcp-server-operations.md)を参照してください。

AI ツールがMCP サーバーを呼び出すと、サーバーはそのリクエストの資格情報を使用して、対応するREST API呼び出しを実行します。 サーバーサイドソフトウェアをインストール、デプロイ、または実行する必要はありません。

>[!IMPORTANT]
>
>Model Context Protocol （MCP）は、新しいオープンソース標準であり、セキュリティや信頼性に関するリスクを提示します。 Adobe MCP サーバーの統合および関連ドキュメントは、「現状のまま」でいかなる保証もなく提供されません。
>MCP クライアントまたはサーバーをAdobe製品に接続することは、お客様が選択した設定であり、お客様はMCP統合のセキュリティと適合性を評価する責任があります。 アドビは、設定ミス、MCP の誤用、サードパーティ実装の脆弱性、または MCP 対応ワークフローを通じて実行された意図しないアクションから発生する問題について、一切の責任を負いません。
>リスクを軽減するために、Adobeでは、本番稼働前にサンドボックス環境で統合をテストし、MCPで開始されるすべてのアクションと応答を慎重にレビューおよび検証してから、確認または依存することを推奨しています。

## ユースケース

役割のプロンプトを見つけるには、[&#x200B; ペルソナ別のプロンプト例](mcp-server-operations.md#prompt-examples)を参照してください。

サーバーは[!DNL Marketo]個のデータと操作へのアクセスを提供します。 AI アシスタントは、返されたデータを使用して結果を分析したり、ワークフローを調整したりします。 以下に例を示します。

| 役割 | ゴール | ワークフローの例 |
| ---- | ---- | ---------------- |
| マーケティングユーザー | インスタンスの理解 | プログラム、フォルダー、チャネル、リードが記録したアクティビティを調査します。 |
| マーケティングユーザー | パフォーマンスを分析 | 定義されたレポートウィンドウでメールエンゲージメントを比較し、ダウンロード可能なレポートを準備します。 |
| マーケティングユーザー | マーケティングアセットの準備 | プログラムの作成、オーディエンスの作成、レビュー用の登録フォームの準備などをおこないます。 |
| 管理者 | 共有アセットの管理 | 複数のキャンペーンで使用されているプログラムタグ、地域プログラムのコピー、スマートリストを変更する前に確認しましょう。 |
| 開発者 | キャンペーン設定の更新 | スマートリストのルールやキャンペーンフローの設定を確認し、承認済みの変更を適用できます。 |
| 管理者または開発者 | システムをまたいでデータを統合 | マーケティング活動とCRM結果を比較するか、承認済みの[!DNL Slack]宛先のリード概要を準備します。 |

CRMへのアクセス、[!DNL Slack] メッセージ、ファイルの生成には、AI アシスタントの個別のツールと権限が必要です。 [!DNL Marketo] MCP サーバーが提供する機能ではありません。 ワークフローを開始する前に、利用可能なツールを確認し、変更とデータ共有の宛先を承認する前に確認します。

## [!DNL Marketo Engage] MCPの機能と機能なし

MCPの範囲を把握することで、AI ツールを導入する前に期待値を設定することができます。

**MCP実行：**

* 標準のREST APIを使用して、[!DNL Marketo]個のデータと機能へのアクセスを提供します
* 各リクエストで指定した資格情報を使用して、API呼び出しを実行します
* 複数の同時ユーザーをサポートし、それぞれが独自の資格情報で接続されています
* OAuth トークンの自動更新を処理します。 トークンの有効期限を管理する必要はありません
* テナントが分離された環境内で運用できるため、データが他のユーザーのセッションと競合することはありません

**MCPが次の操作を行っていません：**

* AIまたはマシンラーニングモデルを使用、ホスト、実行します。 AI ツールは、MCPではなく、AI処理をすべて実行します
* 顧客データを含むあらゆるデータを活用する、または学習する
* 予測、提案、意思決定の促進： 意思決定は、下流のAI ツールやユーザーの責任です
* リクエスト間で、資格情報、リクエストデータ、またはセッション状態を保存または保持する
* サーバーサイドソフトウェアのインストール、デプロイ、管理が必要

MCPのリクエストおよび対応には、リードレベルのデータや個人情報を含めることができます。 データの書き出しや他のサービスとの共有をおこなう前に、タスクに必要なフィールドのみをリクエストし、組織のポリシーに従ってください。

## 前提条件

* REST API アクセスが有効になっている[!DNL Marketo] インスタンス
* Munchkin アカウント IDに対するMCP アクセスの有効化
* [!DNL Marketo] LaunchPointでAPI資格情報を作成するための管理者アクセス
* ストリーミング可能なHTTPおよびカスタムリクエストヘッダーをサポートするMCP対応AI クライアント
* MCP サーバーURLへのネットワーク アクセス：`https://marketo-mcp.adobe.io/mcp`

## Marketo資格情報の取得

[!DNL Marketo] インスタンスには次の値が必要です。

* **クライアント ID**
* **クライアント秘密鍵**
* **Munchkin アカウント ID**

既に使用している場合は、[AI ツールの設定](#configure-your-ai-tool)にスキップします。

### クライアント IDとクライアント秘密鍵

1. **[!UICONTROL 管理者]** > **[!UICONTROL LaunchPoint]**&#x200B;に移動します。
1. API サービスを選択します。 お持ちでない場合は、**[!UICONTROL New]** > **[!UICONTROL New Service]**&#x200B;を選択し、サービスタイプとして&#x200B;**[!UICONTROL Custom]**&#x200B;を選択して、専用のAPI ユーザーを割り当てます。
1. Select **[!UICONTROL 詳細を表示]**&#x200B;し、**[!UICONTROL クライアント ID]**&#x200B;および&#x200B;**[!UICONTROL クライアントシークレット]**&#x200B;の値をコピーします。

### Munchkin アカウント ID

1. **[!UICONTROL 管理者]** > **[!UICONTROL Munchkin]**&#x200B;に移動します。
1. **[!UICONTROL Munchkin アカウント ID]**&#x200B;をコピーします。 形式は`XXX-XXX-XXX`で、インスタンス URLのプレフィックスと一致します。

## AI ツールの設定

ツールによって設定が少し異なります。 この節では、一般的なツールの接続例を示します。

>[!TIP]
>
>複数の[!DNL Marketo] インスタンスに接続するには、MCP設定に一意の名前`marketo-prod`と`marketo-staging`を持つ個別のエントリを追加し、それぞれに対応する資格情報を付けます。

>[!BEGINTABS]

>[!TAB  クラウド デスクトップ ]

### Claude Desktop/Web {#claude-desktop}

Claudeは、ホストされているMCP サーバーに直接接続します。 Node.jsをインストールしたり、ブリッジをダウンロードしたり、`claude_desktop_config.json`を編集したりする必要はありません。

1. **[!UICONTROL カスタマイズ]** > **[!UICONTROL コネクタ]**&#x200B;に移動します。
1. Select **[!UICONTROL Add]** > **[!UICONTROL カスタムコネクタを追加]**。
1. `https://marketo-mcp.adobe.io/mcp`と入力し、**[!UICONTROL 続行]**&#x200B;を選択します。
1. コネクタ名を入力し、サインイン方法に「**[!UICONTROL ログインなし]**」を選択します。
1. **[!UICONTROL その他のオプション]**&#x200B;で、**[!UICONTROL 追加ヘッダー]**&#x200B;を選択し、カスタムヘッダーまでスクロールして…必要な各ヘッダーを追加します。

   | ヘッダー | 値 |
   | ------ | ----- |
   | `X-Marketo-Client-Id` | クライアント ID |
   | `X-Marketo-Client-Secret` | クライアント秘密鍵 |
   | `X-Marketo-Munchkin-Id` | Munchkin アカウント ID |

1. Select **[!UICONTROL 追加]**。

グループ版およびエンタープライズ版のプランの場合、所有者または承認済みの管理者は、メンバーが接続する前に、**[!UICONTROL 組織設定]** > **[!UICONTROL コネクタ]**&#x200B;の下でコネクタを追加する必要があります。 Claudeがカスタムヘッダー名を承認しない場合は、Anthropic サポートに連絡して承認をリクエストしてください。

コネクタを追加したら、それを使用する会話ごとにチャットコンポーザーからコネクタを有効にします。 [Claudeのリモート MCP コネクタのヘルプ &#x200B;](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp){target="_blank"}を参照してください。

>[!TAB  カーソル ]

### カーソル {#cursor}

ユーザーアカウントの`~/.cursor/mcp.json`の`mcpServers`またはプロジェクトディレクトリの`.cursor/mcp.json`の`marketo` エントリを追加します。 既存のサーバーを保持し、資格情報のプレースホルダーを値に置き換えます。

```json
{
  "mcpServers": {
    "marketo": {
      "url": "https://marketo-mcp.adobe.io/mcp",
      "headers": {
        "X-Marketo-Client-Id": "YOUR-CLIENT-ID",
        "X-Marketo-Client-Secret": "YOUR-CLIENT-SECRET",
        "X-Marketo-Munchkin-Id": "YOUR-MUNCHKIN-ID"
      }
    }
  }
}
```

クライアントのMCP設定でサーバーがオンになっていることを確認します。 [&#x200B; カーソルのMCP ヘルプ &#x200B;](https://docs.grok.com/build/agents-window/mcp){target="_blank"}を参照してください。

>[!TAB Claude Code CLI]

### Claude Code （CLI） {#claude-code}

ターミナルで次のコマンドを実行し、資格情報を代入します。

```bash
claude mcp add --transport http marketo \
  https://marketo-mcp.adobe.io/mcp \
  --header "X-Marketo-Client-Id: YOUR-CLIENT-ID" \
  --header "X-Marketo-Client-Secret: YOUR-CLIENT-SECRET" \
  --header "X-Marketo-Munchkin-Id: YOUR-MUNCHKIN-ID"
```

このコマンドは、現在のプロジェクトのサーバーとユーザーアカウントを追加します。 プロジェクト全体で使用できるようにするには、`--scope user`を追加します。 Claude Codeで接続を確認するには、`/mcp`を実行します。 [Claude CodeのMCP ヘルプ &#x200B;](https://code.claude.com/docs/en/mcp){target="_blank"}を参照してください。

コマンドは、指定されたヘッダー値をクライアント設定に格納します。

>[!TAB OpenAI Codex]

### OpenAI Codex {#codex}

次の項目を`~/.codex/config.toml`に追加し、既存の設定を保持します。

```toml
[mcp_servers.marketo]
url = "https://marketo-mcp.adobe.io/mcp"

[mcp_servers.marketo.env_http_headers]
X-Marketo-Client-Id = "MARKETO_CLIENT_ID"
X-Marketo-Client-Secret = "MARKETO_CLIENT_SECRET"
X-Marketo-Munchkin-Id = "MARKETO_MUNCHKIN_ID"
```

Codexを実行するプロセスの環境で`MARKETO_CLIENT_ID`、`MARKETO_CLIENT_SECRET`および`MARKETO_MUNCHKIN_ID`を設定します。 `env_http_headers`の値は環境変数名で、資格情報ではありません。

新しいCodex セッションを開始し、`/mcp`を実行して接続を確認します。 [OpenAIのCodex MCP ヘルプ &#x200B;](https://learn.chatgpt.com/docs/extend/mcp?surface=cli){target="_blank"}を参照してください。

>[!TAB Gemini CLI]

### Gemini CLI

[!DNL Marketo Engage] MCP サーバーをユーザー設定に追加するには、シェル環境で`MARKETO_CLIENT_ID`、`MARKETO_CLIENT_SECRET`および`MARKETO_MUNCHKIN_ID`を設定します。 次に、次のコマンドを実行します。

```bash
gemini mcp add --transport http -s user marketo https://marketo-mcp.adobe.io/mcp \
  -H "X-Marketo-Client-Id: $MARKETO_CLIENT_ID" \
  -H "X-Marketo-Client-Secret: $MARKETO_CLIENT_SECRET" \
  -H "X-Marketo-Munchkin-Id: $MARKETO_MUNCHKIN_ID"
```

保存されたヘッダーの値は、環境変数参照ではなく資格情報です。 設定ファイルを保護し、バージョン管理にコミットしないでください。

代わりに1つのプロジェクトにサーバーを追加するには、`-s user`を省略して、プロジェクトディレクトリからコマンドを実行します。 サーバーを手動で設定するには、`.gemini/settings.json`または`~/.gemini/settings.json`の`mcpServers`の下に同じサーバーとヘッダーの値を追加します。

セッションを再起動し、`/mcp`を実行して接続を確認します。 [Gemini CLIのMCP ヘルプ &#x200B;](https://geminicli.com/docs/tools/mcp-server/){target="_blank"}を参照してください。

>[!TAB VS Code with GitHub Copilot]

### VS CodeとGitHub Copilot {#vscode}

ガイド付き設定でサーバーをCopilotに追加するには：

1. Copilot チャットセッションで、Copilot インターフェイスを選択します。
1. **[!UICONTROL チャット：カスタマイズを開く]**&#x200B;を実行し、**[!UICONTROL MCP サーバー]**/**[!UICONTROL サーバーを追加]**&#x200B;を選択します。
1. サーバー名と`https://marketo-mcp.adobe.io/mcp`を入力してください。
1. Select **[!UICONTROL HTTP]**&#x200B;で、**[!UICONTROL グローバル]** > **[!UICONTROL コパイロット グローバル]**&#x200B;を選択します。
1. 次の3つの必須ヘッダーを追加します。

   | ヘッダー | 値 |
   | ------ | ----- |
   | `X-Marketo-Client-Id` | `${MARKETO_CLIENT_ID}` |
   | `X-Marketo-Client-Secret` | `${MARKETO_CLIENT_SECRET}` |
   | `X-Marketo-Munchkin-Id` | `${MARKETO_MUNCHKIN_ID}` |

1. VS Codeまたはリモートホストを実行する環境で、3つの環境変数を設定します。
1. 設定を保存し、新しいCopilot セッションを開始します。

サーバーの信頼に関するプロンプトを確認します。 次に、Copilotに対して使用可能な[!DNL Marketo]個のチャネルを一覧表示して、接続を確認するように依頼します。

ガイド付き設定なしでサーバーを設定するには、このエントリを`~/.copilot/mcp-config.json`の`mcpServers`に追加するか、`COPILOT_HOME`を設定した場合は`$COPILOT_HOME/mcp-config.json`に追加します。 既存のサーバーを保存します。

```json
{
  "mcpServers": {
    "marketo": {
      "type": "http",
      "url": "https://marketo-mcp.adobe.io/mcp",
      "tools": ["*"],
      "headers": {
        "X-Marketo-Client-Id": "${MARKETO_CLIENT_ID}",
        "X-Marketo-Client-Secret": "${MARKETO_CLIENT_SECRET}",
        "X-Marketo-Munchkin-Id": "${MARKETO_MUNCHKIN_ID}"
      }
    }
  }
}
```

ネイティブ コパイロット設定では、`mcpServers`および`${MARKETO_CLIENT_ID}`参照が使用されます。 `.vscode/mcp.json`などのエディター管理ファイルでは、個別の`servers`形式と`${env:MARKETO_CLIENT_ID}`参照を使用します。 コパイロット設定では、これらのファイルは直接読み取られません。適格な定義のみを転送できます。 2つの形式を混在させないでください。 [VS CodeのMCP設定ヘルプ &#x200B;](https://code.visualstudio.com/docs/agents/reference/mcp-configuration){target="_blank"}を参照してください。

>[!TAB  コパイロット スタジオ ]

### Copilot Studio

MCP ツールを追加する前に、エージェントの生成オーケストレーションをオンにします。 カスタムコネクタを使用して、必要な3つの[!DNL Marketo] ヘッダーをすべて定義します。 MCP オンボーディングウィザードの単一のAPI キーヘッダーは、3つの値をすべて提供するわけではありません。

エージェントの&#x200B;**[!UICONTROL ツール]** ページで、**[!UICONTROL ツールの追加]** > **[!UICONTROL 新しいツール]** > **[!UICONTROL カスタムコネクタ]**&#x200B;を選択します。 Power Appsで、カスタムコネクタを作成し、**[!UICONTROL Swagger エディター]**&#x200B;を使用して次の定義を入力します。

```yaml
swagger: '2.0'
info:
  title: Marketo MCP Server
  description: Connect to the Marketo MCP server.
  version: 1.0.0
host: marketo-mcp.adobe.io
basePath: /
schemes:
  - https
paths:
  /mcp:
    post:
      summary: Marketo MCP Server
      description: Invoke the Marketo MCP server.
      operationId: InvokeServer
      x-ms-agentic-protocol: mcp-streamable-1.0
      parameters:
        - name: X-Marketo-Client-Id
          in: header
          description: Client ID.
          type: string
          required: true
        - name: X-Marketo-Client-Secret
          in: header
          description: Client secret.
          type: string
          required: true
        - name: X-Marketo-Munchkin-Id
          in: header
          description: Munchkin ID.
          type: string
          required: true
      responses:
        '200':
          description: Immediate Response
securityDefinitions: {}
security: []
```

コネクタを保存または更新し、Copilot Studioに戻ります。 コネクタをエージェントに追加し、コネクタの&#x200B;**[!UICONTROL 入力]** セクションを開きます。 各ヘッダーを入力として追加し、その値を接続または制御されたPower Fx式から入力します。 OpenAPIの定義およびエージェントの手順に資格情報を含めないでください。

既存のコネクタのOpenAPI定義を更新する場合は、コネクタを使用する各エージェントでコネクタを削除して再追加します。 エージェントは、変更が使用可能になる前に、コネクタ入力を更新する必要があります。

>[!IMPORTANT]
>
>Copilot Studioのカスタムヘッダーのサポートでは、`X-`で始まるヘッダー名の転送に問題があります。 3つのMarketo ヘッダー名がすべてサーバーに届いていることを確認します。 ヘッダーが転送されない場合は、Microsoft サポートにお問い合わせください。Marketo MCP サーバーには名前が必要なため、名前を変更しないでください。

エージェントを既存のMCP サーバーに接続する方法については、[Microsoftのヘルプを参照してください](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent){target="_blank"}および[Copilot StudioのMCP コネクタにカスタムヘッダーを追加する](https://microsoft.github.io/mcscatblog/posts/mcp-custom-headers/){target="_blank"}。

>[!TAB  グリアン ]

### Glean {#glean}

`https://marketo-mcp.adobe.io/mcp`を追加するには、[GleanのMCP サーバー設定ヘルプ &#x200B;](https://docs.glean.com/administration/tools/connect-remote-mcp-servers-to-glean){target="_blank"}に従ってください。 最初に&#x200B;**[!UICONTROL コネクタ]** カタログを確認してください。 カスタムサーバーまたは非公開サーバーの場合は、**[!UICONTROL Admin Console]** > **[!UICONTROL Platform]** > **[!UICONTROL ツール]** > **[!UICONTROL MCP サーバーからツールを読み込む]**&#x200B;を使用します。

[Glean サポートチームは、以下のカスタムヘッダー](https://docs.glean.com/administration/tools/mcp-custom-headers){target="_blank"}を設定する必要があります。 サポートリクエストにサーバー名、URL、必要なヘッダー名を含め、資格情報の値の安全な処理を調整します。 標準のAPI キー接続だけでは、3つのヘッダーすべてを提供することはできません。

| ヘッダー | 値 |
| ------ | ----- |
| `X-Marketo-Client-Id` | クライアント ID |
| `X-Marketo-Client-Secret` | クライアント秘密鍵 |
| `X-Marketo-Munchkin-Id` | Munchkin アカウント ID |

Gleanがヘッダーがアクティブであることを確認したら、他のユーザーがツールを使用できるようにする前に、読み取り専用リクエストで接続をテストします。

>[!TAB その他のツール ]

### 他社製品 {#other-tools}

Adobeは[!DNL Marketo] MCP サーバーをホストし、パブリック URLで公開します。 ストリーミング可能なHTTP トランスポート経由でリモートサーバーをサポートするMCP クライアントは、接続されます。
直接リモート HTTP接続をサポートするクライアントには、ブリッジやローカルにインストールされたサーバーソフトウェアは必要ありません。 お使いのツールが上記に記載されていない場合は、以下の接続の詳細を使用して手動で設定します。

**接続の詳細：**

| 設定 | 値 |
| ------- | ----- |
| 運輸 | HTTP （ストリーミング可能なHTTP） |
| サーバーURL | `https://marketo-mcp.adobe.io/mcp` |

**認証ヘッダー：**

各リクエストで3つのヘッダーをすべて送信します。 サーバーのURLとヘッダーを入力する場所は、ツールによって異なりますので、そのMCP ドキュメントを参照してください。

| ヘッダー | 値 |
| ------ | ----- |
| `X-Marketo-Client-Id` | クライアント ID |
| `X-Marketo-Client-Secret` | クライアント秘密鍵 |
| `X-Marketo-Munchkin-Id` | Munchkin アカウント ID |

ツールがJSON設定を受け入れる場合は、[&#x200B; カーソル &#x200B;](#cursor)または[VS コード &#x200B;](#vscode)の例から始め、ツールのスキーマに合わせてキーと環境変数の構文を調整します。

>[!ENDTABS]

接続後、AI アシスタントに[!DNL Marketo] MCP サーバーを使用して、データを変更することなく利用可能なチャネルを一覧表示するように依頼します。 ツール呼び出しとその応答を調べて、リクエストが意図したサーバーを使用し、接続または認証エラーなしでデータを返すことを確認します。

## 使用可能な操作 {#available-operations}

固定のコマンドリストに頼るのではなく、接続されたアシスタントを使用して、現在のツールを検出します。 検出プロンプトとクライアント資格情報の制限については、[利用可能な操作を見つける](mcp-server-operations.md#supported-operations)を参照してください。

プログラム、キャンペーン、オーディエンス、フォーム、レポートを対象とするタスク指向の例については、[&#x200B; プロンプトの例](mcp-server-operations.md#prompt-examples)を参照してください。

## トラブルシューティング

| エラー | 原因 | 修正 |
| ------- | ------- | ----- |
| 「Marketo資格情報が提供されていません」 | `X-Marketo-Client-Id`、`X-Marketo-Client-Secret`または`X-Marketo-Munchkin-Id`のうち1つ以上が見つかりません。 | すべてのMarketo クライアント資格情報ヘッダーが設定に存在することを確認します。 |
| 「401 Unauthorized」 | 資格情報が見つからないか、無効であるか、有効期限が切れています。 Marketo クライアント資格情報を使用すると、クライアント IDまたはクライアントシークレットが正しくありません。 IMS トークンを使用すると、トークンが無効または期限切れになります。 | 認証方法の資格情報を確認します。 クライアント資格情報については、**[!UICONTROL 管理者]** > **[!UICONTROL LaunchPoint]**&#x200B;の&#x200B;**[!UICONTROL クライアント ID]**&#x200B;と&#x200B;**[!UICONTROL クライアントシークレット]**&#x200B;を再確認してください。 IMS トークンの場合は、新しいトークンを生成し、`Authorization` ヘッダーを更新します。 |
| 「403禁止」 | 資格情報は有効ですが、[!DNL Marketo] インスタンスでMCP アクセスが有効になっていません。 | Munchkin アカウント IDのMCP アクセスを有効にするには、[!DNL Marketo] MCP管理者にお問い合わせください。 |
| 「リクエストが多すぎます」（レート制限） | 短時間に送信したリクエストが多すぎるか、同時に送信したリクエストが多すぎるため、[!DNL Marketo] インスタンスのAPI制限に達しました。 | 一度に送信するリクエストの数と頻度を減らし、再試行するまでに少し待ちます。 専用のAPI ユーザーを使用して、割り当て量を追跡、管理します。 |
| 接続がタイムアウトしたか、拒否されました | MCP サーバーにネットワークからアクセスできません。 | お使いの環境からサーバーのURLにアクセスできることを確認します。 該当する場合は、VPNの要件を確認します。 |
| ツール呼び出しは空の結果を返します | API ユーザーには、リクエストされたアセットタイプに対する権限がありません。 | [!DNL Marketo]管理者にAPI ユーザーの役割と権限の確認を依頼します。 |

## セキュリティに関する検討事項

>[!IMPORTANT]
>
>作業に必要な権限のみを持つ[!DNL Marketo]の専用API ユーザーを使用してください。 API アクセスに管理者資格情報を再利用しないでください。

* **リクエストごとの資格情報。** クライアント ID、クライアントシークレット、Munchkin IDは、リクエストごとにHTTP ヘッダーで送信されます。 サーバーは顧客の資格情報を保持しません。
* **マルチテナント分離。** 各リクエストは、独自の資格情報セットを使用します。 このデータは、他のユーザーのセッションと相互作用しません。
* **Munchkin IDが許可リストに加えるしました。** サーバーは、承認済みの[!DNL Marketo] インスタンスに対するリクエストのみを受け付けます。 権限のないMunchkin IDを使用したリクエストは、403 エラーで拒否されます。
* **API レート制限。** MCP サーバーは、[!DNL Marketo] インスタンスのAPI レート制限を継承します。 専用のAPI ユーザーを使用して、クォータ消費を追跡、管理します。
* **資格情報をバージョン管理から除外します。** クライアントでサポートされているシークレット処理または環境変数の構文を使用します。 構文はクライアントによって異なり、setup コマンドのシェル拡張では、リテラル資格情報を設定ファイルに保存できます。 個人設定ファイルとリポジトリファイルを保護します。

## ガバナンスとデータ保持

### 資格情報の処理

* サービスは顧客資格情報を保持せず、クライアントはリクエストごとに顧客資格情報を提供します。これは、サービス内での資格情報の公開を制限するのに役立ちます。

### API インタラクションモデル

* エージェントの使用：エージェントはMCP Serverを使用して、サポートされているMarketo APIを呼び出します。
* 認証モデルの調整：サービスは、Marketo APIに関して文書化されているのと同じ外部API認証モデルを使用します。

### 認証と認証

* 最小権限：効果的な権限は、お客様のLaunchPoint サービスに割り当てられたMarketo APIのみのユーザーから継承され、お客様のMarketo設定内で最小権限の管理が可能になります。
* サーバーサイドトークンの永続性なし：サービスは、引き続き、顧客資格情報またはトークンのサーバーサイドの保存を回避します。  

### ログと監視

* セキュリティログ：構造化されたJSON ログは、コンプライアンス要件をサポートする機密データマスキングと追加のフィルタリングを使用して、Fluent Bitを介してSplunkにルーティングされます。
* 監査サポート：これらの制御は、サービスの可用性、セキュリティ関連イベント、運用品質の継続的な監視をサポートします。
* サーバーサイドの秘密鍵ストレージなし：MCP デプロイメントには顧客資格情報が保存されないため、クライアントはリクエストごとに顧客資格情報を提供する必要があります。
* トークンの処理：アクセストークンは短期間有効で、トークン応答はストアなしでマークされ、トークンはクエリ文字列送信ではなく標準的な認証メカニズムを通じて受け入れられます。
* ロールベースの運用アクセス：管理デプロイメントアクセスは、Adobe インフラストラクチャのロールとグループベースの制御によって管理されますが、データプレーンの権限はお客様のMarketo API ユーザー設定から継承されます。
* 監査とオブザーバビリティ：セキュリティログ、マスキング、モニタリング、アラート機能が有効になっており、調査、サービスの健全性の追跡、運用上の監視に対応できます。
