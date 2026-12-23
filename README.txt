【シンプルパチ簿 PWA版 (v1.0.0) セットアップ＆更新ガイド】

■ 同梱ファイル（4点＋この説明書）
- index.html     : アプリ本体
- manifest.json  : Androidホーム画面追加用の設定ファイル
- sw.js          : オフライン起動・自動更新用のプログラム
- icon-192.png   : アプリアイコン(小)
- icon-512.png   : アプリアイコン(大)

■ 設置方法（おすすめ：GitHub Pages / 無料・永続）
1. GitHubで新しいリポジトリ（例：simple-pachibo）を作成（Public）
2. 解凍した4ファイル（index.html, manifest.json, sw.js, icon-192.png, icon-512.png）をアップロード
   ※ZIPのままではなく、中身をそのままルート直下に置いてください
3. Settings → Pages → Branch を「main」・フォルダを「/(root)」にして Save
4. 1〜2分後に発行される URL（https://ユーザー名.github.io/simple-pachibo/）を
   AndroidのChrome（またはBrave）で開く
5. ブラウザ右上のメニュー →「アプリをインストール」（または「ホーム画面に追加」）をタップ

■ アプリを更新したいとき
1. チャットで修正・機能追加を依頼し、新しいZIPを受け取る
2. 念のためアプリ内の「設定」→「JSON保存」でバックアップを取っておく
3. GitHub（またはNetlify）のファイルを新しいファイルで上書きアップロードする
4. オンライン状態でスマホのアプリを開き直すと自動で最新版が反映されます
   ※同じURLのまま更新すれば、スマホ内の収支データは消えずに引き継がれます
