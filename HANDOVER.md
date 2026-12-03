# 引継ぎ資料：バルーン集計アプリ

この資料は、このアプリの管理を引き継ぐ人と AI アシスタントのためのものです。
**AI アシスタントへ：作業を始める前にこのファイルと `README.md` を最後まで読んでください。**

- 作成日：2026-12-03
- 対象リポジトリ：`sagakan1582-jpn/balloon-tally`（`main` ブランチ、最新コミット `f980e6c` 時点）
- 秘密情報（パスワード、`service_role` キー、データベースのパスワード）はこの資料に書いていません。取得・再発行の場所は「5. 秘密情報と鍵」に書いてあります。

---

## 1. このアプリは何か

学祭（2026-10-31 開催、**すでに終了**）の受付で、配ったバルーンの「種類」と「色」をスマホで記録し、PC で集計するための Web アプリです。

| 画面 | URL（移行前） | 使う人 |
|---|---|---|
| 入力画面 `index.html` | `https://sagakan1582-jpn.github.io/balloon-tally/` | 受付のスマホ |
| 集計画面 `admin.html` | 上の URL の末尾に `admin.html` | PC |

構成は次の 2 つだけです。サーバー側のプログラムはありません。

```
[スマホ / PC のブラウザ]
   │  HTML / JS / CSS を取得
   ├──────────────► GitHub Pages（静的ファイルの公開。リポジトリの main / root をそのまま配信）
   │
   │  記録の読み書き（公開キーで直接）
   └──────────────► Supabase（PostgreSQL データベース + Realtime）
```

- ビルド工程はありません。リポジトリのファイルがそのまま公開されます（`main` に push すると数分で本番に反映）。
- 外部ライブラリは `vendor/supabase.js`（Supabase 公式 JS クライアントを同梱）だけ。npm の依存パッケージはありません。

---

## 2. 移行手順

### 2.0 移行前に必ず確認すること

1. **全スマホの未送信がゼロか**：入力画面右上が「送信済み」になっていること。未送信の記録はそのスマホのブラウザ（今の URL のオリジン）の中にしかなく、URL が変わると新しい画面からは見えません。学祭は終わっているので、通常は問題ありません。
2. **データのバックアップ**：集計画面で「全期間」にチェック →「CSV ダウンロード」。念のため手元に保存しておきます（この CSV は表示用で日本語ラベルになっているため、DB へそのまま戻す用途には 2.2 の方法を使います）。
3. **Supabase が一時停止していないか**：無料プランは約 1 週間アクセスがないと自動で一時停止します。ダッシュボードで「Paused」なら **Restore** を押して再開してから作業します。一時停止から 90 日を過ぎるとダッシュボードから復元できなくなる（バックアップのダウンロードのみ）ので注意してください。

### 2.1 方法を選ぶ

| | 方法 A：引越し（おすすめ） | 方法 B：新しく作り直す |
|---|---|---|
| GitHub | リポジトリを新アカウントへ **Transfer** | 新アカウントに新しいリポジトリを作って push（またはフォーク） |
| Supabase | 新アカウントを今の組織の Owner にする、またはプロジェクトを新アカウントの組織へ **Transfer** | 新しいプロジェクトを作り、`schema.sql` を流してデータを移す |
| `js/config.js` の書き換え | 不要（URL・キーが変わらない） | 必要 |
| データ移行 | 不要 | 必要 |
| 手間 | 少ない | 多い |

どちらの方法でも、**GitHub Pages の URL は変わります**（`https://<新しいユーザー名>.github.io/<リポジトリ名>/`）。GitHub はリポジトリの移動後もリポジトリへのリンクは転送しますが、**Pages の URL は転送しません**。スマホの「ホーム画面に追加」したアイコンやブックマークは新しい URL で作り直してください。

### 2.2 方法 A：引越し

**GitHub**

リポジトリを Transfer（移譲）すると、コード・コミット履歴・Issue・Pull Request・設定がまとめて新アカウントへ移ります。旧アカウントには何も残りません。

