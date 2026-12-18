<p align="center">
  <img src="assets/logo.png" width="128" height="128" alt="MIRAIKEI のロゴ">
</p>

# MIRAIKEI MCP サーバー

[English](README.md)

AI のアプリやエージェントを MIRAIKEI につなぎます。MIRAIKEI は日本の法人と個人事業主のためのビジネススイートです。請求書・会計・経費・労務・ワークフロー・CRM・決済・Workspace を、ひとつの組織で使えます。

MIRAIKEI の MCP サーバーは、株式会社MIRAIKEI が運用するリモートのサーバーです。このリポジトリにはつなぎ方の案内と、各マーケットプレイスに出すマニフェストだけを置いています。サーバーのソースコードは含みません。

| | |
|---|---|
| エンドポイント | `https://www.miraikei.com/mcp` |
| 通信の方式 | Streamable HTTP |
| 認証 | OAuth 2.1（認可コード＋PKCE） |
| 道具の数 | 500 以上（個人事業の組織には MIRAI確定申告の道具も出ます） |
| サイト | https://www.miraikei.com/docs/mcp |

## できること

ふだんの言葉で頼めば、AI が道具を選びます。道具は次の MIRAIKEI のアプリにわたります。

| アプリ | 扱う内容 | スコープ |
|---|---|---|
| MIRAI請求書 | 請求書などの書類の発行・受領・回収 | `invoice:*` |
| MIRAI会計 | 仕訳・試算表・決算書 | `accounting:*` |
| MIRAI経費 | 経費精算・立替の申請 | `expenses:*` |
| MIRAI労務 | 勤怠・給与・手続き | `hr:*` |
| MIRAI Flow | 申請・承認・決裁 | `flow:*` |
| MIRAI Connect | 名刺・顧客・商談 | `connect:*` |
| MIRAI Pay | 決済と入金の記録・顧客・決済リンク・サブスクリプション・会計への連携 | `pay:*` |
| MIRAI Workspace | チャット・タスク・ドキュメント・会議・ファイル | `workspace:*` |
| MIRAI Hub | 組織の情報・事業所と部門・取引先などのマスタ・口座・プロジェクトの配分・取り込みの状況 | `hub:*` |
| MIRAI確定申告 | 個人事業主の確定申告 | `tax:*` |
| MIRAI税務 | 税理士事務所の顧問先の管理 | `taxpro:*` |

- AI のアプリに出る道具が変わるのは、組織の形態（法人か個人事業か）だけです。MIRAI確定申告の道具は個人事業の組織にだけ出ます。プラン・契約、本人の権限、組織と本人の許可で変わるのは、実行できる操作です。MIRAI請求書と MIRAI会計はすべてのプランで使えます。
- 道具の題名と説明は日本語で返ります。

## 頼み方の例

| 内容 | 頼む文 |
|---|---|
| 入金されていない請求書 | 支払期限を過ぎてまだ入金されていない請求書を、取引先ごとに残りの金額の大きい順にまとめて。 |
| 月の集計 | 先月 1 か月の試算表を出して、売上と、金額の大きい経費の科目を 5 つ教えて。 |
| 経費の承認の状況 | 経費の申請で承認を待っているものを、申請した人ごとに件数と金額でまとめて。 |
| 勤怠 | 今月の勤怠の集計から、残業の多い人と、アラートが出ている人を教えて。 |
| 請求書の下書き | 先月と同じ内容で、今月分の請求書の下書きを作って。発行はしないで。 |

## AI に任せられる範囲

