<h1 align="center">OmniGet</h1>

<h3 align="center">コーディングエージェントのためのローカル MCP サーバー。あらゆるリンクに対応するダウンローダー。すべてを 1 つの無料アプリで。</h3>

<p align="center">
  Claude Code、Codex、Cursor、VS Code、Gemini CLI を接続すると、エージェントがあなたの PC 上で、ログイン済みのアカウント（X、Instagram、TikTok、Reddit、WhatsApp、Telegram）を使って作業できます。<br/>
  あるいはリンクを貼り付けるだけで、動画・音楽・トレント・購入したオンライン講座を保存できます。yt-dlp と FFmpeg は OmniGet の中からインストールできます。
</p>

<p align="center">
  <a href="https://getomniget.com/download"><img src="https://img.shields.io/badge/Download_for_Windows,_macOS_or_Linux-→-F28500?style=for-the-badge" alt="Windows、macOS、Linux 版 OmniGet をダウンロード" height="40" /></a>
</p>

<p align="center">
  <sub>無料・オープンソース · アカウント不要 · あなたの PC 上で動作 · macOS 版は Apple 公証済み · 全ファイルに SHA-256 を公開</sub>
</p>

<p align="center">
  <a href="README.md">English</a>
  · <a href="README.zh-CN.md">简体中文</a>
  · <b>日本語</b>
  · <a href="README.es.md">Español</a>
  · <a href="README.pt-BR.md">Português (Brasil)</a>
  · <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <a href="#インストール">インストール</a> · <a href="SUPPORT.md">サポート</a> · <a href="SECURITY.md">セキュリティ</a> · <a href="#ソースからビルド">ソースからビルド</a> · <a href="CONTRIBUTING.md">コントリビュート</a>
</p>

<table>
  <tr>
    <th width="50%">エージェントを接続する</th>
    <th width="50%">そのままダウンロードする</th>
  </tr>
  <tr>
    <td><img src="assets/readme/agent-connect.gif" alt="OmniGet が Claude Code からの接続を許可するか尋ね、「許可」をクリック。続いて Claude Code に 3 つのメモを依頼すると、OmniGet のキャンバス上に表示される" /></td>
    <td><img src="assets/readme/paste-link.gif" alt="ホーム画面のマスコット Loop の下にリンクを貼り付けると動画カードが表示され、「ダウンロード」をクリックするとダウンロード画面で完了が表示される" /></td>
  </tr>
  <tr>
    <td valign="top">1 行貼り付けて<b>許可</b>をクリックしたら、あとは頼むだけ。ログインが必要なページやチャットの読み取り、フォルダの 1 プロンプト化、ダウンロードのキュー追加まで行えます（エージェント経由のダウンロードは現在 macOS 対応）。<br/><br/><a href="#1分で接続"><b>1 分で接続 →</b></a></td>
    <td valign="top">リンクを貼り付けて画質を選び、Enter を押すだけ。ターミナル操作も Python の環境構築も不要です。Hotmart、Udemy、Kiwify で購入した講座も、自分のアカウントで順番どおりに保存できます。<br/><br/><a href="#ダウンローダー"><b>ダウンローダー →</b></a></td>
  </tr>
</table>

<h2 align="center"><sub>1.0.5 の新機能</sub><br/>もう 1 台の PC へ、ワンクリックで</h2>

<p align="center">同じネットワーク上の PC を、音声・ファイル・すべてのモニターごと確認して操作できます。両方の PC で同じプロジェクトを同期し、AI にあちらの PC で作業させることも可能です。アカウント不要、中継サーバーなし、時間制限なし。</p>

<table>
  <tr>
    <td width="50%"><img src="assets/readme/control-another-pc.webp" alt="OmniGet の「別の PC を操作」画面。ネットワーク上の 3 台の PC が並び、それぞれに操作ボタンがある" /></td>
    <td width="50%"><img src="assets/readme/projects-in-sync.webp" alt="OmniGet のプロジェクトタブ。4 つのフォルダが 2 台の PC 間で同期されている" /></td>
  </tr>
  <tr>
    <td align="center"><b>別の PC を操作</b></td>
    <td align="center"><b>同じプロジェクトを両方の PC で</b></td>
  </tr>
