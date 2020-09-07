## iOSアプリのテスト方法

[TestFlight](https://apps.apple.com/jp/app/testflight/id899247664)という、Appleがリリースしているβテスト用のアプリを使います。

### 開発者側
1. App Store Connectに作ったアプリをアップロードする。(App Store Connectへのアプリのアップロード方法は下記参考サイトを参照)  
2. 「テスト情報」で情報を入力する。  
3. テスト参加者のメールアドレスを集め、招待リンクを添付したメールを送信する

### テストする側
1. メールアドレスを開発者に伝える。
2. AppStoreで[TestFlight](https://apps.apple.com/jp/app/testflight/id899247664)を端末にダウンロードする。
3. 送られてきたメールの招待リンク(「View in TestFlight」ボタン)を押す。
4. TestFlightが自動で開くので、テストするアプリをインストールする
5. 実際にアプリを使ってみて、バグを発見したら「ベータフィードバックを送信」から文章と(必要であれば)スクショを送信して報告する

### 参考サイト  
TESTFLIGHTの使い方について:～IOS BETA TESTING～  
https://onetech.jp/blog/testflight%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6%EF%BD%9Eios-beta-testing%EF%BD%9E-6064  
(内部テスターと外部テスターの2種類がありますが、上の説明のようにメールアドレスで簡単にテスターを募集できるのは外部テスターの方です。)