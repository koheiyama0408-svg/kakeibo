# 家族カレンダー（家計簿と同じFirebaseで動く版）

家計簿アプリと同じ Firebase・同じログインで動きます。Firebase側の設定は不要です。

## 置き方
1. GitHubの kakeibo リポジトリを開く
2. 「Add file」→「Upload files」で、この calendar フォルダごとアップロード
   （index.html / manifest.webmanifest / sw.js / icons フォルダ）
   → リポジトリの中が kakeibo/calendar/index.html になればOK
3. 「Commit changes」

数分後、次のURLで開けます：
https://koheiyama0408-svg.github.io/kakeibo/calendar/

## スマホに入れる
1. iPhoneのSafariで上のURLを開く
2. 共有ボタン →「ホーム画面に追加」
3. 家計簿と同じメールアドレス・パスワードでログイン
4. 奥さんのスマホでも同じようにする

## データ
予定は Firebase の cal_events に保存されます（家計簿のデータとは別の場所）。
家計簿のルールで「登録した2人だけ読み書きできる」設定になっているので、カレンダーも2人だけが見られます。
