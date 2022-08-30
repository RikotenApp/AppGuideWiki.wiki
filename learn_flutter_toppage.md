# 下に色々書いたけど、この本をChapter 20まで読む方が良いかもしれない。

[https://zenn.dev/kazutxt/books/flutter_practice_introduction](https://zenn.dev/kazutxt/books/flutter_practice_introduction)

# flutterを学ぼう

以下の流れて学んでいきましょう。
インストールの流れだけこのページに記載しておきます。

※dartの教材は [ここ](./learn_dart_toppage)

1. 前準備編　インストールして最初のアプリを作る
2. [画面の作り方](./learn_flutter_layout)
3. StatefulWidgetを使った状態管理 (まだ書いてない)
4. useStateを使った状態管理 (まだ書いてない)
5. providerとかを使った状態管理 (まだ書いてない)
6. todoアプリを作ってみる (まだ書いてない)

## インストールする

基本は公式の言う通りに進めれば大丈夫です。日本語の記事もたくさんありますので、貼っておきます。

### 公式ページ： [https://docs.flutter.dev/get-started/install]()

### Windows向けflutterインストール 日本語解説 [https://blog.css-net.co.jp/entry/2022/05/30/133942]()

### mac向けflutterインストール 日本語解説 [https://www.4qualia.co.jp/technology/solution_business/20220506140446.html]()

公式ページに従って進めていくと、Visual Studioを入れさせられる場合がありますが、スマホアプリを作る用途であれば全く必要ありませんので、注意してください。かなり容量を取られるので厳しいです。

また、macユーザの人は、Android上でアプリがどう動くかを確認したいとかでなければAndroidStudioを入れる必要はありません。
windowsユーザの人はAndroidStudioは必須ですので入れるようにしましょう。

※Visual StudioとVisual Studio Codeは別のエディタです。VScodeは入れて差し支えないです。

## 最初のアプリを作る

flutterでは、まず1つのアプリを作るのに必要なファイルが全部入っているフォルダをコマンドで生成して、それを改造することで自分の作りたいアプリを作るというような方法で開発を進めます。
必要なファイルが全部入っているフォルダのことをプロジェクトフォルダとか言ったりします。

flutterは親切なので、最初にプロジェクトフォルダを生成すると、すでに動く状態のアプリのデータが生成されるようになっています。
今回の目標は、プロジェクトフォルダを生成すると自動で完成するアプリを起動するところまでもっていくという感じです。

↓を参考にすると、起動する事ができると思います。

[https://zenn.dev/flutteruniv/books/flutter-textbook/viewer/hello-wold]()

> **Warning**
> この本を先に進めていくと購入を促されますが、全然買う必要はないです。

ここまで終わったら、次は「画面の作り方」に進んでいきましょう。