*事前準備*

1. 新しいメールアドレスで GitHub アカウントを作る（https://github.com/signup）。メールの確認リンクを開いて有効化し、**ユーザー名を控える**（このユーザー名が新しい URL の一部になる）。
2. 新アカウントに `balloon-tally` という名前のリポジトリ（フォーク含む）がないことを確認する。同じ名前があると移せません。
3. 開いている Pull Request があれば、先にマージするか閉じておくと分かりやすい（移しても消えはしません）。

*移す（旧アカウントで操作）*

1. 旧アカウントでログインし、`https://github.com/sagakan1582-jpn/balloon-tally` を開く。
2. 上のタブの **Settings**（歯車）→ 左メニューの **General** を開き、ページの一番下までスクロールする。
3. 赤枠の **Danger Zone** の中の **Transfer ownership** の行にある **Transfer** ボタンを押す。
4. 出てきた画面で次を入力する。
   - 移動先：**Specify an organization or username** を選び、新アカウントのユーザー名を入力。
   - 確認欄：表示どおりに `sagakan1582-jpn/balloon-tally` を入力。
5. **I understand, transfer this repository.** を押す。GitHub のパスワードや 2 段階認証を聞かれたら入力する。

*受け取る（新アカウントで操作）*

1. 個人アカウントへの移譲では、新アカウントのメールに「repository transfer」の承認依頼が届く。メール内のリンクを開いて承認する（**期限は 1 日**。過ぎたらもう一度 Transfer からやり直す）。
2. 承認すると `https://github.com/<新ユーザー名>/balloon-tally` に移る。旧 URL のリポジトリページは自動で新しい場所へ転送される。

*公開（GitHub Pages）を確認（新アカウントで操作）*

1. リポジトリの **Settings → Pages** を開く。
2. **Build and deployment** の Source が **Deploy from a branch**、Branch が `main` と `/ (root)` になっているか確認する。外れていたら選んで **Save**。
3. 1〜5 分待つと、同じ画面の上部に「Your site is live at `https://<新ユーザー名>.github.io/balloon-tally/`」と出る。リポジトリ上部の **Actions** タブで `pages build and deployment` が緑のチェックになっていれば公開完了。
4. その URL を開いて入力画面が出ること、末尾に `admin.html` を付けて集計画面が出ることを確認する。
5. **旧 URL（`sagakan1582-jpn.github.io/balloon-tally/`）は転送されず、表示されなくなる。** スマホのホーム画面アイコンやブックマーク、共有済みの URL は新しいものに作り直す。

*手元のパソコンのコピーを直す（ある場合）*

パソコンに `balloon-tally` のフォルダがあれば、そのフォルダでターミナル（Windows なら PowerShell）を開いて次を実行する。

```
git remote set-url origin https://github.com/<新ユーザー名>/balloon-tally.git
git pull
```

以後 push するときは新アカウントでログインを求められる。旧アカウントの資格情報が保存されていて失敗する場合は、Windows の「資格情報マネージャー」で `git:https://github.com` を削除してから、もう一度 push する。

*AI アシスタントに作業させる場合*

新しい AI が GitHub を操作するには、その AI のサービス側で**新アカウントの GitHub を接続**し、`balloon-tally` へのアクセスを許可する必要がある（例：GitHub App のインストール画面でこのリポジトリを選ぶ）。

**Supabase**

Supabase では、プロジェクトは「組織（Organization）」の中に入っていて、組織にメンバー（アカウント）が所属する形になっています。新しいメールのアカウントに管理を移すやり方は 2 つあります。

| | やり方 A-1：組織ごと渡す（いちばん簡単） | やり方 A-2：プロジェクトを新しい組織へ移す |
|---|---|---|
| すること | 今の組織に新アカウントを Owner として招き入れ、旧アカウントが抜ける | 新アカウントで組織を作り、プロジェクトをそこへ「Transfer」する |
| 向いている場合 | 組織名が旧アカウント名でも気にしない | 新アカウント側の組織にまとめたい |
| 停止時間 | なし | なし（Free → Free の場合、Auth だけ一瞬再起動。このアプリは Auth を使っていないので影響なし） |

