# のこり時間タイマー（PWA）

出勤時刻と実働時間を入力すると、退勤予定時刻と残り時間を自動計算するシンプルなツールです。
ホーム画面に追加すると、アプリのように起動できます。

## 中身
- `index.html` … アプリ本体
- `manifest.json` … ホーム画面追加のための設定ファイル
- `service-worker.js` … オフラインでも開けるようにするための仕組み
- `icon-192.png` / `icon-512.png` / `apple-touch-icon.png` … アイコン

## 公開方法（GitHub Pagesが一番簡単・無料）

PWAはホーム画面に追加できるようにするために、httpsで公開されている必要があります（自分のPC上のファイルを直接開くだけだと動きません）。

1. GitHubのアカウントを作る（すでに持っていればスキップ）
2. 新しいリポジトリを作成する（例: `shift-timer`）
3. この5つのファイル（index.html, manifest.json, service-worker.js, icon-192.png, icon-512.png, apple-touch-icon.png）をそのリポジトリにアップロードする
4. リポジトリの Settings → Pages を開き、「Deploy from a branch」→ ブランチを `main`、フォルダを `/(root)` に設定して保存
5. 数分待つと `https://ユーザー名.github.io/shift-timer/` のようなURLが発行される
6. そのURLをiPhoneのSafari（またはAndroidのChrome）で開く
7. 共有ボタン →「ホーム画面に追加」

これで、ホーム画面のアイコンから直接開けるようになります。

## 今後の拡張アイデア
- 休憩時間を差し引く機能
- 複数の勤務パターン（早番・遅番など）を保存して切り替え
- 本物のホーム画面ウィジェット化（ここはネイティブ開発が必要）
