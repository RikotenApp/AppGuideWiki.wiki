# インシデントレポート
今まで起きたインシデント（＝問題）をここに掲載する。  
一度は目を通しておいた方がいい。

<details>
<summary>68期（ver4）</summary>
まだ起きてない
</details>

<details>
<summary>67期（ver3）</summary>

# UserDefaults のキーが被った

## 環境
* OS: iOS

## 概要
お気に入り保存用の UserDefaults のキーが被ったせいで、去年のデータが表示されてしまうバグが起きた。

## 原因
UserDefaults の管理方法が甘い。  

## 対応
諦観。

## 対策
理工展の代替わりシステム的に引継ぎは必須だが、アプリ班は引継ぎが多すぎて対応できない。  
なので、ルートディレクトリ配下に `UserDefaults.swift` といったそれを管理するファイルを作成する。  
そして、ここに定数として置いておき、代が変った時は `generation` を変えればよいとする。  

```swift
// 年ごとに変える
private let generation = "68th"

// UserDefaults
// 共通で使えるもの
public let LANGUAGE_SETTING = "language_setting"

// 年で変わるもの
public let PROJECT_FAV = generation + "project_fav"
public let COLLAB_MENJI_STAMP = generation + "collab_menji_stamp"
public let COLLAB_MENJI_COUPON = generation + "collab_menji_coupon"
```

<br>
<br>
<br>
</details>

<details>
<summary>66期（ver2）</summary>

# Xcode のバグでビルドしたアプリにバグが発生

## 環境
* OS: iOS
* Xcode: v11.2

## 概要
[この記事を参照](https://qiita.com/katafuchix/items/92c58eceac17a0977e22)  
テキストフィールドを表示するとクラッシュするという、とんでもないバグが起きているバージョンの Xcode でビルドした。  
ゆえにクラッシュが起きた。

## 原因
Xcode のバージョンを上げたこと。

## 対応
Xcode のバージョンを下げてビルドした。

## 対策
iOS チーフから許可が出たときのみ Xcode をアプデするようにする。  
チーフは最新バージョンが出てたら、様子を見ながら慎重に進めること。  
秋はよく Xcode の大型アプデが来るのでそのアプデはしなくてはならない。（iOS 新バージョンの対応とかだから）

<br>
<br>
<br>
</details>


<details>
<summary>65期（ver1）</summary>

# Google Play Store のアップデートキーを無くした？

## 環境
* OS: Android

## 概要
Google Play Store のアップデートキーを無くしたらしい。  
これが無いとアップデートできない。

## 原因
不明。

## 対応
不明。

## 対策
口癖のように後輩にこのことを言っていた。

## 補遺
インシデントレポートが無い時代なので先輩の話をもとに書いた。  
よほど問題だったのか、本当に口癖のように言っていたので...


<br>
<br>
<br>
</details>