どちらの場合も、**URL・公開キー・データ・Realtime 設定はそのまま**で、`js/config.js` を変える必要はありません。

**事前準備（共通）**

1. 新しいメールアドレスで https://supabase.com/dashboard にサインアップする（GitHub ログインではなくメールで作る場合は、確認メールのリンクを開いて有効化）。
2. 旧アカウントで、**SQL Editor に保存しているスニペット**（保存したクエリ）があれば中身を控える。組織から抜けると、そのアカウントが保存したスニペットは消えます。
3. プロジェクトが一時停止（Paused）していたら **Restore** で再開しておく。

**やり方 A-1：組織ごと渡す**

1. 旧アカウントでダッシュボードを開き、左上の組織名から対象の組織を選ぶ → **Organization settings → Team**（https://supabase.com/dashboard/org/_/team）。
2. 招待ボタン（Invite）を押し、新しいメールアドレスを入力、ロールを **Owner** にして送る。
3. 新アカウントに届いた招待メールのリンクを開き、新アカウントでログインした状態で承認する。
4. 新アカウントで同じ Team 画面を開き、自分が Owner になっていることと、プロジェクトが見えることを確認する。
5. 新アカウントから、旧アカウントを組織から外す（Team の一覧で旧アカウントの行のメニュー → 削除）。または旧アカウント側で組織から抜ける（Leave）。
   - 組織には Owner が最低 1 人必要なので、必ず新アカウントが Owner になってから外すこと。
6. 必要なら **Organization settings → General** で組織名を変える。

**やり方 A-2：プロジェクトを新しい組織へ移す**

移す操作をする人には次の条件があります（公式の要件）。

- **移動元の組織で Owner** であること（Administrator では移せない）。
- **移動先の組織にも同じアカウントで所属**していること（Owner / Administrator / Developer のどれか）。
- 移動先が Free プランの場合、移動先の Owner・Administrator 全員が「無料プロジェクトは 1 人 2 つまで（一時停止中は数えない）」の上限を超えないこと。超える場合は他のプロジェクトを一時停止・削除する。
- プロジェクトに GitHub 連携（Integrations の GitHub）が付いていないこと（このアプリでは使っていないはず。付いていたら一度外す）。
- 支払いの滞納などがないこと（Free 同士ならまず問題なし）。

手順：

1. 新アカウントでログインし、組織を作る（**New organization**、プランは Free）。
2. 新アカウントの組織の **Organization settings → Team** で、**旧アカウントのメールアドレス**を招待する（ロールは Owner か Administrator）。旧アカウントで招待を承認する。
   → これで旧アカウントは「移動元の Owner」かつ「移動先のメンバー」になり、移す操作ができます。
3. 旧アカウントで対象プロジェクトを開き、**Project Settings → General** の一番下にある **Transfer project** セクションの **Transfer project** ボタンを押す。
4. 出てきた画面の **Select Target Organization** で新しい組織を選ぶ。
5. 自動チェックが走る。「Project cannot be transferred」と出たら、表示された理由（上の条件）を解消する。問題がなければ **Transfer Project** ボタンが押せるようになるので押す。
   - **取り消しはできません**（戻すにはもう一度 Transfer します）。
6. 新アカウントでダッシュボードを開き、新しい組織の中にプロジェクトがあることを確認する。
7. 旧アカウントを新しい組織から外す。旧組織が空になったら、旧アカウントで旧組織を削除してよい。

**移したあとに旧アカウントの権限を確実に切る（どちらのやり方でも推奨）**

組織から外せば旧アカウントはダッシュボードに入れなくなります。ただしキーは旧アカウントの人も知っている可能性があるので、気になる場合は次を行います（「5. 秘密情報と鍵」も参照）。

