<div align="right">

[English](README.md) | [简体中文](README_ZH.md) | [日本語](README_JA.md)

</div>

# Subagent Team Skills

コーディング作業を**小さなソフトウェア組織**として動かすための Agent Skills です。組織は 4 つの層と、できるだけ手を煩わせない人間で構成されます。

- **L1 統括**：メインセッション 1 つ。作業を分割し、タスクごとのフローを決め、契約を書き、統合してコミットする
- **L2 社内エキスパート**：強いモデルの subagent。詳細設計、タスクラインの担当、レビューと受け入れ、エキスパート判断
- **L3 社内実行チーム**：安くて速い subagent。実装とテスト、独立レビュー、調査、そして外部チームの**窓口役**
- **L4 外部チーム**：CLI、プラグイン、ACP、MCP 経由でつなぐ他社の agent（agy、Codex CLI、OpenCode など）。仕様が固まった大量作業を担当
- **人間**：最後にまとめて一度だけ質問される

```
L1  統括              メインセッション 1 つ、高ティア · high effort       例：Claude Opus 5.5 / GPT-6.1 Sol
L2  社内エキスパート  詳細設計、タスクリード、レビュー、エキスパート判断  例：GPT-6.1 Sol / Claude Opus 5.5 / Claude Fable 5.1
L3  社内実行チーム    実装 + テスト、レビュー、調査、窓口役               例：Claude Sonnet 5.5 / Claude Haiku 5.5
L4  外部チーム        翻訳、一括編集、テストの補充、セカンドオピニオン    例：Gemini 4 / Gemini 3.8 Flash（agy）/ GPT-6.1 Sol（Codex CLI）/ DeepSeek 4.1 Flash
    人間              最後に「grill me」リストへまとめて回答
```

*（モデル名は 2026-10 時点の例です。skill 本文では抽象的なティアを使います。）*

**層**は責任と決定権、**ティア**はモデルの強さを表し、両者は別々に選びます。L3 の窓口役は低ティアで動き、L3 でもリスクの高い実装を担う者は高ティアで動きます。社内チームにも外部チームにもティアがあります。

この方法は、作者が複数の本番プロジェクトで日々行ってきた作業から抽出したもので、主に **Claude Code**、加えて **Codex** で使っています。扱う内容：

- エンジニアリングマネージャーのように作業を分割し、各タスクにフロー（どの層が参加し、どの層を飛ばすか）を与える方法
- 何を誰に任せるか。手戻りしないタスク指示書の書き方
- 低ティアの窓口役が外部作業を追跡し、難しい質問だけがエキスパートや統括に届く仕組み
- モデルの「感覚」ではなくコマンドで検証する方法
- いつ手を止めて人間に聞くか
- チームの状態をプロジェクト内に永続化し、`AGENTS.md` と `docs/` が相互に参照し合いながら教訓を蓄積して、いつでも引き継げるようにする方法

[4 週間の委譲レポート](docs/field-report-2026-11-delegation.md)をもとに、リスクの高い作業では社内のシニアレビューと他社モデルの読み取り専用レビューを併用し、実装の effort は medium/high とし、リスクに応じてレビューと修正の時間を見込むようルールを改善しました。窓口役は結果の回収とチェックを終えてから完了とし、生成されたテストの内容も独立してレビューします。単一プロジェクトでの観察を手順の改善に生かすもので、モデルの順位付けではありません。

## 対応している agent

互換性は 2 段階あります。メインセッションを動かす**ホスト agent** と、そこからつなげる**外部チーム**です。

ホスト agent：

