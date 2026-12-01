# チームチャットアプリ

## 何のアプリか

社内の連絡と相談を、話題ごとの「チャンネル」に分けてやり取りする、社内向けのチャットアプリです。PC のブラウザで使います（画面の最小幅は 1280px）。

- Laravel 10 / MySQL 8.4 / Laravel Sail（Docker）
- 画面は Blade で、JavaScript は使っていません
- クライアントの要求は [`docs/spec.md`](docs/spec.md)、このアプリの決めごとは [`docs/design/`](docs/design/README.md) にあります

## できること

くわしい決まりは [`docs/design/features.md`](docs/design/features.md) にあります。

| 分類 | できること |
|:--|:--|
| アカウント | 新規登録、ログイン、ログアウト。公開API以外は、ログインしないと使えません |
| チャンネル | 一覧を見る、公開またはプライベートで作る。名前と説明の編集、削除は、作った人だけができます。公開範囲は、作ったあとに変えられません |
| メンバー管理 | プライベートチャンネルを作った人が、メンバーを一覧で見る・追加する・外す。追加は、表示名かメールアドレスの完全一致です |
| メッセージ | 読む、書く（1,000文字まで）。自分が書いたものは、期限なく編集・削除できます。直すと「編集済み」が付き、消すと「このメッセージは削除されました」の表示が残ります |
| スレッド | メッセージに返信する（返信は1段まで）。返信の件数が元のメッセージに出ます |
| 検索 | メッセージの本文を、キーワードで探します（スペースで区切ると、すべてを含むもの）。結果は新しい順に1ページ20件で、押すとそのメッセージの位置が開きます |
| 公開API | 公開チャンネルの一覧と、そのメッセージを、ログインなしで読めます（読み取り専用） |

**プライベートチャンネルは、メンバーでない人には、あることも見せません。**一覧・サイドバー・検索結果に出ず、URL を直接開いても、存在しないチャンネルと同じ 404 になります。メンバーから外された人は、自分が書いたメッセージも含めて、見ることも直すこともできなくなります。

通知、新着の自動表示、ダイレクトメッセージ、ファイルの添付、リアクション、未読の管理、管理者の機能、パスワードの再設定、退会、スマートフォン向けの表示などは作っていません。一覧は `features.md` の2章にあります。

## 動かす

必要なのは **Git** と **Docker** です（Windows では、WSL2 の中で実行してください）。PHP や Composer を手元に入れる必要はありません。

> ⚠️ 80番か3306番のポートを使っている別のアプリがあると、`sail up -d` が `port is already allocated` で失敗します。先に止めてください。

**1. clone する**

```bash
git clone git@github.com:yukari-moriya/teamchat-app.git
cd teamchat-app
```

**2. ライブラリを入れる**

`sail` コマンドもこのライブラリに含まれるので、ここだけは `docker run` で実行します。

```bash
docker run --rm \
    -u "$(id -u):$(id -g)" \
    -v "$(pwd):/var/www/html" \
    -w /var/www/html \
    -e COMPOSER_CACHE_DIR=/tmp/composer_cache \
    laravelsail/php82-composer:latest \
    composer install
```

**3. 環境変数のファイルを作る**

```bash
cp .env.example .env
```

**4. コンテナを起動する**

```bash
./vendor/bin/sail up -d
```

初回はイメージを組み立てるので、時間がかかります。起動したあとも、データベースの準備には少しかかります（30秒ほど）。`./vendor/bin/sail ps` で、`mysql` が `(healthy)` になるのを待ってください。

**5. アプリケーションキーを作る**

```bash
./vendor/bin/sail artisan key:generate
```

**6. 表を作り、初期データを入れる**

```bash
./vendor/bin/sail artisan migrate --seed
```

`SQLSTATE[HY000] [2002] Connection refused` が出たときは、データベースの準備がまだ終わっていません。少し待って、同じコマンドをもう一度実行してください。

<http://localhost> を開いて、ログインの画面が出れば準備完了です。画面の CSS は `public/css/app.css` をそのまま読み込むので、`npm install` やビルドは要りません。

### 止める・やり直す