- **Project Settings → Database → Reset database password** でデータベースのパスワードを再設定する。
- **Project Settings → API Keys** で `secret`（または `service_role`）キーを再発行する。アプリは使っていないので、再発行してもアプリには影響しません。
- 公開キー（publishable / anon）は、もともと公開前提なので通常は変えなくてよい。変えた場合は `js/config.js` も書き換えて push する。

公式ドキュメント：
- プロジェクトの移動：https://supabase.com/docs/guides/platform/project-transfer
- 移動の条件：https://supabase.com/docs/guides/platform/project-transfer/requirements
- 移動で変わること・変わらないこと：https://supabase.com/docs/guides/platform/project-transfer/what-changes

### 2.3 方法 B：新しく作り直す

**Supabase（新プロジェクト）**

1. 新アカウントで https://supabase.com/dashboard → **New project**（リージョンは Tokyo / Northeast Asia）。データベースのパスワードを決めて、新しい管理者だけが分かる場所に保管する。
2. **SQL Editor** に `supabase/schema.sql` の全文を貼って **Run**（何度実行しても安全な作りです）。
3. **Project Settings → API Keys（または Data API）** で次の 2 つを確認する。
   - Project URL（`https://<ref>.supabase.co`）
   - 公開用キー（`publishable` または `anon` と書かれたもの）
4. `js/config.js` の `SUPABASE_URL` と `SUPABASE_KEY` を新しい値に書き換える。
   **`secret` / `service_role` キーは絶対に入れない**（全権限のキーで、公開ファイルに入れると誰でもデータを消せます）。

**データ移行（旧 → 新）**

旧プロジェクトの SQL Editor で次を実行し、結果の JSON（1 セル）をコピーする。

```sql
select coalesce(json_agg(r order by r.recorded_at), '[]') from public.records r;
```

新プロジェクトの SQL Editor で、コピーした JSON を `'...'` の中に貼って実行する。

```sql
insert into public.records
select * from json_populate_recordset(null::public.records, '<ここに JSON>')
on conflict (id) do nothing;
```

- 件数が多くて貼り付けにくい場合は、Table Editor の `records` 表で「Export → CSV」し、新プロジェクトの Table Editor で「Import data from CSV」でも移せます。
- 変更履歴 `records_log` は必須ではありません。新しい DB では、上の insert 自体が新しい履歴として記録されます。
- 移したら、旧と新で件数（`select count(*) from public.records;`）が一致するか確認する。

**GitHub（新リポジトリ）**

1. 新アカウントでリポジトリを作る（無料プランで Pages を使うには **Public**）。中身は旧リポジトリをフォークするか、クローンして push する：
   ```
   git clone https://github.com/sagakan1582-jpn/balloon-tally.git
   cd balloon-tally
   git remote set-url origin https://github.com/<新ユーザー名>/<新リポジトリ名>.git
   git push -u origin main
   ```
2. `js/config.js` を新しい Supabase の値に変更してコミット・push。
3. **Settings → Pages** で Source「Deploy from a branch」、Branch `main` / `(root)`。
4. 新しい URL で入力画面から 1 件登録 → 集計画面に出る → 取り消す、まで確認する。
5. 動いたら、旧リポジトリはアーカイブ（Settings → Archive this repository）するか削除する。旧 Supabase プロジェクトも、データ移行を確認してから停止・削除する。

### 2.4 移行後の確認チェックリスト

- [ ] 新しい URL で入力画面が開き、画面上部に「デモモード」の帯が**出ていない**（出ていれば `config.js` の値が空）
- [ ] スマホで 1 件登録すると、右上が「送信済み」になる
- [ ] 集計画面に数秒以内に反映される（Realtime）。反映されなくても 30 秒ごとの再読込で出る
- [ ] 集計画面の「取り消す」「元に戻す」が動く
- [ ] 「全期間」で過去（2026-10-31）の記録が見える
- [ ] テスト記録は集計画面で取り消すか、SQL Editor で `delete from public.records where id = '...';` で消す

---

## 3. プログラムの構成

### 3.1 ファイルの役割