- AI が使えるのは、つないだ本人の MIRAIKEI の権限の中で、組織と本人の両方が許可した操作だけです。
- スコープは上限です。サインインのときに、本人が組織を選び、許可する操作を決めます。
- 請求書の発行・送付や仕訳の承認などの操作は、まず AI が準備します。ふだんは本人が MIRAIKEI の画面で内容を確かめて実行を認めてから、AI が実行します。AI の会話の中で返事をしても、実行を認めたことにはなりません。請求書の下書きの作成・編集のように、許可した操作の中には AI が実行するとすぐに保存されるものもあります。
- 組織が委任を許している操作は、本人が同意のときに「条件内で委任」を選ぶと、確認なしで AI に任せられます。
- 組織が使う設定にしているときだけ、本人がパスキーかメールの確認コードで本人確認をしてから、決めた時間（1〜24 時間・組織が決めた最長まで）、選んだ操作を確認なしで AI に任せられます。使えるのは、その操作のアプリ（MIRAI請求書・MIRAI会計・MIRAI労務・MIRAI Workspace）の管理者以上の人が MIRAIKEI の確認済みのアプリからつないだときで、組織が選んだ操作だけです。はじめはオフです。任せ始めたとき・終わったときは本人に知らせます。途中で止めることもできます。
- 一部の操作は、委任していても毎回本人が確かめます。たとえば MIRAI Flow の申請の承認と却下、労務の権限とアカウントの変更、会計年度の締め、ゴミ箱のファイルの完全な削除です。
- どの接続にも MIRAIKEI の運営へ意見や不具合を送る道具が付きます。この道具は読み取りのスコープだけの接続でも、運営の窓口にチケットを作ります。
- 接続は MIRAIKEI の「AI接続設定（MCP）」の画面で、いつでも確かめて解除できます。

## つなぐ前に

先に組織の管理者が AI 連携をオンにします。最初はオフです。

1. MIRAI Hub の設定で「AI接続設定（MCP）」を開きます。
2. 「組織の設定」を開きます。
3. 「この組織で AI 連携を使う」をオンにして保存します。

このあと、メンバーが自分の AI のアプリからつなげます。

## アプリごとの対応状況