| Agent | 状況 |
|---|---|
| **Claude Code** | 主対象。日常的に開発・使用。skills と読み取り専用のレビュー agent を含むプラグインとして提供。 |
| **Codex** | 副対象。実プロジェクトでメインセッションとして使用。skills はプラグインとしてインストール可能。レビュー agent は Claude Code 用の定義なので、Codex では `reviewer-prompt.md` を使ってください。 |
| その他（T3 Code、OpenCode、Cursor、agy、Orca、Pi、Gemini CLI、bot フロントエンドなど） | T3 Code は一部検証済み（ホスト検出と他社プロバイダー上の子 agent）。OpenCode、Cursor、agy、Gemini CLI は*未検証*、Orca、Pi、bot フロントエンドは*未テスト*です。skills はオープンな [Agent Skills](https://agentskills.io) 形式に従い、方法自体もツールに依存しないため、skills に対応した agent ならインストールして読み込めます。`npx skills` か、お使いの agent のプラグイン / skill マーケットプレイスからインストールし、ハーネス固有の部分は各自で調整してください。 |

どのホストを使っているかを先に伝える必要はありません。環境チェックが環境変数から最初の推測を出し、初回利用時にあなたに確認したうえで、プロジェクトのポリシーに記録します。その後チームは、subagent を起動できるか、subagent ごとにモデルと effort を選べるか、ネイティブのタスクリストがあるか、といったホストの能力に合わせて動きます。

チェックはホストがどの**種類**のクライアントかも判定し、セッションの再開や引き継ぎのたびに確認し直します。**ベンダー純正クライアント**（Claude Code、Codex、agy）では、他社のモデルは外部チームとしてのみ使い、ACP 経由でジョブごとに連絡係を付けます。**マルチベンダー harness**（T3 Code、OpenCode、Cursor）はもともと複数ベンダーのモデルを扱えるため、外部委託は社内でのモデル切り替えになります。相手のモデルで subagent や子 agent を起動し、ラッパーも連絡係も使わず、ディレクター自身のモデルは切り替えません。判断が難しい場合（クライアントが不明、subagent ごとのモデル指定が当てにならない、両方の経路が使えるがアカウントや枠が異なる）は、agent が推奨を添えてあなたに選んでもらいます。詳しくは[ホストの種類](skills/subagent-team/references/host-harness.md)。

外部チーム：

| 外部チーム | 接続方法 | 状況 |
|---|---|---|
| **agy**（Google Antigravity） | ACP（`agy acp`、agy 1.5.0 以上）。brief は [agy-staff](https://github.com/keli-wen/agy-staff) のペルソナを借用。print モードはリスクを伝えたうえでのフォールバックのみ | 実プロジェクトで使用。ACP ラッパー同梱。agy 1.5.14 で読み取り専用・書き込み・再開の小さなジョブにより確認済み |
| **Codex CLI** | CLI（`codex exec`）、または OpenAI による Claude Code 向け [Codex プラグイン](https://github.com/openai/codex-plugin-cc) | CLI は実プロジェクトで使用。ラッパースクリプト同梱。プラグインはドキュメントとソースに基づき、レビュー用と第二の経路として扱います |
| **OpenCode** | [ACP](https://opencode.ai/v2/docs/cli/acp/)（`opencode acp`） | ラッパースクリプト同梱：モデルと effort の固定、既定ですべて拒否する権限セット、タイムアウト、再開。OpenCode 2.2.5 で小さなジョブにより確認済み。実プロジェクトではまだ未使用 |
| Grok Build、Cursor、Pi、そのほか [ACP Registry](https://agentclientprotocol.com/get-started/registry) の agent | ACP | 実作業では未テスト。セッション確立は Grok Build と Cursor で確認済み。Gemini CLI は agy に統合されたため非推奨で、agy を使います。[導入ガイド](skills/cli-agent-delegation/references/acp-agents.md)は [T3 Code](https://github.com/pingdotgg/t3code) が多数の agent に対応する方法を参考に、受け入れチェック、権限ポリシー、よくある落とし穴をまとめています |
| その他の CLI、MCP 経由で公開された agent | CLI / MCP | 未テスト。新しい CLI をつなぐためのチェックリストがあり、まず小さな読み取り専用ジョブで検証してから使います |

**ACP を優先します。** 外部 agent は、公式の ACP サーバーがあればそれを通して呼び出します。ACP サーバーのない Codex は自身の CLI を使います。ジョブが ACP を使えない場合（`agy acp` のない古い agy など）、agent は派遣の前にそのリスクを伝えます。古い agent CLI やプラグインを見つけたら、アップグレードの実行を提案し、同意を得てから実行します。agy-staff のようなプラグインからはロールプロンプトとジョブの規律を借り、呼び出し自体は ACP のままです。アカウントとサインインはあなたのものです：アカウントの共有やローテーション、環境にたまたまある API キー、コミュニティ製のブリッジは使いません。ルール：[compliance.md](skills/cli-agent-delegation/references/compliance.md)。

**外部コンピュートプランは agent のメモリではなく、ローカルファイルに置かれます**。どのチーム・モデル・effort がどの仕事（翻訳、一括編集、コード読解の同期、セカンドオピニオンのレビュー）を担当するか、それぞれのフォールバック順序、いつ使ってよいか（平日のみ、夜間、特定の日付でクレジットが切れるまで）、そのクォータ、そしてすべてのジョブのログ（結果、所要時間、トークン数、費用、日別および時間別）は、マシン上のすべてのプロジェクト向けに `~/.subagent-team/` に、プロジェクトごとの差分は git で無視される `.agent-team/` に保存されます。agent がこれについて尋ねるのは**一度だけ**です。プランが存在しない場合、検出した内容と最新のモデルランキング（OpenRouter の価格と LMArena の Code Arena スコア）から下書きを作成し、1 つのダイアログであなたが確認または編集して、保存先（全体、このプロジェクト、またはこのセッションのみ）を指定します。その後はプランに従って自動でルーティングし、変更があった場合（お使いの CLI がより新しいモデルに対応した、クォータエラー後のフォールバックなど）は**通知**したうえで、反対がなければそのまま進めます。数日ごとに確認用のプランを表示します。あなたが変更を求めるたびに尋ねられる質問は 1 つだけです：「このセッション、このプロジェクト、それとも全体ですか？」。ランキング入りした新しいモデルが CLI にない場合は、更新コマンドを提示し、実行前に確認します。詳細：[compute-config.md](skills/subagent-team/references/compute-config.md)。

頼めばいつでも（「Codex にレビューさせられる？」「OpenCode を追加して」「agy はもう使わないで」）チームを再確認して調整できます。どのチームにもフォールバックの順序があります：同じチームの別経路、次に同じティアの別チーム、最後に社内です。ある経路・モデルが尽きると、agent はクォータの回復時刻とともにそれを台帳に記録し（分からなければ尋ねます）、フォールバックの順序に沿って切り替え、外部の選択肢がすべて尽きたら社内に戻し、回復後に復帰します。委託するジョブは粒度を粗めに保ち、同じアカウントに細かな並行ジョブが集中しないようにします。スロットリングを示す `400` や `429` が出たら関連する作業をフォールバックに移し、元の経路を 10 分ごとに確認して、応答が戻りしだい予定どおりの役割分担に戻します。分散を許可しない限り、同じベンダーの複数アカウントは一度に一つだけ使います。主アカウントが尽きたら、そのベンダーの作業（レビューや調整役を含む）をまとめて予備アカウントに移し、主アカウントが回復したらまとめて戻します。さらに多くのアカウントに順序を指定すれば、その順に一度に一つずつ使い、すでに尽きているアカウントにジョブを次々と流すことはありません。対処する前に各エラーを読み分け、クォータ、スロットリング、「model at capacity」（2 回連続で枯渇扱い）、無効化されたアカウント、スタックしたジョブにそれぞれ応じた対応をとります。無人で動かすときは、ジョブが承認プロンプトで待ち続けることはなく、希望すれば間隔を空けて見回るウォッチドッグが明らかにスタックしたジョブをキャンセルします。クォータが多く残っている経路や、期限が近いクレジットがあれば、先に使うかどうかを尋ねます。各外部チームにコードをどこまで見せるかもあなたが決めます。agent はチームごとに機密レベルを確認し、今後も有効な回答はプロジェクト内のファイルに保存します。このファイルは既定では git の管理外に置き、希望があれば git で管理します。

### シナリオとプロファイル

各セッションの開始時に `compute-config.mjs start` を実行し、現在のホストを検出してそのホスト自身のプランを読み込みます（ホストを切り替えた後に前回セッションのプランを引き継ぐことはありません）。機械が書き込むセッション状態は別の `compute-state.json` に分かれます。ホストは 5 つの**シナリオ**——`vendor-native`、`harness`、`open-router`、`bot`（*未テスト*）、`unknown`——に分類され、*どのように配送するか*と*どのベンダー系統のモデルか*を切り分けます（レビューの独立性と機密レベルは引き続きベンダー系統で決まります）。詳細：[scenarios.md](skills/subagent-team/references/scenarios.md)。

4 つの組み込み**プロファイル**（`performance`、既定の `balanced`、`frugal`、`load-balance`）、これらを拡張するカスタムプロファイル、およびベンダー**制約**（`onlyVendors`、`denyVendors`、`inHouseOnly`）によって、安全の下限を下げることなくコスト・並列度・バッチ配分を制御できます。複数アカウントへの分散は、あなたが明示的に宣言してサインイン済みのアカウントを許可した場合に限られ、agent が認証情報を探索したり独自にアカウントを切り替えたりすることはありません。セッション中の変更は既定でセッション単位にとどまり、同意なしに永続化されません。7 日ごとのモデル見直し通知と 30 日ごとの「維持 / 調整 / 後で」の設定確認も、セッション開始時の 1 回のダイアログにまとめられます。詳細：[profiles.md](skills/subagent-team/references/profiles.md)。

## インストール

**任意の agent**（[skills CLI](https://github.com/vercel-labs/skills) 経由）：

```bash
npx skills add interjc/subagent-team-skills                               # すべての skills
npx skills add interjc/subagent-team-skills --skill subagent-team         # コアのみ
```

**Claude Code**（プラグイン：3 つの skills と 2 つの読み取り専用レビュー agent）：

```bash
claude plugin marketplace add interjc/subagent-team-skills
claude plugin install subagent-team@subagent-team-skills
```

セッション内で `/plugin marketplace add interjc/subagent-team-skills`、続けて `/plugin install subagent-team@subagent-team-skills` を実行すると、プラグインパネルが開いてインストール範囲を選べます。サードパーティのマーケットプレイスはデフォルトでは自動更新されません。更新は `claude plugin marketplace update subagent-team-skills && claude plugin update subagent-team@subagent-team-skills` で行います。

**Codex**：

```bash
codex plugin marketplace add https://github.com/interjc/subagent-team-skills
codex plugin add subagent-team@subagent-team-skills
```

インストール後は agent を再起動してください。

**動作要件**：方法そのものに依存関係はありません。任意の補助スクリプトもパッケージには依存しませんが、次のものが必要です。

- **Node.js 22 以上**（必須の下限。Node 22 / 24 で実測済み）。これより古い場合、スクリプトは明確なメッセージを出して実行を拒否します。
- **あなたの Node.js が優先**：いま使っているバージョン、またはプロジェクトが指定するバージョン（`.nvmrc`、`.node-version`、`volta.node`）が 22 以上なら、そのまま使います。**Node.js 24 以上**（[`.nvmrc`](.nvmrc) に固定）は新規インストール時の選択肢で、**nvm** を優先し、nvm を使いたくない場合にのみネイティブ版を入れます。Node.js がない場合、agent は先に確認したうえで nvm でインストールします。
- **git**。

セッション開始時、コア skill は**環境ヘルスチェック**（`env-check.cjs`）を実行し、次を報告します。

- ブロッカーと警告、それぞれの修正コマンド
- ホスト agent の推測（あなたの確認が必要）
- 使える外部チーム：Codex CLI とそのプラグイン、agy と agy-staff、OpenCode、`PATH` 上のその他の agent CLI、プロジェクトの `.mcp.json` にある MCP サーバー
- プロジェクトにチームポリシー、チームボード、外部コンピュートプランがすでにあるか

agent は、あなたの同意がある場合にのみ何かをインストールし、その後で再チェックします。断った場合は、文書化された代替手段で続行します。

## チームの動き方

**統括はすべてのタスクにフローを与え**、タスクのカードに書きます。タスクに不要な層は飛ばし、質問が出たときに必要に応じて呼び込みます。

| フロー | 経路 | 使う場面 |
|---|---|---|
| `solo` | 統括が自分でやる | 1〜2 ファイル、変更内容が明らか |
| `direct` | 統括 → 実行 → 統括 | 統括の指示書ですべての判断が済んでいる |
| `outsource` | 統括 → 窓口役 → 外部チーム → 社内レビュー → 統括 | 仕様が固まり、コマンドで受け入れ判定できる大量作業 |
| `designed` | 統括 → エキスパート → 実行 → エキスパートの受け入れ → 統括 | 詳細設計が必要、複数モジュールにまたがる、または機微な領域に触れる |
| `designed+outsource` | 上と同じ。機械的な部分はエキスパートが仕様を凍結して外部に出す | 大量作業を含む設計タスク |
| `consult` | 統括 → エキスパート → 統括 | 判断だけが必要で、コードは書かない |

- **L2** が細部を決めます：サブタスク、指示書、受け入れコマンド。**L3 と L4** が実行とテストを行い、実際の受け入れ結果を提出します。独立レビュアーがそれを再実行し、リスクを探します。統合とコミットは常に統括が行います。
- **質問は一層ずつ上がります**：外部チーム → 窓口役 → エキスパート → 統括 → 人間。各層は答えられるものに答え、残りを上に渡します。人間にしか決められない質問（プロダクト上のトレードオフ、お金、認証情報、公開または不可逆な操作）だけが、最後の grill-me リストに入ります。
- **窓口役**は、1 つの外部ジョブに割り当てられる低ティアの社内 subagent です。ジョブを投入し、上限付きで待ち、結果を回収し、変更が範囲内に収まっているかを確認し、受け入れコマンドを実行します。答えが指示書にすでにある素直な質問には自分で答え、機械的な手直しを 1 回送ります。判断が必要な質問だけがエキスパートや統括に届くので、待ち時間や定型チェックがメインセッションのコンテキストを埋めることはありません。
- **永続的な状態**：ホストにネイティブの仕組み（Claude Code の共有タスクリストなど）があれば、リアルタイムの連携に使います。外部チーム、複数セッション、Strict モードが関わる場合、またはホストにネイティブの仕組みがない場合は、状態をリポジトリ内の**チームボード**に書き、そこを信頼できる唯一の情報源とします。

```text
docs/agent-team/
├── README.md       # ボードの索引：読む順番、タスク表、AGENTS.md へのリンク
├── progress.md     # 状態スナップショット、完了ログ、次のキュー、ユーザーの決定、未回答の質問、落とし穴
├── decisions.md    # 番号付きの決定。追記のみで書き換えない
├── lessons.md      # ユーザーによる調整と教訓。ルールに昇格したものは AGENTS.md へリンク
└── tasks/<ID>.md   # タスクまたは外部ジョブごとのカード：フロー、保持者（唯一の書き手）、リース、ログ、質問、結果
```

- **互いに参照し合うドキュメント**：`AGENTS.md` の `## Subagent team` セクションがチームポリシーを持ち、ボードへリンクします。ボードはそこへリンクを返します。各ルールの置き場所は 1 か所だけで、ほかはすべてリンクで参照します。あなたがプロセスを調整したら、すぐに `lessons.md` に記録し（日付と、あなた自身の言葉で）、プロジェクト全体に関わるルールは `AGENTS.md` に書きます。

## Skills

| Skill | 内容 | 読み込まれる場面 |
|---|---|---|
| [`subagent-team`](skills/subagent-team/SKILL.md)（コア） | ホスト agent の検出と確認、初回のチームポリシー、4 層と層 / ティアの区別、タスク分割とタスクごとのフロー、外注の基準と窓口役、チームボードと `AGENTS.md` / `docs/` の相互参照、モード（solo / standard / strict）、指示書テンプレート、実行可能な検証と 3 段階のレビュー、層ごとのエスカレーション、agent の再利用とスロット制限、Claude Code と Codex の違い | タスクが複数のファイルや段階にまたがるとき。作業の分割、フローの選択、委任、モデルや effort の選択、指示書の作成、外部作業の追跡、委任結果のレビュー、教訓の記録、ユーザーに聞くべきか迷うとき |
| [`cli-agent-delegation`](skills/cli-agent-delegation/SKILL.md) | ACP 経由での Google Antigravity（`agy acp`。brief は [agy-staff](https://github.com/keli-wen/agy-staff) のペルソナを借用）と OpenCode、および OpenAI Codex CLI（ラッパー、または OpenAI の Codex プラグイン）への外注：ACP 優先とコンプライアンスのルール、アップグレードの提案、使うチームをユーザーと決め、求めに応じて再確認すること、どの作業をどのチームに渡すか、安全なラッパー、フォールバックの順序、追跡、再開、受け入れ、実測データ。窓口役による上限付きの待機。ACP Registry のほかの ACP agent を導入するためのガイド、その他の CLI や MCP をつなぐためのチェックリスト | 仕様が固まった大量作業を他社の agent に渡すとき、または使える外部 agent を確かめたいとき |
| [`agent-handover`](skills/agent-handover/SKILL.md) | 進捗記録、タスクカードと教訓、ローカルメモリではなくリポジトリに置くルール、コミットハッシュのプレースホルダー、決定記録、引き渡しと引き継ぎのチェックリスト | 作業を受け入れた後、セッションが終わりそうなとき、agent やツールを切り替えるとき、他人の作業を引き継ぐとき |

Claude Code プラグインに同梱される agent：`team-reviewer`（通常の変更、medium effort）と `team-reviewer-deep`（リスクの高い変更や複数モジュールにまたがる変更、high effort）。どちらも指示によって読み取り専用とされ、編集や書き込みのツールを持ちません。ただしテストを実行するために Bash は残しており、Bash でもファイルは書けるので、必要に応じて作業ツリーのフィンガープリントを照合してください（`verification.md` を参照）。

## 補助スクリプト

| スクリプト | 用途 |
|---|---|
| `skills/subagent-team/scripts/env-check.cjs` | セッション開始時の環境ヘルスチェック：Node.js（下限 22、推奨 24 以上、nvm）、git、ホスト agent の推測、外部チーム（Codex CLI とそのプラグイン、agy と `agy acp` の有無、agy-staff、OpenCode、その他の agent CLI、プロジェクトの MCP サーバー）、プロジェクトのチームポリシー（どの外部チームを使うか尋ねるかどうかを含む）とチームボード。保守的な構文で書かれているため、古い Node でも動作して問題を説明できます。 |
| `skills/subagent-team/scripts/team-board.mjs` | チームボード：`init` は `docs/agent-team/` の骨格を作り（既存ファイルは上書きしない）、`new` はタスクカードとその索引行を追加し、`set` はカードと索引行の状態を同時に変更し、`status` はタスクの状態と未回答の質問を集計して、索引・カード・`lessons.md`・`AGENTS.md` の食い違いを報告します（`--strict` を付けると食い違いがあれば失敗します）。 |
| `skills/subagent-team/scripts/model-roster.mjs` | OpenRouter の公開モデル一覧から、Anthropic / OpenAI / Google / DeepSeek の最新モデルを価格とコンテキスト長付きで一覧表示します。`--arena` で LMArena の Code Arena リーダーボードの性能（キー不要）を追加し、`--save` で `compute-config.mjs` 向けのランキングを保存します。抽象ティアを現在のモデルに対応づけるのに使います。 |
| `skills/subagent-team/scripts/compute-config.mjs` | ローカルファイルにあるコンピュートプラン（全体・プロジェクト・ホスト・セッション状態）：`start`（開始時のホスト判定、プロファイル、`ask[]`/`say[]`）、`show`、`profile`、`account`（宣言済みアカウントと `accountQuota`）、`seat`、`host`、`set` / `route` / `schedule`（`--scope session` 対応）、`promote`、`resolve --role <role>`（`--host`、`--profile`、`--count` 対応）、`plan check|render|apply`、`migrate --dry-run`、`quota`、`reviewed`（モデルと設定確認）、`record` および `usage`、`check-models`。ロック付きで書き込み、`.agent-team/` は git の管理外に置かれます。 |
| `skills/subagent-team/scripts/audit-dispatch.mjs` | ハーネスのトランスクリプトから、セッションで実際に何が動いたかを一覧表示します（各 agent のモデルと effort、および外部ジョブ）。Claude Code のみ。 |
| `skills/cli-agent-delegation/scripts/codex-run.mjs` | `codex exec` / `exec resume` を、effort の明示指定を必須にして実行します。`ultra` と `danger-full-access` を拒否し、タイムアウトに対応し、ログと最終回答をファイルに書き、session id 付きの JSON サマリーを出力します。 |
| `skills/cli-agent-delegation/scripts/agy-acp-run.mjs` | agy の公式 ACP サーバー `agy acp` のクライアントです。`run` はモデルと思考レベルを固定し、読み取り専用ジョブには agy の `default` モード、編集には `accept-edits` を使い、すべての権限リクエストを拒否し、正直に自分の名前を名乗り、環境にある Google の認証情報を取り除き、1.5.0 より古い agy を拒否し、タイムアウトと再開に対応し、JSON の要約を出力します。`probe` はハンドシェイクのみで、`--session-check` を付けると空のディレクトリでモードとモデルを一覧表示します。ACP のコア（`acp-core.mjs`）を OpenCode のラッパーと共有します。 |
| `skills/cli-agent-delegation/scripts/agy-run.mjs` | ACP のない agy 向けのフォールバック：`agy -p` を print モードで実行し、実行のたびにそのリスクを警告します。モデル id を検証し、Claude / GPT モデルへの回り道を拒否し、`--write` を制限なしモードに対応させ、conversation id による継続に対応します。 |
| `skills/cli-agent-delegation/scripts/opencode-acp-run.mjs` | `opencode acp` 用の ACP クライアント。`run` はモデルと effort を固定し、読み取り・許可した編集・許可リストのシェルコマンド以外をすべて拒否する OpenCode agent を注入します。権限リクエストはすべて却下するので承認待ちで止まりません。タイムアウトと再開に対応し、JSON サマリーを出力します。`probe` はトークンを使わずに OpenCode のモデルと effort レベルを一覧します。 |
| `skills/cli-agent-delegation/scripts/doctor.mjs` | 読み取り専用の環境レポート：CLI の有無とバージョン、Codex のデフォルト effort の落とし穴、使えるモデル、agy-staff（バージョン付き。`--check-updates` で最新リリースと比較）と Codex プラグイン、`agy acp` と `opencode acp` が使えるか、そして提案できるアップグレードの一覧と正確なコマンド。 |

## 初回利用：チームポリシーを決める

コア skill がプロジェクトで初めて動くとき、`AGENTS.md`（または `CLAUDE.md`）の中に `## Subagent team` セクションを探します。

なければ、ホスト agent、使えるモデル、外部チーム、プロジェクトにある既存のドキュメントを検出したうえで、7 つの短い質問をします。各質問には検出結果から事前入力した推奨回答が付いており、まとめて一度に受け入れることもできます。回答はそのセクションに書き込まれ、以後のセッションは改めて聞かずにそれに従います。

1. **ホスト agent**：検出結果を確認し、このプロジェクトを他の agent からも使うかどうかを答えます。
2. **モデルポリシー**：
   - `auto`（推奨）：メインセッションが、その時点で使えるモデルから役割ごとに推奨のモデルと effort を選び、何を選んだかを伝えます。
   - `fixed`：すべてのティアについて、あなたがモデルと effort を指定します。
   - `hybrid`：一部の役割は固定、残りは auto。
3. **利用プロファイル**（コンピュートプランに保存し、ポリシーからはポインタのみ記載）：`balanced` / `frugal` / `performance` / `load-balance`（旧ポリシーの `Cost preference:` の `economize` / `max-quality` は自動で対応付けられます）。
4. **外部チーム**：どれを使うか、どの方法（CLI / プラグイン / ACP / MCP）でつなぐか、どれがファイルを編集してよく、どれがレビューのみか。今後のセッション開始時に、使うチームを改めて尋ねるかどうか。まだコンピュートプランがない場合は、同じダイアログで下書きされたプラン（役割ごとのモデルと effort、フォールバック、時間枠）と保存先を確認します。
5. **チームボード**：`docs/agent-team/` とホストのネイティブなタスクリストの併用を推奨します。
6. **外注しないパスと共有ファイル**：例として、課金・決済・認証のパス、言語ファイルやドキュメント索引。
7. **コミットとプッシュのルール**。

このセクションはいつでも手で編集できます。テンプレートとルール：[project-setup.md](skills/subagent-team/references/project-setup.md)。後であなたがプロセスを調整すると、このセクションが更新され、その変更が `lessons.md` に記録されます。

## 開発

```bash
npm test          # オフラインのユニットテスト（偽の codex / agy / opencode 実行ファイルと fixtures）
npm run check     # frontmatter、リンク、バージョンの一致、レビュー prompt の同期、プライバシースキャン
```

非公開にしたい語（プロジェクト名、内部ホスト名）は、追跡されない `.privacy-denylist` に 1 行に 1 つずつ書きます。以後、それらがリポジトリに現れると `npm run check` が失敗します。コントリビューターのルール：[AGENTS.md](AGENTS.md)。

## 謝辞

- Keli Wen による [agy-staff](https://github.com/keli-wen/agy-staff)：このリポジトリがペルソナとジョブの規律を借りている agy プラグインで、他のワーカー CLI をラップする際のお手本でもあります。
- [T3 Code](https://github.com/pingdotgg/t3code)：ACP を優先する provider 設計とアカウントのルールが、導入ガイドとコンプライアンスのルールの土台になりました。
- [anthropics/skills](https://github.com/anthropics/skills) と [Agent Skills 仕様](https://agentskills.io/specification)。

## 作者

**Justin** · 𝕏 [@interjc](https://x.com/interjc) · [interjc.net](https://interjc.net) · GitHub [@interjc](https://github.com/interjc)

## ライセンス

v0.3.4 以降、本プロジェクトには [MIT with Commons Clause v1.0](LICENSE) が適用されます。

- ライセンス条件に従う限り、無償での利用・改変・再配布が認められ、商用の業務にも利用できます。
- 本プロジェクト自体や、その機能に価値の全部または大部分を依存する製品・サービスの販売は禁止されます。この条件に該当する有料ホスティング、コンサルティング、サポートも制限の対象です。
- 原版または改変版を再配布する際は、著作権表示、MIT の許諾表示、Commons Clause の表示を保持してください。

これはソース公開型ライセンスであり、OSI 承認のオープンソースライセンスではありません。以前に MIT で公開されたバージョンには引き続き MIT が適用され、付与済みの MIT の権利が取り消されることはありません。詳細はライセンス全文に従います。
