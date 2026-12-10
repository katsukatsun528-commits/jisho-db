# マイ辞書DB

大分類・小分類・備考・詳細・写真を登録できる、iPhone向けの辞書型データベース（PWA）。

## 公開手順（GitHub Pages）
1. GitHubで新しいリポジトリを作成（例：`jisho-db`）
2. このフォルダー内のファイルをすべてリポジトリ直下へアップロード
   (index.html / manifest.json / sw.js / icon-180.png / icon-192.png / icon-512.png)
3. Settings → Pages → Branch を `main` / `(root)` にして Save
4. 数分後、`https://<ユーザー名>.github.io/jisho-db/` が開く
5. iPhoneのSafariで開き、共有ボタン → 「ホーム画面に追加」

## バックアップ
- 完全バックアップ(.json)：写真つき。共有画面から「“ファイル”に保存」でiCloud Driveへ
- Excel(.xlsx)：全件シート＋大分類ごとのシート（累積）
- 設定タブで保存先フォルダー名のメモと、バックアップを促す間隔を設定

## 更新したとき
sw.js の `const C="jisho-v1.4"` のバージョンも変えると、確実に新しい版へ切り替わります。