```bash
./vendor/bin/sail stop      # 止める（データは残る）
./vendor/bin/sail up -d     # もう一度起動する
./vendor/bin/sail down -v   # 止めて、データベースの中身も消す
```

`down -v` のあとは、手順の4と6をもう一度実行してください。

起動したまま初期データだけの状態に戻すには、次のコマンドを使います。**データベースの中身はすべて消えます。**

```bash
./vendor/bin/sail artisan migrate:fresh --seed
```

## ログインする

初期データには、次の3人が入っています。パスワードは、3人とも `password` です（手元で動かして試すためのアカウントです）。

| 表示名 | メールアドレス | 作ったチャンネル | 「採用プロジェクト」（プライベート） |
|:--|:--|:--|:--|
| 佐藤 太郎 | `sato@example.com` | 開発、採用プロジェクト | 作成者（メンバーを管理できる） |
| 鈴木 花子 | `suzuki@example.com` | 全体連絡 | メンバー |
| 高橋 健 | `takahashi@example.com` | 雑談 | メンバーではない |

全体連絡・開発・雑談は公開チャンネルで、誰でも読み書きできます。新しいアカウントは、ログインの画面の「新規登録」から作れます。

## ひととおり触ってみる

初期データだけの状態で、上から順に試してください。

**佐藤 太郎でログインする**

1. チャンネル一覧が開き、サイドバーに「全体連絡」「開発」「雑談」「採用プロジェクト」が並びます
2. 「開発」を開きます。「編集済み」の付いたメッセージと、「このメッセージは削除されました」の行があります
3. 削除されたメッセージの「返信3件」を押すと、右側にスレッドが開きます。削除されたメッセージにも返信できます
4. 投稿欄からメッセージを送ります（このあとの検索の件数が変わらないように、「リリース」は入れないでください）
5. 送った行にマウスを乗せると、返信・編集・削除のアイコンが出ます。編集して保存すると「編集済み」が付きます。削除は、**確認なしで**すぐに実行されます
6. 上部バーの「メッセージを検索」に「リリース」と入れて Enter を押します。「開発」「全体連絡」「採用プロジェクト」の3件が出るので、行を押して、そのメッセージの位置が開くことを確かめます
7. 「ログアウト」します

**高橋 健でログインする（見えないことを確かめる）**

8. サイドバーに「採用プロジェクト」がありません
9. 「リリース」を検索すると、2件になります
10. アドレス欄に <http://localhost/channels/4> （作り直した直後の「採用プロジェクト」の URL）を入れて開くと、404 になります。404 や 403 のエラー画面は、Laravel 標準の英語の表示です
11. 「ログアウト」します

**佐藤 太郎に戻る（作成者の操作を試す）**

12. サイドバーの「チャンネル一覧を見る」を押し、「採用プロジェクト」の行の「メンバー」を開きます。`takahashi@example.com` を追加すると、高橋 健も読めるようになります。「外す」で元に戻せます
13. チャンネル一覧の「チャンネルを作る」で、試しのチャンネルを作ります。そのチャンネルの「削除」を押し、確認の欄にチャンネル名を入れると削除できます

人が1行ずつ合否を付けるための確認手順は、[`docs/design/acceptance.md`](docs/design/acceptance.md) の1章にあります。

## 公開API

社内ポータルなど、別のシステムの**サーバー**から呼ぶための API です。ログインもトークンも要りません。ブラウザの JavaScript から別のオリジンで呼ぶための許可（CORS）は出していません。

| メソッドと URL | 返すもの | 項目（`data` の中の1件） |
|:--|:--|:--|
| `GET /api/channels` | 公開チャンネルのすべて。作成日時の古い順 | `id`、`name`、`description`（無ければ `null`）、`creator_name`、`created_at` |
| `GET /api/channels/{channel}/messages` | 公開チャンネルのメッセージ。新しい順に、1回で最大50件 | `id`、`body`、`author_name`、`created_at`、`is_edited`、`reply_count` |

```bash
curl http://localhost/api/channels
curl http://localhost/api/channels/2/messages   # 2 は、初期データを入れた直後の「開発」
```

1つ目の返事の例です（1件だけ抜き出し、日本語を読める形にしています。実際の返事では、日本語は `\uXXXX` の形になります）。

