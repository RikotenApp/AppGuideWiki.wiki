# 画面遷移をしよう
画面遷移とは、次のページにいくことです。  
アプリには必須ですね！

<br>

## 遷移前のページを作る

以下の簡単な構成を遷移前のページとしましょう。

````swift
import SwiftUI

struct ContentView: View {
  var body: some View {
    NavigationView {
      Text("1 ページ目だよ")
        .navigationBarTitleDisplayMode(.inline)
        .navigationTitle("ページ１")
    }
  }
}
````

<img src="https://i.gyazo.com/32ec8cb741b8de7bfa026f3d7ac66e59.png" width=200px/>

<br>
<br>

## 遷移先のページを作る

新しいファイルを作って、そこに遷移先のページを作りましょう！

右のファイルエリアを右クリック（Ctrl+左クリック）し、**New File...** を選択しましょう。

<img src="https://i.gyazo.com/dd6d8dda77eec393e3bc9714e78f85bc.png" width=400px/>
<br>
<br>

そのあとは、SwiftUI View を選択しましょう。

<img src="https://i.gyazo.com/a8f87576a50184264ec84a61659b77f7.png" width=550px/>
<br>
<br>

ファイルの名前を決めます。  
`NextView` とかにしておきましょう。

<img src="https://i.gyazo.com/75df0daefa150bc929edd029fb590b2a.png" width=550px/>
<br>
<br>

最後に、2ページ目の中身を作りましょう。
```swift
import SwiftUI

struct NextView: View {
  var body: some View {
    Text("2 ページ目だよ")
      .navigationBarTitleDisplayMode(.inline)
      .navigationTitle("ページ２")
  }
}
```
<img src="https://i.gyazo.com/1cad9a6953ac6f5b7fbdeace6b9f9884.png" width=200px/>
<br>
<br>
<br>

## 画面遷移の設定をしよう

タップした時に画面遷移したい要素を `NavigationLink` で囲んであげます。  
そして、`NavigationLink(destination: 遷移先のView)` とすればOKです！  
以下の例だと、`Text` を囲んでいるので、`Text` を押すと画面遷移するようになります。

```swift
import SwiftUI

struct ContentView: View {
  var body: some View {
    NavigationView {
      NavigationLink(destination: NextView()) {
        Text("1 ページ目だよ")
      }
      .navigationBarTitleDisplayMode(.inline)
      .navigationTitle("ページ１")
    }
  }
}

```

※ `navigationTitle` などの `NavigationView` につけるオプションは `NavigationView` 内の最も外側の要素につけます。  
さっきまで `Text` につけていましたが、それを `NavigationLink` という要素で囲んだため、そちらに移動させます。

<br>

## 画面遷移を試してみよう
さて、画面遷移が設定されたため、テキストの色が押せる感じに変わります。  

<img src="https://i.gyazo.com/eb35e9526b40a032da0ee9d34efda4c9.png" width=200px>

<br>
<br>

しかし、この状態で押してもプレビュー上では画面遷移してくれません。というかそもそも押せません。  
そんな時は、左上の再生ボタンのようなものを押してください。  

<img src="https://i.gyazo.com/5d6d2993235ff5e749eb3bbeb6575fab.png" width=300px>
<br>
<br>

これでプレビュー上で画面遷移が試せるようになりました！

<img src="https://i.gyazo.com/6732040081233747218eacc6defd36cc.gif" width="272"/>

## 次のページに値を渡そう
以下のように、リストを押すと遷移するページを作りました。  

````swift
struct ContentView: View {
  let fruits = ["りんご", "バナナ", "スイカ"]
  
  var body: some View {
    NavigationView {
      List(fruits, id: \.self) { fruit in
        NavigationLink(destination: NextView()) {
          Text(fruit)
        }
      }
      .navigationBarTitleDisplayMode(.inline)
      .navigationTitle("ページ１")
    }
  }
}
````

<img src="https://i.gyazo.com/cbb8781020fc0fd25415c20e0c2fe93a.gif" width=272px>
<br>
<br>

この時、次のページに押した `fruit` を渡して表示させてみましょう。  
以下のように、`NextView` にイニシャライザを追加してあげます。  
ここで `fruit` を受け取るようにしましょう。  
そして、受け取った `fruit` を `Text(fruit)` で表示されるようにします。

````Swift
import SwiftUI

struct NextView: View {
  let fruit: String
  
  init(fruit: String) {
    self.fruit = fruit
  }
  
  var body: some View {
    Text(fruit)
      .navigationBarTitleDisplayMode(.inline)
      .navigationTitle("ページ２")
  }
}
````

ここで、下のコードに以下のようなエラーが出ると思います。

<img src="https://i.gyazo.com/2bc665ea6407c899baeeb52aa0cc02a4.png" width=500px>
<br>
<br>

この部分は、プレビューを描画する用のコードになります。  
イニシャライザを追加したのに、値がありませんというエラーですね。  
適当に以下のように追加してあげましょう。

```swift
struct NextView_Previews: PreviewProvider {
  static var previews: some View {
    NextView(fruit: "いちご")
  }
}
```

さて、それでは `ContentView` に戻りましょう。  
そして `NextView` の引数に `fruit` を入れてあげましょう。

```swift
import SwiftUI

struct ContentView: View {
  let fruits = ["りんご", "バナナ", "スイカ"]
  
  var body: some View {
    NavigationView {
      List(fruits, id: \.self) { fruit in
        NavigationLink(destination: NextView(fruit: fruit)) {
          Text(fruit)
        }
      }
      .navigationBarTitleDisplayMode(.inline)
      .navigationTitle("ページ１")
    }
  }
}
````

完成です！

<img src="https://i.gyazo.com/309232d75be0be2e048cc9b9a59b480d.gif" width=260px>