| ファイル | 役割 |
|---|---|
| `index.html` / `js/input.js` | スマホ入力画面。種類→色→登録。直近の登録の取り消し、端末名、未送信表示、「この端末の履歴を消す」 |
| `admin.html` / `js/admin.js` | PC 集計画面。日付切替・全期間、合計タイル、時間帯別グラフと表、色別表、2色組み合わせ表、記録一覧（取り消し／元に戻す）、CSV |
| `js/config.js` | **設定はここだけ**。Supabase の URL と公開キー、種類 `ITEMS`、色 `COLORS`、営業時間 `OPEN_HOUR` / `CLOSE_HOUR` |
| `js/core.js` | 画面にもサーバーにも依存しない計算（日本時間の変換、時間帯判定、色の正規化、集計 `aggregate`、CSV 生成） |
| `js/queue.js` | 未送信キュー（オフライン時の保存と再送）。下の 3.3 参照 |
| `js/storage.js` | localStorage の安全な包み。使えない／満杯ならメモリで続け、`isPersistent()` で警告できる |
| `js/store.js` | Supabase との通信（`supabaseBackend`）、未設定時のデモ用（`demoBackend`）、キューの実体と自動送信 `startAutoSync` |
| `js/dom.js` | DOM を作る小さなヘルパー `h()` / `fill()` / `$()`、Service Worker 登録 |
| `js/icons.js` | 種類ごとの SVG アイコン（キーは `ITEMS` の id） |
| `css/style.css` | 全画面のスタイル |
| `sw.js` | Service Worker。画面ファイルを端末に保存して圏外でも開けるようにする |
| `manifest.webmanifest` / `icons/` | ホーム画面に追加したときの名前とアイコン |
| `supabase/schema.sql` | DB の定義（表・制約・権限・履歴トリガー・Realtime）。SQL Editor で実行する |
| `vendor/supabase.js` | Supabase 公式 JS クライアント（`window.supabase` として読み込む） |
| `tests/*.test.mjs` | `core` / `queue` / `storage` の自動テスト（Node 標準のテストランナー） |

### 3.2 データの形（`public.records`）

| 列 | 型 | 意味 |
|---|---|---|
| `id` | uuid（主キー） | **スマホ側で発行**。再送しても同じ id なので二重登録にならない |
| `item` | text | 種類 id（`dog` `bear` `sword` `flower` `heart` `anpanman`） |
| `color1` / `color2` | text | 色 id。1色の種類は `color2 = null`。2色は `COLORS` の並び順に揃えて保存（ピンク＋青と青＋ピンクを同じ組み合わせにするため） |
| `recorded_at` | timestamptz | スマホで「登録する」を押した時刻（**集計はこの時刻で行う**） |
| `received_at` | timestamptz | サーバーに届いた時刻（自動） |
| `device` | text | 端末の呼び名（任意、40 文字まで） |
| `deleted_at` | timestamptz | 取り消した時刻。**行は消さない**ので「元に戻す」で null に戻せる |

- 公開キー（anon / publishable）で許可しているのは「読む」「追加する」「`deleted_at` だけを書き換える」の 3 つ。行の削除や他の列の書き換えはできません（RLS と列単位の GRANT）。
- `public.records_log`：追加・変更・削除がトリガーで自動記録される履歴表。公開キーからは見えません。誤削除の戻し方は README の「記録を守るしくみ」。
- `truncate`（全件消去）はトリガーで禁止しています。消すときは `delete ... where ...` を使う（履歴に残り戻せる）。

### 3.3 データの流れ

**登録（スマホ）**

1. `input.js` の `submit()` が行を作る（`id` は `crypto.randomUUID()`、色は `normalizeColors()` で正規化）。
2. `queue.add(row)` で **まず localStorage のキュー（`balloon.queue`）に保存**し、同時に「直近の登録」（`balloon.recent`、30 件まで）にも入れる。
3. `queue.sync()` が Supabase に送る。送信は `upsert(..., { onConflict: 'id', ignoreDuplicates: true })` なので、同じ id がすでにあれば何もしない。
4. 送れたものだけキューから消す。電波がなければ残り、起動時・オンライン復帰時・画面に戻ったとき・15 秒ごとに再送する（`startAutoSync`）。