```json
{
  "data": [
    {
      "id": 1,
      "name": "全体連絡",
      "description": "全員に共有したいこと",
      "creator_name": "鈴木 花子",
      "created_at": "2026-08-03T09:00:00+09:00"
    }
  ]
}
```

- **返さないもの**: プライベートチャンネル（名前も）、削除されたメッセージ、返信の中身、メールアドレス。`reply_count` には、削除された返信も数えます
- **続きを取る**: `meta.next_cursor` の値を `?cursor=` に入れて呼びます（`links.next` に、その URL が入っています）。どちらも、続きが無ければ `null` です
- **呼べる回数**: IP ごとに1分60回まで（2つの API を合わせて数えます）
- **エラー**: 本文は `{"message": "…"}` の形の JSON です

| ステータス | いつ |
|:--|:--|
| 404 | 存在しないチャンネル、プライベートチャンネル（どちらも同じ本文 `{"message": "Not Found"}`）、`/api` の下の無い URL |
| 405 | 書き込みのメソッド（POST など）で呼んだ |
| 429 | 呼べる回数を超えた |
| 500 | サーバー側の想定外の失敗 |

くわしい仕様は [`docs/design/permissions-api.md`](docs/design/permissions-api.md) の3章にあります。

## テストと整形

コンテナを起動した状態で実行します。

```bash
./vendor/bin/sail artisan test                        # すべてのテスト
./vendor/bin/sail artisan test --filter=MessageTest   # クラス名やメソッド名で絞る
./vendor/bin/sail pint                                # コードを整形する（ファイルを書き換える）
./vendor/bin/sail pint --test                         # 書き換えずに確かめる
```

テストは `testing` という別のデータベースを使うので、画面で使っているデータは消えません。

## 中身の地図

```
teamchat-app/
├── app/
│   ├── Http/            コントローラ、入力チェック（Requests）、APIの返す形（Resources）
│   ├── Models/          User・Channel・Message。見られる範囲などの問い合わせの条件もここ
│   ├── Policies/        権限の判定
│   └── （ほか）         ログインまわり（Actions/Fortify）、独自の入力チェック（Rules）など
├── routes/              web.php（画面）、api.php（公開API）
├── resources/views/     画面（Blade）
├── public/css/app.css   画面の CSS
├── database/            マイグレーション、初期データ（seeders）、ファクトリ
├── lang/ja/             入力チェックの文言
├── tests/Feature/       機能のテスト
├── docs/
│   ├── spec.md          仕様書（変えない）
│   ├── design/          設計書（決めごとの正本）
│   └── acceptance-report.md   2026/11/28 の全体の受け入れ報告
├── mockup/              画面の見本。index.html をブラウザで開く
├── CLAUDE.md            開発の決まり（Claude Code 向け。人が読んでも使える）
└── .claude/             Claude Code の場所ごとのルールと作業手順（スキル）
```

### 設計書

| 知りたいこと | ファイル（`docs/design/`） |
|:--|:--|
| 目次と、F-xx・D-xx などの番号の読み方 | [`README.md`](docs/design/README.md) |
| 機能一覧と、作らないもの | [`features.md`](docs/design/features.md) |
| なぜそう決めたか（確認事項・回答・決定） | [`questions.md`](docs/design/questions.md) |
| 画面、画面に出す文言、入力チェック | [`screens.md`](docs/design/screens.md) |
| テーブル定義、初期データ | [`data.md`](docs/design/data.md) |
| 権限、ルーティング、公開API | [`permissions-api.md`](docs/design/permissions-api.md) |
| メッセージの状態の移り変わり、エラーの扱い | [`behavior.md`](docs/design/behavior.md) |
| 受け入れ条件とテスト観点 | [`acceptance.md`](docs/design/acceptance.md) |

### 直すときの決まり

- **コードを直す前に、[`CLAUDE.md`](CLAUDE.md) の「変える前に読む決めごと」で、該当する設計書を開いてください。**メッセージの削除など、Laravel の標準とは違う作りにしている所があります
- 実装と設計書が食い違ったら、先に `docs/design/` を直します。仕様書（`docs/spec.md`）は変えません
- `main` には直接コミットせず、ブランチを切ってプルリクエストで入れます