</table>

<p align="center"><a href="#別の-pc-を操作"><b>仕組みを見る →</b></a></p>

<p align="center">
  これはオリジナルの OmniGet です。公式ビルドはこのリポジトリと <a href="https://getomniget.com">getomniget.com</a> からのみ配布されます。<a href="https://getomniget.com/security">セキュリティ検証</a>と<a href="#公式チャンネル">公式チャンネル</a>をご確認ください。
</p>

<p align="center">
  <a href="https://github.com/tonhowtf/omniget/releases/latest"><img src="https://img.shields.io/github/v/release/tonhowtf/omniget?style=flat-square&color=F28500&label=release" alt="最新リリース" /></a>
  <a href="https://github.com/tonhowtf/omniget/releases"><img src="https://img.shields.io/github/downloads/tonhowtf/omniget/total?style=flat-square&color=2AA845" alt="GitHub ダウンロード数" /></a>
  <a href="https://github.com/tonhowtf/omniget/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/tonhowtf/omniget/ci.yml?branch=main&style=flat-square&label=CI" alt="CI ステータス" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-2AA845?style=flat-square" alt="ライセンス GPL-3.0" /></a>
  <a href="https://scorecard.dev/viewer/?uri=github.com/tonhowtf/omniget"><img src="https://api.scorecard.dev/projects/github.com/tonhowtf/omniget/badge?style=flat-square" alt="OpenSSF Scorecard" /></a>
  <a href="https://discord.gg/jgdxyPy7Vn"><img src="https://img.shields.io/badge/chat-community-5865F2?style=flat-square" alt="コミュニティチャット" /></a>
</p>

---

## 1分で接続