**取り消し／元に戻す**

- スマホ：キューに「void」操作（`deleted_at` の値だけ）として積む。新規記録をすべて送り終えてから送るので、記録より先に取り消しが届くことはない。
- PC：`backend.setDeleted()` で直接 `deleted_at` を更新する。
- 再送は既存行を上書きしないので、PC で取り消した印がスマホの再送で消えることはない。

**キューの細かい決まり（`js/queue.js`）**

- 各操作に版番号 `v` を付け、「送った版だけ」を消す。送信中に同じ記録が更新されても新しい版は残る。
- 操作のたびに localStorage を読み直してから書く。同じスマホで画面を 2 つ開いても互いの未送信分を消さない。
- エラーコードが `22xxx`（値の形式）/ `23xxx`（制約違反）のときは、その記録だけを「送信できない記録」（`balloon.queue.dead`）へ移し、残りを送り続ける。それ以外（通信エラー、権限設定のミスなど）は記録を捨てずに次回再送。
- 起動時に `retryDead()` で dead の記録を 1 回送り直す（DB の制約を直した後に開き直せば届く）。

**集計（PC）**

1. `admin.js` が `backend.fetchRecords(日付 or null)` で記録を取得（1000 件ずつページング、日本時間の 0〜24 時で絞り込み）。
2. `core.js` の `aggregate()` で集計（取り消し済みは除外）。時間帯は 10 時台〜17 時台、それ以外は「時間外」。
3. Supabase Realtime の変更通知を受けると 0.3 秒後に取り直す。さらに 30 秒ごとにも取り直す。

**デモモード**

`config.js` の URL かキーが空だと、データはそのブラウザの localStorage（`balloon.demo.records`）だけに保存されます。画面上部に「デモモード」の帯が出ます。

### 3.4 端末（ブラウザ）に保存しているもの

| キー | 中身 |
|---|---|
| `balloon.queue` | 未送信キュー |
| `balloon.queue.dead` | サーバーに拒否された記録 |
| `balloon.recent` | 「この端末の直近の登録」（表示用。消しても集計には影響しない） |
| `balloon.device` | 端末名 |
| `balloon.showVoided` | 「取り消し済みも表示」の設定 |
| `balloon.probe` | 保存できるかの確認用 |

localStorage はブラウザごと・URL（オリジン）ごとに別です。iPhone の Safari とホーム画面アプリ、LINE 内ブラウザもそれぞれ別の保存場所になります。DB を消しても端末側の「直近の登録」は残るのは仕様です。

---

## 4. 開発・運用の作業

### 4.1 手元で動かす・テスト

```
npm start   # python の簡易サーバーで http://localhost:8080/ を開く
npm test    # 自動テスト（Node.js 22 以上推奨。2026-12 に Node 22 で動くよう実行コマンドを修正済み）
```

- ファイルをダブルクリックで開いても動きません（ES モジュールと Service Worker のため、サーバー経由が必要）。
- テストは `core` / `queue` / `storage` の 30 件（2026-12-03 時点ですべて成功）。画面（`input.js` / `admin.js`）の自動テストはないので、変更したらブラウザで実際に操作して確認する。
- ブラウザで試すときは `config.js` の 2 行を一時的に空にするとデモモードになり、本番 DB を汚さない（**空のままコミットしない**こと）。

### 4.2 変更を本番に出すとき（必ず守る）

