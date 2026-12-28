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
| ツールの数 | 500 以上（個人事業の組織には MIRAI確定申告のツールも出ます） |
| サイト | https://www.miraikei.com/docs/mcp |

## はじめかた

### 1. AI 連携をオンにする（組織の管理者が最初に 1 回）

最初はオフです。

1. MIRAI Hub の設定で「AI接続設定（MCP）」を開きます。
2. 「組織の設定」を開きます。
3. 「この組織で AI 連携を使う」をオンにして保存します。

### 2. AI のアプリに入れる

Claude Code と Codex にはプラグインで入れます。スキルも一緒に入ります。

#### Claude Code

```bash
claude plugin marketplace add MIRAIKEI-Inc/miraikei-mcp
```

```bash
claude plugin install miraikei@miraikei-mcp
```

Claude Code で `/mcp` を開き、MIRAIKEI のサーバーを選んで認証を始めます。

#### Codex

```bash
codex plugin marketplace add MIRAIKEI-Inc/miraikei-mcp
```

```bash
codex plugin add miraikei@miraikei-mcp
```

入れたあと、次のコマンドでサインインを始めます。

```bash
codex mcp login miraikei
```

#### Claude・Cursor・Visual Studio Code・Gemini CLI

[アプリごとの手順](#アプリごとの対応状況)を見てください。

### 3. MIRAIKEI の画面で許可する

接続を始めると、ブラウザで MIRAIKEI のサインインの画面が開きます。

1. MIRAIKEI にサインインします。
2. AI に扱わせる組織を選びます。組織が複数あるときは、ここで選んだ組織だけを AI が扱います。
3. AI に任せる操作を選び、「許可してつなぐ」を押します。

「AI 連携がオフ」と出たときは、組織の管理者に 1. を頼みます。

### 4. 最初に頼んでみる

| 内容 | 頼む文 |
|---|---|
| 入金されていない請求書 | 支払期限を過ぎてまだ入金されていない請求書を、取引先ごとに残りの金額の大きい順にまとめて。 |
| 月の集計 | 先月 1 か月の試算表を出して、売上と、金額の大きい経費の科目を 5 つ教えて。 |
| 経費の承認の状況 | 経費の申請で承認を待っているものを、申請した人ごとに件数と金額でまとめて。 |
| 勤怠 | 今月の勤怠の集計から、残業の多い人と、アラートが出ている人を教えて。 |
| 請求書の下書き | 先月と同じ内容で、今月分の請求書の下書きを作って。発行はしないで。 |

## スキル

プラグインで入れると次のスキルが入ります。頼んだ内容に合ったスキルを AI が選んで使います。送信・承認・締めなどの操作はどのスキルでも、MIRAIKEI の画面で本人が確かめてから実行します。

### 日本の決まりごと

国税庁の資料をもとに、確かめる点と根拠をまとめたスキルです。MIRAIKEI につながなくても、手元の書類や説明だけで使えます。つなぐと、保存した仕訳や書類をまとめて確かめられます。

| スキル | 使う場面 |
|---|---|
| [`miraikei-consumption-tax-check`](skills/miraikei-consumption-tax-check/SKILL.md) | 取引の税率・税区分・仕入税額控除の割合を確かめる。2027年4月からの飲食料品1%の準備をする |
| [`miraikei-qualified-invoice-check`](skills/miraikei-qualified-invoice-check/SKILL.md) | 請求書や領収書がインボイスの記載を満たすか確かめ、直しを頼む文を作る |
| [`miraikei-electronic-records-check`](skills/miraikei-electronic-records-check/SKILL.md) | 電子帳簿保存法の電子取引のデータの残し方を確かめ、足りないものを出す |

税務の判断を代わりにするものではありません。迷うときは、税理士か税務署に確かめてください。

### 毎月の仕事

MIRAIKEI につないで使います。

| スキル | 使う場面 |
|---|---|
| `miraikei-month-end-close` | 月の締めの前に、承認されていない仕訳・登録していない明細・経理確認待ちの経費を確かめる |
| `miraikei-unpaid-invoices` | 未入金・期限超過の請求書を確かめ、督促を準備する |
| `miraikei-expense-approvals` | 承認待ちと経理確認待ちの経費の申請を確かめる |
| `miraikei-attendance-close` | 勤怠を締める前に、打刻漏れ・承認の残り・36協定を確かめる |
| `miraikei-tax-return-documents` | 確定申告の前に、足りない入力と証憑を確かめる（個人事業の組織） |

スキルの中身は [`skills/`](skills/) にあります。

## できること

ふだんの言葉で頼めば、AI がツールを選びます。ツールは次の MIRAIKEI のアプリにわたります。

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

- AI のアプリに出るツールは、つなぐときに本人が許可した操作と、組織の形態（法人か個人事業か）で変わります。MIRAI確定申告のツールは個人事業の組織にだけ出ます。プラン・契約、本人の権限、組織の許可で変わるのは、そのうち実行できる操作です。MIRAI請求書と MIRAI会計はすべてのプランで使えます。
- どの接続にも付くツール（`miraikei_context`・ヘルプ・ガイドなど）はいつも出ます。つなぐときに許可しなかった操作を使うときは、AI のアプリからつなぎ直して許可します。組織が許可していない操作や、本人の権限が足りない操作は、つなぎ直しても使えません。操作ごとの理由は `miraikei_context` で分かります。
- ツールの題名と説明は日本語で返ります。

## アプリごとの接続先

使うアプリだけをつなぐと、AI が読むツールの一覧が小さくなります。使うアプリが決まっているときは、下の表の URL を AI のアプリに入れてつなぎます。全部のアプリを使うときは、これまでどおり `https://www.miraikei.com/mcp` をつなぎます。

| 接続先 | アプリとできること | スコープ |
|---|---|---|
| `https://www.miraikei.com/mcp/invoice` | MIRAI請求書：請求書などの書類の発行・受領・回収、保存した書類の原本の取り出し | `invoice:read` `invoice:export` `invoice:draft` `invoice:request_approval` `invoice:issue` `invoice:send` `invoice:mark_paid` `accounting:read` `accounting:journal_write` `hub:read` `mcp:report` |
| `https://www.miraikei.com/mcp/accounting` | MIRAI会計：仕訳・試算表・決算書、明細の登録、外部の会計ソフトとの連携 | `accounting:read` `accounting:journal_write` `accounting:journal_approve` `accounting:statement_read` `accounting:statement_register` `accounting:statement_link` `mcp:report` |
| `https://www.miraikei.com/mcp/expenses` | MIRAI経費：経費精算・立替の提出と取り下げ、経理の確認と精算の記録（承認は MIRAI Flow） | `accounting:journal_write` `expenses:read` `expenses:write` `mcp:report` |
| `https://www.miraikei.com/mcp/hr` | MIRAI労務：勤怠・給与・手続き | `hr:read` `hr:payroll_read` `hr:write` `hr:payroll_write` `hr:admin` `mcp:report` |
| `https://www.miraikei.com/mcp/tax` | MIRAI確定申告：個人事業主の確定申告 | `tax:read` `tax:classify` `tax:write` `mcp:report` |
| `https://www.miraikei.com/mcp/hub` | MIRAI Hub：組織の情報・事業所と部門・取引先などのマスタ・口座・プロジェクトの配分、MIRAI Company の企業情報 | `invoice:read` `accounting:read` `accounting:journal_write` `expenses:read` `hub:read` `hub:write` `mcp:report` |
| `https://www.miraikei.com/mcp/flow` | MIRAI Flow：申請・承認・決裁 | `flow:read` `flow:write` `flow:approve` `mcp:report` |
| `https://www.miraikei.com/mcp/connect` | MIRAI Connect：名刺・顧客・商談 | `workspace:read` `workspace:write` `connect:read` `connect:write` `mcp:report` |
| `https://www.miraikei.com/mcp/pay` | MIRAI Pay：決済と入金の記録・顧客・決済リンク・サブスクリプション・会計への連携 | `pay:read` `pay:write` `mcp:report` |
| `https://www.miraikei.com/mcp/workspace` | MIRAI Workspace：チャット・タスク・ドキュメント・カレンダー・会議・ファイル | `workspace:read` `workspace:write` `mcp:report` |
| `https://www.miraikei.com/mcp/taxpro` | MIRAI税務：税理士事務所の顧問先の管理 | `workspace:read` `taxpro:read` `taxpro:billing` `taxpro:write` `connect:read` `mcp:report` |

- つなぎ方は `https://www.miraikei.com/mcp` と同じです。AI のアプリに入れる URL だけが変わります。
- どの接続先にも `miraikei_context`・ヘルプ・ガイドなどの共通のツールが付きます。ほかのアプリの操作は使えません。ほかのアプリも使うときは、そのアプリの接続先か `https://www.miraikei.com/mcp` もつなぎます。
- 接続と許可は接続先ごとです。接続先ごとにサインインして、その接続先のアプリの操作を許可します。今の `https://www.miraikei.com/mcp` の接続はそのまま使えます。
- MIRAI確定申告の接続先では個人事業の組織だけを、MIRAI税務の接続先では MIRAI税務を使える事務所だけを選べます。
- スコープには、ほかのアプリのスコープが入ることがあります。たとえば MIRAI請求書の接続先には、請求書から仕訳を作るツールに使う `accounting:journal_write` が入ります。
- `resource` パラメーターには接続先の URL をそのまま入れます（末尾に `/` を付けません）。保護リソースのメタデータは `https://www.miraikei.com/.well-known/oauth-protected-resource/mcp/<アプリ>` にあり、`scopes_supported` は表のスコープと同じです。アクセストークンは発行を受けた接続先でだけ使えます。
- アプリごとの接続先で接続を確かめたのは Codex CLI です。ほかの AI のアプリは、接続は未確認です。
- このリポジトリのプラグイン（`.mcp.json` など）は `https://www.miraikei.com/mcp` につなぎます。スキルがいくつものアプリをまたぐためです。

## AI に任せられること

- AI が使えるのは、つないだ本人の MIRAIKEI の権限の中で、組織と本人の両方が許可した操作だけです。
- スコープは上限です。サインインのときに、本人が組織を選び、許可する操作を決めます。
- 請求書の発行・送付や仕訳の承認などの操作は、まず AI が準備します。ふだんは本人が MIRAIKEI の画面で内容を確かめて実行を認めてから、AI が実行します。AI の会話の中で返事をしても、実行を認めたことにはなりません。請求書の下書きの作成・編集のように、許可した操作の中には AI が実行するとすぐに保存されるものもあります。
- 組織が認めた操作は、本人がつなぐときに「確認なし」を選ぶと、確認なしで AI に任せられます。
- 組織が使う設定にしているときだけ、本人がパスキーかメールの確認コードで本人確認をしてから、決めた時間（1〜24 時間・組織が決めた最長まで）、選んだ操作を確認なしで AI に任せられます。使えるのは、その操作のアプリ（MIRAI請求書・MIRAI会計・MIRAI労務・MIRAI Workspace）の管理者以上の人が MIRAIKEI の確認済みのアプリからつないだときで、組織が選んだ操作だけです。はじめはオフです。任せ始めたとき・終わったときは本人に知らせます。途中で止めることもできます。
- 一部の操作は、委任していても毎回本人が確かめます。たとえば MIRAI Flow の申請の承認と却下、労務の権限とアカウントの変更、会計年度の締め、ゴミ箱のファイルの完全な削除です。
- MIRAIKEI の運営へ意見や不具合を送れるのは、つなぐときに本人が「MIRAIKEI への不具合の報告」（スコープ `mcp:report`）を許可した接続だけです。組織でも許可が要ります（初めは許可していません）。
- 接続は MIRAIKEI の「AI接続設定（MCP）」の画面で、いつでも確かめて解除できます。

## アプリごとの対応状況

| アプリ | 状況 |
|---|---|
| Claude | Claude のコネクタの一覧から追加できます。エンドポイントの URL を入れて、カスタムコネクタとして追加することもできます。 |
| Claude Code・Codex | [はじめかた](#はじめかた)のプラグインで入れると、スキルも入ります。 |
| Cursor・Visual Studio Code・Gemini CLI | 下に設定の例があります。 |
| ChatGPT・Gemini のアプリ・Microsoft 365 Copilot・Meta Muse・Perplexity | 対応予定です。まだ使えません。 |
| Cline | Streamable HTTP の接続先を追加し、OAuth でサインインします。[Cline の設定手順](llms-install.md#steps-for-cline)を参照してください。 |
| そのほかの MCP クライアント | このままでは使えません。[そのほかのクライアント](#そのほかのクライアント)を見てください。 |

設定の例はクライアントのバージョンによって合わないことがあり、画面や項目の名前が違うこともあります。URL を入れて接続を始めると、MIRAIKEI のサインインの画面が開きます。

開いた MIRAIKEI の画面でサインインし、組織を選びます。AI に任せる操作を選んで「許可してつなぐ」を押します。

### Claude

一覧から追加します。

1. 「Customize」の「Connectors」で「+」を押し、一覧から MIRAIKEI を選びます。
2. 「Connect」を押して、MIRAIKEI にサインインします。
3. 会話の「+」の「Connectors」で MIRAIKEI をオンにします。

URL を入れて追加するときは、次の手順です。

1. 「Customize」の「Connectors」で「+ Add」を押し、「Add custom connector」を選びます。
2. 名前（例: `MIRAIKEI`）と URL `https://www.miraikei.com/mcp` を入れて「Continue」を押します。
3. 「OAuth client」で「Register automatically」を選んで「Add」を押します。
4. 「Connect」を押して、MIRAIKEI にサインインします。
5. 会話の「+」の「Connectors」で MIRAIKEI をオンにします。

Team と Enterprise では、オーナーが先に「Organization settings」の「Connectors」から追加します。

### Claude Code

スキルも入れるときは、[はじめかた](#はじめかた)のプラグインで入れます。MCP サーバーだけを足すときは、次を実行します。

```bash
claude mcp add --transport http --callback-port 48484 miraikei https://www.miraikei.com/mcp
```

Claude Code で `/mcp` を開き、`miraikei` の認証を始めます。

### Codex

[はじめかた](#はじめかた)のプラグインで入れます。MCP サーバーだけを足すときは、次を実行します。

```bash
codex mcp add miraikei --url https://www.miraikei.com/mcp
```

```bash
codex mcp login miraikei
```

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

MIRAIKEI がサインインを受けるのは、戻り先（リダイレクト URI）を前もって登録したアプリからだけです。クライアントの登録（Dynamic Client Registration）のエンドポイントが `client_id` を返すのも、戻り先がそのアプリの戻り先と合うときだけです。Claude・Claude Code・Codex・Cursor・Visual Studio Code・Gemini CLI 以外のアプリは、このままではつなげません。ほかのアプリからつなぐときは、アプリの名前と戻り先を添えてお問い合わせください。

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
- トークンが無いときや期限が切れたときは、サーバーが `401` と `WWW-Authenticate` ヘッダーを返します。ヘッダーの `resource_metadata` が保護リソースのメタデータを指し、AI のアプリはそこから認可サーバーを見つけます。ヘッダーの `scope` には、つなぐときに求めるスコープが入ります。つなぎ直しが要るときは、本文に `reason` と `message`・`message_en`（つなぎ直しの案内）も入ります。
- アクセストークンの期限は最長 5 分で、更新トークンで取り直します。接続の期限は最長 7 日で、組織のサインインの決まりがそれより短ければ、その長さになります。期限が過ぎたら、AI のアプリからサインインし直します。
- スコープは `<アプリ>:<権限>` の形です（例: `invoice:read`）。一覧は保護リソースのメタデータの `scopes_supported` にあります。

## 料金

- MIRAIKEI にはフリープランがあります。法人のスタンダードプランは年契約で月 3,980 円（税別）です。個人事業主のプランも料金のページにあります。
- MCP で使える機能は組織の MIRAIKEI のプランと契約に従います。
- プランと料金: https://miraikei.jp/#pricing

## サポート

- メール: info@miraikei.com
- つなぐときに「MIRAIKEI への不具合の報告」を許可していれば、AI に頼んで MIRAIKEI の運営へ不具合を知らせることもできます。

## プライバシーと規約

- [プライバシーポリシー](https://www.miraikei.com/privacy)
- [利用規約](https://www.miraikei.com/terms)

## このリポジトリのファイル

| ファイル | 使う所 |
|---|---|
| `.claude-plugin/`・`.mcp.json` | Claude Code のプラグイン |
| `.agents/plugins/marketplace.json`・`plugin.json`・`mcp.json` | Codex などの Agent Plugins |
| `.cursor-plugin/` | Cursor の Marketplace |
| `skills/` | スキル |
| `gemini-extension.json` | Gemini CLI の拡張 |
| `server.json` | 公式の MCP Registry |
| `llms-install.md` | Cline など、MCP サーバーを入れる AI のエージェント |
| `assets/` | ロゴ |

## 運営会社

MIRAIKEI は株式会社MIRAIKEI が提供しています。https://miraikei.jp/

## ライセンス

このリポジトリの説明と設定のファイルは、[MIT ライセンス](LICENSE)で使えます。このライセンスは MIRAIKEI の名前とロゴを使う権利を与えるものではありません。