| アプリ | 状況 |
|---|---|
| Claude | エンドポイントの URL を入れて、カスタムコネクタとして追加できます。Claude のコネクタのディレクトリへの掲載を申請し、審査を待っています。 |
| Claude Code・Cursor・Visual Studio Code・Gemini CLI | 下に設定の例があります。 |
| ChatGPT・Gemini のアプリ・Microsoft 365 Copilot・Meta Muse・Perplexity | 対応予定です。まだ使えません。 |
| Cline | 対応予定です。まだ使えません。 |
| そのほかの MCP クライアント | このままでは使えません。[そのほかのクライアント](#そのほかのクライアント)を見てください。 |

設定の例はクライアントのバージョンによって合わないことがあり、画面や項目の名前が違うこともあります。URL を入れて接続を始めると、MIRAIKEI のサインインの画面が開きます。

開いた MIRAIKEI の画面でサインインし、組織を選びます。AI に任せる操作を選んで「許可してつなぐ」を押します。

### Claude

1. 「Customize」の「Connectors」で「+ Add」を押し、「Add custom connector」を選びます。
2. 名前（例: `MIRAIKEI`）と URL `https://www.miraikei.com/mcp` を入れて「Continue」を押します。
3. 「OAuth client」で「Register automatically」を選んで「Add」を押します。
4. 「Connect」を押して、MIRAIKEI にサインインします。
5. 会話の「+」の「Connectors」で MIRAIKEI をオンにします。

Team と Enterprise では、オーナーが先に「Organization settings」の「Connectors」から追加します。

### Claude Code

```bash
claude mcp add --transport http --callback-port 48484 miraikei https://www.miraikei.com/mcp
```

Claude Code で `/mcp` を開き、`miraikei` の認証を始めます。

### Cursor

`mcp.json` に次の内容を足し、MCP の一覧で `miraikei` の接続を始めます。

```json
{
  "mcpServers": {
    "miraikei": {
      "url": "https://www.miraikei.com/mcp"
    }
  }
}
```

### Visual Studio Code

コマンドパレットで「MCP: Add Server」を実行し、「HTTP」を選んで `https://www.miraikei.com/mcp` を入れ、サーバー ID は `miraikei` にします。サインインを求められたら進めます。

### Gemini CLI

このリポジトリを拡張として入れます。

```bash
gemini extensions install https://github.com/MIRAIKEI-Inc/miraikei-mcp
```

`settings.json` に次の内容を足す方法もあります。

```json
{
  "mcpServers": {
    "miraikei": {
      "httpUrl": "https://www.miraikei.com/mcp",
      "oauth": {
        "enabled": true,
        "redirectUri": "http://localhost:7777/oauth/callback"
      }
    }
  }
}
```

Gemini CLI で `/mcp auth miraikei` を実行します。

### そのほかのクライアント

MIRAIKEI がサインインを受けるのは、戻り先（リダイレクト URI）を前もって登録したアプリからだけです。クライアントの登録（Dynamic Client Registration）のエンドポイントが `client_id` を返すのも、戻り先がそのアプリの戻り先と合うときだけです。Claude・Claude Code・Cursor・Visual Studio Code・Gemini CLI 以外のアプリは、このままではつなげません。ほかのアプリからつなぐときは、アプリの名前と戻り先を添えてお問い合わせください。

下の値は参考です。

| 項目 | 値 |
|---|---|
| エンドポイント | `https://www.miraikei.com/mcp` |
| 保護リソースのメタデータ | `https://www.miraikei.com/.well-known/oauth-protected-resource/mcp` |
| 認可サーバーのメタデータ | `https://www.miraikei.com/.well-known/oauth-authorization-server` |
| 認可エンドポイント | `https://www.miraikei.com/api/oidc/authorize` |
| トークンエンドポイント | `https://www.miraikei.com/api/oidc/token` |
| クライアントの登録 | `https://www.miraikei.com/api/oidc/register` |
| トークンの取り消し | `https://www.miraikei.com/api/oidc/revoke` |
| グラントの種類 | `authorization_code`・`refresh_token` |
| PKCE | `S256`（必須） |
| トークンエンドポイントの認証方式 | `none`（公開クライアント） |
| `resource` パラメーター | `https://www.miraikei.com/mcp` |

## 認証のくわしい仕組み

- AI のアプリは OAuth 2.1 の認可コードの流れでつなぎます。PKCE（`S256`）が必須で、`resource` パラメーターにはエンドポイントの URL を入れます。
- トークンが無いときや期限が切れたときは、サーバーが `401` と `WWW-Authenticate` ヘッダーを返します。ヘッダーの `resource_metadata` が保護リソースのメタデータを指し、AI のアプリはそこから認可サーバーを見つけます。
- アクセストークンの期限は最長 5 分で、更新トークンで取り直します。接続の期限は最長 7 日で、組織のサインインの決まりがそれより短ければ、その長さになります。期限が過ぎたら、AI のアプリからサインインし直します。
- スコープは `<アプリ>:<権限>` の形です（例: `invoice:read`）。一覧は保護リソースのメタデータの `scopes_supported` にあります。

## 料金

- MIRAIKEI にはフリープランがあります。法人のスタンダードプランは年契約で月 3,980 円（税別）です。個人事業主のプランも料金のページにあります。
- MCP で使える範囲は組織の MIRAIKEI のプランと契約に従います。
- プランと料金: https://miraikei.jp/#pricing

## サポート

- メール: info@miraikei.com
- つないだあとは AI に頼んで MIRAIKEI の運営へ不具合を知らせることもできます。

## プライバシーと規約

- [プライバシーポリシー](https://www.miraikei.com/privacy)
- [利用規約](https://www.miraikei.com/terms)

## このリポジトリのファイル

| ファイル | 使う所 |
|---|---|
| `.cursor-plugin/plugin.json`・`mcp.json` | Cursor の Marketplace |
| `gemini-extension.json` | Gemini CLI の拡張 |
| `server.json` | 公式の MCP Registry |
| `llms-install.md` | Cline など、MCP サーバーを入れる AI のエージェント |
| `assets/` | ロゴ |

## 運営会社

MIRAIKEI は株式会社MIRAIKEI が提供しています。https://miraikei.jp/

## ライセンス

このリポジトリの説明と設定のファイルは、[MIT ライセンス](LICENSE)で使えます。このライセンスは MIRAIKEI の名前とロゴを使う権利を与えるものではありません。