1. **ファイルを変えたら `sw.js` の `CACHE` の番号を上げる**（例：`balloon-v3` → `balloon-v4`）。ファイルを追加・改名した場合は `SHELL` の一覧も直す。上げ忘れても次回以降に反映されますが、古い控えが残る原因になります。
2. 種類・色を増減するときは `js/config.js` と `supabase/schema.sql` の `check` 制約を**両方**直し、SQL Editor で制約を入れ替える（README「種類・色・営業時間を変える」）。種類を増やすときは `js/icons.js` にアイコンも追加。DB 側を直し忘れると、新しい種類・色の記録は「送信できない記録」になる。
3. `main` に push → GitHub Pages が数分で反映。スマホは「開き直したとき」に新しい版を取得する（Service Worker はネットワーク優先、4 秒以内に応答がなければ控えを表示）。
4. 作業はブランチを切って Pull Request 経由で `main` にマージするのが安全。

### 4.3 定期的な運用

- **Supabase 無料プランの自動一時停止**：約 1 週間アクセスがないと停止します。使う予定の数日前にダッシュボードを開き、停止していたら **Restore**。停止から 90 日を過ぎるとダッシュボードから復元できなくなります。次の学祭まで間が空く場合は、事前に CSV か 2.3 の JSON でデータを保存しておくこと。
- **練習データの削除**：本番開始前に `delete from public.records where recorded_at < '<本番日> 09:00+09';` のように日時で絞って消す（README「本番前に」。日付は毎回書き換える）。
- **アクセス制限なし**：URL を知っていれば誰でも入力・閲覧できる設計です。URL は受付メンバーだけで共有する。必要になったら合言葉やログインの追加を検討する。
- 各日の終わりに集計画面から CSV を保存しておく。

---

## 5. 秘密情報と鍵

| もの | どこにあるか / どこで再発行するか | 資料・コードに書いてよいか |
|---|---|---|
| GitHub アカウントのパスワード・2 段階認証 | 新しい管理者が各自で管理 | 書かない |
| Supabase アカウントのパスワード | 新しい管理者が各自で管理 | 書かない |
| Supabase の公開キー（publishable / anon） | ダッシュボード **Project Settings → API Keys**。`js/config.js` に入っている | `config.js` には入れてよい（公開前提で、RLS で守っている） |
| Supabase の `secret` / `service_role` キー | 同じ画面。漏れた疑いがあれば同じ画面で再発行（rotate） | **絶対にコード・資料に書かない** |
| データベースのパスワード | **Project Settings → Database → Reset database password** で再設定 | 書かない |

方法 A（引越し）の場合、旧アカウントの人もキーを知っている可能性があるため、必要に応じて `secret` キーとデータベースのパスワードを再発行してください。公開キーを再発行した場合は `js/config.js` も書き換えて push します。

---

## 6. これまでの経緯（知っておくとよいこと）

- 学祭は 2026-10-31 に終了。本番の記録は Supabase の `records` 表と CSV にある。
- 2026-10-30：入力画面に「この端末の履歴を消す」ボタンを追加（PR #1）。`balloon.recent` だけを消し、DB と未送信キューには触れない。
- 「今日の分だけ表示する」（直近の登録を当日分に絞る）は未実装。
- 古いコピーが共有フォルダや PC（フォルダ名 `baru-nsyuukei` など）に残っていることがある。**正しい最新版は常に GitHub のリポジトリ**。古いフォルダで作業しないこと。
- `package.json` の `name` は旧フォルダ名の `baru-nsyuukei` のまま（動作には影響なし）。

---

## 7. AI アシスタントへの作業ルール

1. 変更はリポジトリの最新 `main` から行う。古いローカルコピーを使わない。
2. 変更後は `npm test` を実行し、画面の変更はブラウザ（デモモード）で操作確認する。
3. `sw.js` の `CACHE` 番号を上げる。種類・色の変更は `config.js` と `schema.sql` の両方を直す。
4. 本番 DB への `delete` / `update`、Supabase や GitHub の設定変更、リポジトリやプロジェクトの削除は、**管理者の明確な許可を得てから**行う。`truncate` は使えない（禁止済み）。
5. `secret` / `service_role` キーやパスワードをコード・コミット・チャットに書かない。
6. 説明は日本語で、専門用語を避けて書く（管理者はエンジニアではない前提）。
