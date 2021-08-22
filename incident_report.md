# インシデントレポート
今まで起きたインシデント（＝問題）をここに掲載する。  
一度は目を通しておいた方がいい。

<details>
<summary>68期（ver3）</summary>
aaaa

awdawd
</details>

<details>
<summary>67期（ver2）</summary>

## UserDefaults のキーが被った
### 環境
* OS: iOS

### 何が起きたか
お気に入り保存用の UserDefaults のキーが被ったせいで、去年のデータが表示されてしまうバグが起きた。

### なぜ起きたか
UserDefaults の管理方法が甘い。  

### どうしたか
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

</details>

<details>
<summary>66期（ver1）</summary>
aaaa
</details>