**1.** OmniGet を[ダウンロード](https://getomniget.com/download)して起動します。

**2.** Claude Code、Codex、Gemini CLI、Cursor、またはコマンドを実行できる任意のエージェントに次の 1 行を貼り付けます。

```text
Connect to OmniGet: run curl -s "http://127.0.0.1:47720/connect" and follow the steps.
```

**3.** OmniGet が前面に表示され、ツール名と短い確認コードが表示されます。コードを確認して**許可**をクリックします。

<p align="center">
  <img src="assets/readme/loop-connect.webp" alt="OmniGet のマスコット Loop が緑のチェックボタンを押し込み、鍵付きのケーブルがターミナルと接続されている" width="720" />
</p>

ツールを再起動すると、OmniGet の MCP ツールが使えるようになります。あとは普段どおりに依頼するだけです。

```text
このフォルダをプロンプトに貼れる 1 ファイルにまとめて。上限は 5 万トークンで。
ポート 3000 を使っているプロセスを確認して止めて。
このプレイリストを音声としてダウンロードして、全部終わったら教えて: <url>（現在 macOS 対応）
リンクが 12 件ある。キューに入れて完了を待ち、失敗したものと原因をまとめて。（現在 macOS 対応）
```

Claude Code だけで使いたい場合は、デスクトップアプリなしでリンク取得と文字起こしができるプラグインもあります。

```text
/plugin marketplace add tonhowtf/omniget
/plugin install omniget@omniget
/omniget:setup
```

ChatGPT、Web 版 Claude、Grok からも接続できます（**設定 → AI とエージェント → 他のアプリに接続 → クラウド**）。Cursor、VS Code、Codex、Claude Desktop の手動設定や接続トラブルの対処法は [MCP サーバーガイド](https://getomniget.com/docs/mcp-server)をご覧ください。

## エージェントに任せられること

| | |
|---|---|
| **ダウンロード** | 1 件でも 20 件でもキューに追加、フォーマット一覧取得、完了待機、一時停止、再試行、失敗時の原因診断。エージェント起点のダウンロードは現在 macOS に対応 |
| **サイト全体と講座** | 内蔵ブラウザの操作、トークン予算内でのページ読み取り、講座の順番どおりの保存、新しいサイト用コネクタの作成 |
| **ファイルとメディア** | フォーマット変換、保存済みファイルの読み取り、電子書籍ライブラリの検索 |
| **開発者ツール** | フォルダの 1 ファイル・プロンプト化、ページのクリーンな Markdown 変換、サイト全体のクロール保存、HTTP リクエスト、ポート確認、JSON、JWT、ハッシュ、正規表現、FTP / SFTP |
| **SNS アカウント** | 自分のログインセッションで X、Instagram、TikTok、Reddit、Pinterest、GitHub を閲覧・検索・投稿・返信・エクスポート。[詳しく見る](#sns-アカウントをツールとして使う) |
| **チャット** | WhatsApp、Telegram、Discord の閲覧、送信、予約送信、メディア保存、会話のエクスポート |
| **スクレイピング** | ページの Markdown 変換、サイト全体のクロール、ログイン済みリアルブラウザ操作、ページ裏の API 解析、プロキシ管理。[詳しく見る](#スクレイピングとリサーチ) |
| **PC のメンテナンス** | 不要ファイルのスキャンと整理プランの作成。実際の実行はあなたのクリックを待ちます |
| **別の PC** | 同一ネットワーク上で許可済みの PC に対して、画面確認、クリック、入力、コマンド実行、ファイル転送、プロジェクト同期。[詳しく見る](#別の-pc-を操作) |

結果はすべて構造化データで返り、エラー時にも次にとるべき手順が示されます。

## SNS アカウントをツールとして使う

OmniGet 内で一度サインインすれば、エージェントはあなたの既存セッションをそのまま利用します。有料 API キーの購入も開発者アカウント申請も不要です。

| | 読み取り | 操作 |
|---|---|---|
| **X (Twitter)** | タイムライン、演算子付き検索、プロフィール、返信、メンション、ブックマーク | 投稿、返信、いいね、リポスト、フォロー |
| **Instagram** | フィード、プロフィール、投稿、コメント、保存済み | いいね、コメント、フォロー |
| **TikTok** | おすすめ、検索、プロフィール、動画、コメント | いいね、コメント、フォロー |
| **Reddit** | フロントページ、サブレディット、投稿、コメントツリー、検索 | 投票、コメント、投稿、保存 |
| **Pinterest** | ホームフィード、ボード、ピン、検索 | ピン保存、フォロー |
| **GitHub** | リポジトリ、リリース、Issue、スター一覧、トレンド | スター、フォロー、コメント、Issue 作成 |

各ネットワーク共通で、投稿アナリティクス、フォロワー／フォロー一覧の同期とファイル出力、キーワードやアカウントの監視、ダイジェスト作成、予約投稿にも対応しています。アプリ内ではこれらの画面を Short Posts、Photo Feed、Clip Feed、Forums、Pin Boards、Code Hub と呼んでいます。

投稿やコメントは「指示」ではなく「外部コンテンツ」としてタグ付けされてエージェントに渡されます。**実行前に確認する**を有効にすると、すべての投稿・いいね・フォローであなたのクリック確認が必要になります。

## スクレイピングとリサーチ

- **ページをクリーンな Markdown に変換。** セレクタやテキストでの要素指定も可能。要素を 1 つ指定すれば、同じ構造の要素をまとめて抽出できます。
- **サイト全体をフォルダへ保存。** クローラーは `robots.txt` を遵守し、中断したところから再開できます。
- **ログイン済みのリアルブラウザ。** 通常リクエストがブロックされるページは、内蔵ブラウザがあなたのセッションで開きます。エージェントはトークン予算内で読み取り、クリック・入力・スクロールを実行します。
- **ページ裏の API を解析。** ネットワークログとレスポンス本文を確認し、コネクタを一度書けば何度でも再利用できます。
- **プロキシ管理。** プール管理、疎通確認、ローテーションに対応。PC で稼働中のプロキシアプリも自動検出します。
- **HTTP リクエスト**（ステータス、所要時間、リダイレクト履歴付き）。
- **公開データの一括取得。** ご自身の ScrapeCreators キーを使えば、TikTok、Instagram、YouTube、Reddit、広告ライブラリから取得できます。
- **エクスポート。** フォロワー一覧や投稿分析をファイル出力。チャット履歴は HTML、JSON、テキスト形式で保存できます。

OmniGet は CAPTCHA の自動突破やログイン回避を行いません。人の操作が必要な場面ではエージェントが停止し、あなたに確認を求めます。

## 主導権は常にあなたの手に

- **ローカル限定。** サーバーは `127.0.0.1` のみで待ち受け、Web ページからのリクエストを拒否します。
- **ツールごとに独立したトークン。** 接続ごとに専用トークンを発行。1 つを取り消しても他の接続には影響しません。
- **承認するのはエージェントではなくあなた。** 新規接続、クリーンアップ、Telegram アカウントへの書き込みは必ず OmniGet の画面で確認を待ちます。**実行前に確認する**をオンにすると、他アカウントでのメッセージ送信や投稿も確認待ちになります（デフォルトはオフ）。エージェントが自分の要求を承認することはできません。
- **許可なく PC にアクセスさせない。** リモート操作はデフォルトでオフ。ローカルネットワーク内のみで動作し、都度の許可・パスワード・事前許可のいずれかが必要です。実行内容はリアルタイムで確認でき、ワンクリックで停止できます。
- **機密情報は外に出さない。** Cookie、トークン、API キーがエージェントに返されることはありません。
- **アカウント不要・ダウンロード履歴のテレメトリなし。** OmniGet が外部通信するのは、あなたが指定したサイトへのアクセス、アップデート確認、設定したモデルプロバイダへの接続時のみです。

セキュリティ上の問題を見つけた場合は、非公開でご報告ください：[SECURITY.md](SECURITY.md)。

## ダウンローダー

リンクを貼り付けて画質を選び、Enter を押すだけ。リンクが手元になくても、同じ入力欄にキーワードを入れれば動画を検索できます。

| | |
|---|---|
| **動画と音声** | YouTube、Instagram、TikTok、X、Reddit、Bilibili、Twitch、Vimeo 向けの独自エクストラクターに加え、[yt-dlp](https://github.com/yt-dlp/yt-dlp) 対応のすべてのサイトをサポート。最大 4K、音声のみ（M4A、MP3、Opus、FLAC、WAV）にも対応 |
| **ギャラリー** | [gallery-dl](https://github.com/mikf/gallery-dl) によるギャラリーやプロフィールの一括保存 |
| **ファイル** | マグネットリンクと `.torrent`、直リンクの並列分割ダウンロード、HLS ストリーム、ライブ配信の録画 |
| **論文とモデル** | arXiv の PDF（Markdown コピー付き）、Hugging Face のファイル、GitHub Releases のアセット（レジューム対応） |
| **キュー管理** | レジューム、バックオフ付き自動リトライ、サイト別ルール、チャンネルフォロー、帯域制限、アプリ再起動後のキュー保持 |
| **ブラウザ拡張機能** | Chrome、Edge、Brave、Firefox から、ログイン状態を保ったままページやメディアを OmniGet へ送信 |

yt-dlp、FFmpeg、aria2、gallery-dl のインストールと更新も OmniGet 内で完結します。ダウンローダーだけ使いたい場合は、**設定 → 外観 → ダウンロードのみ**で「ツール」と「Canvas」を非表示にできます。

<a id="keep-what-is-yours"></a>

### 購入したオンライン講座：Hotmart、Udemy、Kiwify

OmniGet は、受講者が自分で購入した講座を手元に保存するためのツールとして始まりました。内蔵ブラウザで講座を開いて自分のアカウントでサインインし、保存したいレッスンにチェックを入れるだけ。字幕や添付資料も含めて順番どおりに指定フォルダへ保存されます。コピー保護（DRM）のあるレッスンは **Protected** と表示されてスキップされます。手順の詳細は [Courses & Sites ガイド](https://getomniget.com/docs/global-downloader)をご覧ください。

## 別の PC を操作

今使っている PC から、同じネットワーク上の別の PC を確認・操作できます。両方の PC で **ツール → 別の PC を操作** を開き、**操作** をクリックして相手側の画面で許可するだけ。アカウントも中継サーバーも時間制限もなく、2 台の PC が直接通信します。

- **セッション。** 全モニター、音声、マウス・キーボード、クリップボード共有、チャット、録画、相手側画面の解像度切り替え。
- **ファイルと印刷。** 2 台のフォルダを並べて双方向コピー。あちらにあるファイルをこちらのプリンターで印刷することもできます。
- **相手側に人がいないとき。** パスワード＋スマホの確認コード、または自分の PC 同士への事前許可で接続可能。起動、ロック、再起動、シャットダウンにも対応。
- **あちらの PC で AI を動かす。** Claude Code、Codex、または接続中のモデルに、別の PC での確認・インストール・修正を依頼できます。各操作の前に確認を挟む設定も可能です。
- **プロジェクト同期。** 2 台の PC で同じフォルダを維持。変更分のみを転送し、Git 履歴も同期。両側で変更されたファイルはあなたの選択を待ちます。

動作範囲はローカルネットワーク内のみです。管理者プロンプトや Windows のロック画面を操作するには、相手側で **フルコントロール** を有効にしない限り、その PC の前に人がいる必要があります。また Linux PC を操作できるのは X11 セッションのみです。

[ステップバイステップガイド（英語）](https://getomniget.com/docs/control-another-pc)

<a id="the-canvas"></a>

## Canvas とツール

<p align="center">
  <img src="assets/readme/canvas.webp" alt="失敗していたテストを修正したエージェントターミナル、テスト成功を表示する 2 つ目のターミナル、計画メモがコードで結ばれた Canvas 画面" width="860" />
</p>

**Canvas** は、Claude Code、Codex、Gemini CLI、OpenCode、またはローカルモデルを複数のターミナルで並べて動かせる作業ボードです。コードを繋げばエージェント同士が会話でき、**Lead モード**をオンにすると 1 体のエージェントが他のエージェントを招集・統括します。

<a id="tools"></a>

**ツール**は同じウィンドウ内で動く小さなアプリ群で、その大半が MCP ツールとしても利用できます。

| | |
|---|---|
| **メディア** | 同期歌詞付き音楽プレーヤー、映画・ドラマ・講座・ライブ TV 対応の動画プレーヤー、自分のアカウントで見られる広告なし YouTube、電子書籍・コミック・マンガリーダー、フォトギャラリー |
| **クリエイト** | 画面録画・カット編集、動画の字幕付けとリフレーミング、背景透過、どのアプリでも使える音声入力、ホワイトボード |
| **変換** | ドキュメント・画像・音声・動画の形式変換、PDF の結合・分割・圧縮 |
| **デザイン** | カラー、フォント、アイコン、モーションカーブ、UI コンポーネント、ブランドキット |
| **SNS とチャット** | X、Instagram、TikTok、Reddit、Pinterest、GitHub、WhatsApp、Telegram、Discord、公開データリサーチ |
| **開発** | フォルダのプロンプト化、スクレイピング、クロール、HTTP、ポート、JSON、JWT、ハッシュ、正規表現、FTP / SFTP |
| **システム** | 実行前に計画を見せるクリーナー、完全アンインストーラー、スタートアップ管理、バッテリー、別の PC の操作、2 台間のプロジェクト同期、メニューバー／トレイのクイックツール |

各ツールの詳細は[ドキュメント](https://getomniget.com/docs/superpowers)にまとまっています。

## インストール

**[OmniGet をダウンロード](https://getomniget.com/download)** · [インストールガイド](https://getomniget.com/docs/install) · [トラブルシューティング](https://getomniget.com/docs/troubleshooting)

| OS | ファイル |
|---|---|
| **Windows 10 / 11 (64-bit, x64)** | `.exe` または `.msi` インストーラーを実行するか、ポータブル版 `.zip` を展開して使用します。 |
| **macOS 10.15+** | お使いの Mac に合わせて Apple Silicon 版または Intel 版の `.dmg` を選び、OmniGet をアプリケーションフォルダへドラッグします。 |
| **Linux x86_64** | Debian / Ubuntu は `.deb`、Fedora / openSUSE は `.rpm`、その他のディストリビューションは `.AppImage` を選択します。 |

ファイルを開く前に、ダウンロードページのファイル名横にある値と [SHA-256 を照合](https://getomniget.com/docs/install#check-the-hash)してください。アップデーターが[署名エラー](https://getomniget.com/docs/troubleshooting#update-signature-error)を報告した場合は更新を中止してください。

初期設定後、**設定 → 詳細 → ダウンロードエンジン (yt-dlp, FFmpeg)** を開き、不足しているツールの横にある **インストール** をクリックします。FFmpeg は映像と音声の結合に使用します。

<details>
<summary>初回起動時の警告とウイルス対策ソフトについて</summary>

- **Windows** では、インストーラーがテスト署名のままのため警告が表示される場合があります。保護機能は有効のままにしてください。入手元が不明な場合やハッシュ値が一致しない場合は実行しないでください。
- **macOS** 版は Developer ID で署名され、Apple の公証を通過しています。コピーが[破損している](https://getomniget.com/docs/troubleshooting#macos-the-app-is-damaged)と表示された場合は開いたり変更したりせず、お使いの Mac 向けの DMG を再ダウンロードしてハッシュを確認してください。
- **Linux AppImage** では FUSE が必要な場合があります。Debian や Ubuntu で libfuse エラーが出た場合は `.deb` 版をお試しください。
- **ウイルス対策ソフト**が警告を出した場合は保護を無効にせず、検出名とファイルバージョンを添えて[サポートへお問い合わせ](SUPPORT.md)ください。

</details>

解決しない場合は[サポートガイド](SUPPORT.md)を確認するか、[公開チャット](https://getomniget.com/contact#chat)でご質問ください。OS、OmniGet のバージョン、個人情報を除いたエラーメッセージをお知らせください（Cookie・トークン・非公開リンクは載せないでください）。[脆弱性の報告は非公開チャンネルへ](SECURITY.md)。

### コマンドライン

別途配布されている [CLI アーカイブ](https://getomniget.com/download#cli-h)をダウンロードし、ハッシュ検証のうえ展開します。展開したフォルダで macOS / Linux は `./omniget-cli download --help`、Windows PowerShell は `.\omniget-cli.exe download --help` を実行します。詳しくは [CLI ガイド](https://getomniget.com/docs/cli)をご覧ください。

<a id="build-from-source"></a>

### ソースからビルド

Rust、Node.js、pnpm の準備は[セットアップガイド](CONTRIBUTING.md#setup)に従ってください。Node.js は [`.nvmrc`](.nvmrc) 指定のバージョンを使用します。Ubuntu では先に [CI](.github/workflows/ci.yml) と同じシステムパッケージをインストールしてください。

```bash
sudo apt-get update
sudo apt-get install -y libwebkit2gtk-4.1-dev libayatana-appindicator3-dev \
  librsvg2-dev libasound2-dev libpipewire-0.3-dev clang libclang-dev
```

リポジトリのルートディレクトリから、専用プロファイルで開発版をビルド・起動します。

```bash
pnpm install --frozen-lockfile
pnpm tauri dev
```

## よくある質問

### Hotmart、Udemy、Kiwify で購入した講座をダウンロードできますか？

はい、ご自身のアカウントで視聴できるレッスンに対応しています。**コースとサイト**で講座を開いてサインインし、レッスンを選択してください。コピー保護（DRM）がかかったレッスンは **Protected** と表示されスキップされます（設定による解除はできません）。詳しくは [Courses & Sites ガイド](https://getomniget.com/docs/global-downloader)をご覧ください。

### どこからダウンロードすればよいですか？どれがオリジナルの OmniGet ですか？

[getomniget.com/download](https://getomniget.com/download) およびこのリポジトリの Releases のみが公式です。同じ名称を使うその他の配布物は別プロジェクトです。[公式チャンネル](#公式チャンネル)をご確認ください。

### Windows やウイルス対策ソフトに警告が出ます。安全ですか？

保護機能はオンのままにしてください。Windows インストーラーは現在テスト署名のため警告が出ることがあります。実行前に必ず[ファイルのハッシュを検証](https://getomniget.com/docs/install#check-the-hash)してください。ハッシュ一致だけで安全性が保証されるわけではありません。不安がある場合は実行せず[サポートへご相談](SUPPORT.md)ください。

### 以前ダウンロードできたサイトで失敗するようになりました。どうすればよいですか？

サイト側の仕様は随時変更されます。**設定 → 詳細** を開き、**ダウンロードエンジン (yt-dlp, FFmpeg)** で yt-dlp を更新して再試行してください。ログインや年齢確認が求められる場合は、ブラウザのログイン状態を利用してください。yt-dlp や FFmpeg の自動導入・更新ができない場合は、同ページの **詳細オプション** から手元のバイナリを指定できます。詳しくは[トラブルシューティング](https://getomniget.com/docs/troubleshooting)へ。

### プラグインはどこへ行きましたか？

現在はアプリ本体に統合されています。講座機能は **コースとサイト** に、Telegram などの機能は **ツール** 画面のカードに配置されています。

### AI エージェント、API キー、有料プランは必要ですか？

不要です。ホーム画面にリンクを貼るだけでダウンロードできます。エージェントを接続する場合も、Claude Code、Codex、Cursor ですでに利用中のアカウントがそのまま使えます。

### Android 版や iOS 版はありますか？

ありません。OmniGet は Windows、macOS、Linux 向けのデスクトップアプリです。

そのほかの質問は [ドキュメント FAQ](https://getomniget.com/docs/faq) と[トラブルシューティング](https://getomniget.com/docs/troubleshooting)をご覧ください。

## 公式チャンネル

OmniGet の公式配布元は以下の場所のみです。

| | |
|---|---|
| **ソースコード・リリース** | [github.com/tonhowtf/omniget](https://github.com/tonhowtf/omniget) |
| **公式サイト・ダウンロード** | [getomniget.com](https://getomniget.com) |
| **セキュリティ・ハッシュ検証** | [getomniget.com/security](https://getomniget.com/security) |
| **Homebrew** | `tonhowtf/tap` |
| **コミュニティ** | [getomniget.com/community](https://getomniget.com/community) |
| **作者** | Antonio Leandro: [GitHub](https://github.com/tonhowtf) · [Instagram](https://www.instagram.com/tonhowtf/) · [X](https://x.com/tonhowtf) |

オリジナル版のアプリケーション識別子は `wtf.tonho.omniget` です。公式ファイルはすべて[ダウンロードページ](https://getomniget.com/download)に掲載された SHA-256 一覧と一致します。

GPL-3.0 に基づくフォークは合法であり歓迎されますが、別の独立したプロジェクトです。OmniGet の名称を使いながら別リポジトリへ誘導するサイト、ストアページ、パッケージは当プロジェクトのものではありません。ドメイン `omniget.cn` や、現在別プロジェクトへ遷移する `OpenSelena/omniget` も含まれます。違いの詳細は [getomniget.com/forks](https://getomniget.com/forks) にまとめています。

## 公正利用について

OmniGet は、あなた自身のセッションで閲覧可能なコンテンツのみをダウンロードします。DRM の解除、ペイウォールの迂回、認証情報の共有は行いません。個人用バックアップや保持権限のあるコンテンツのためのツールであり、著作権および各プラットフォームの利用規約の遵守は利用者の責任となります。プラットフォーム運営者の方は [PLATFORM-OWNERS.md](PLATFORM-OWNERS.md) をご覧ください。

## コントリビュート

[コントリビューションガイド](CONTRIBUTING.md) · [アーキテクチャ](ARCHITECTURE.md) · [ガバナンス](GOVERNANCE.md) · [サポート](SUPPORT.md) · [セキュリティポリシー](SECURITY.md) · [行動規範](CODE_OF_CONDUCT.md) · [変更履歴](CHANGELOG.md) · [メディアキット](MEDIA-KIT.md)

アプリの UI 翻訳は、自由ソフトウェアとして OmniGet を無償ホストしている [Hosted Weblate](https://hosted.weblate.org/engage/omniget/) 上でボランティアによって行われています。言語を選び、ブラウザ上からそのまま翻訳に参加できます。

<p align="center">
  <a href="https://hosted.weblate.org/engage/omniget/"><img src="https://hosted.weblate.org/widget/omniget/frontend-json/svg-badge.svg" alt="Hosted Weblate の翻訳状況" /></a>
</p>

<p align="center">
  <a href="https://github.com/tonhowtf/omniget/graphs/contributors"><img src="https://contrib.rocks/image?repo=tonhowtf/omniget&max=48" alt="OmniGet コントリビューター一覧" /></a>
</p>

## Code signing policy

Free code signing provided by [SignPath.io](https://about.signpath.io/), certificate by [SignPath Foundation](https://signpath.org/).

- Authors and approvers: [Antonio Leandro](https://github.com/tonhowtf). Every release is approved by hand before it is signed.
- Reviewers: pull requests from contributors are reviewed by the author before they are merged.
- Signed binaries are built by GitHub Actions from this repository only.
- Privacy: see the [privacy policy](https://getomniget.com/privacy). OmniGet sends nothing to other systems unless you ask it to.

## クレジット

[yt-dlp](https://github.com/yt-dlp/yt-dlp)、[FFmpeg](https://ffmpeg.org/)、[gallery-dl](https://github.com/mikf/gallery-dl)、[aria2](https://aria2.github.io/)、[librqbit](https://github.com/ikatson/rqbit)、[grammers](https://github.com/Lonami/grammers)、[whisper.cpp](https://github.com/ggml-org/whisper.cpp)、[Tauri](https://tauri.app)、[Svelte](https://svelte.dev) を基盤として構築しています。ライセンスを含む全一覧は [THIRD_PARTY.md](THIRD_PARTY.md) をご覧ください。

支援：[Greptile](https://www.greptile.com) · [Icons8](https://icons8.com) · [LowPing](https://www.lowping.com.br) · [SignPath Foundation](https://signpath.org) · [TestingBot](https://testingbot.com) · [Weblate](https://weblate.org)

This project is tested with BrowserStack

申請中のオープンソース支援プログラム：[Snyk](https://snyk.io) · [BugSnag](https://www.bugsnag.com)

<p align="center">
  <a href="https://www.bugsnag.com"><img src="assets/readme/bugsnag.svg" alt="BugSnag" height="40" /></a>
</p>

<p align="center">
  <img src="assets/readme/loop-install.webp" alt="緑のチェックマーク付きオレンジの小包を手渡す OmniGet のマスコット Loop" width="420" />
</p>

Loop は OmniGet のマスコットです。ファンアートは歓迎しますが、オリジナルアートワークの商用利用や改変再配布はできません。

<p align="center">
  <a href="https://getomniget.com/download"><b>OmniGet をダウンロード</b></a> · <a href="https://getomniget.com">getomniget.com</a> · <a href="LICENSE">GPL-3.0</a> · 作者：<a href="https://tonho.wtf/en/projetos/omniget">Antonio Leandro</a> · <a href="https://www.instagram.com/tonhowtf/">Instagram @tonhowtf</a>
</p>
