# ヘッダーをつけよう
アプリでよくあるヘッダーをつけてみましょう。  
iOS では、このヘッダーを **NavigationBar** と呼びます。

<img src="https://i.gyazo.com/10c9b12c5808329f5d906c8f0b77bbf5.jpg" alt="img" width=300px />

<br>
<br>
<br>

## 実装してみよう
以下のような、テキストがあるだけのページにヘッダーをつけましょう。

```swift
import SwiftUI

struct ContentView: View {
  var body: some View {
     Text("Hello, Header")
  }
}
```

とは言っても簡単で、`NavigationView` で囲んであげるだけです。  
そのあとは、**NavigationView ではなく、その中の要素に対して NavigationBar の設定を書いていきます。**

```swift
import SwiftUI

struct ContentView: View {
  var body: some View {
    NavigationView {
      Text("Hello, Header")　　// 中の要素に対して設定を書いていく
        .navigationBarTitleDisplayMode(.inline)   // ヘッダーの表示設定
        .navigationTitle("タイトル")  // ヘッダーのタイトル 
    }
  }
}
```

これで、以下のようにヘッダーがつきました！簡単ですね。  

<img src="https://i.gyazo.com/4a60d417461bd1428115ca71670f65a1.png" alt="img" width=300px />

<br>
<br>
<br>

## カスタマイズしよう

他にも様々な表示設定があるので、以下を参照してください。

[【SwiftUI】NavigationViewの使い方](https://capibara1969.com/2579/)
