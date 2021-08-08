# 基本的なUIの組み方

SwiftUI で UI を作っていきましょう

<br>

## 基本的な話

基本的に、今 `Text("Hello, World!")` と書いてあるところに UI を書いていけば UI が完成します

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        Text("Hello, swiftUI!")
        	.padding()
    }
}

struct ContentView_Previews: PreviewProvider {
    static var previews: some View {
        ContentView()
    }
}
```


<br>


## .padding ってなに？

`.padding()` というのが `Text` にくっついていますね？  
これはテキストに対して余白を作ります。

````swift
Text("Hello, swiftUI!")
	.padding()
````

エディタ上で、`Text("Hello, World!")` のどこかをクリックしてみてください。  
すると以下のように青枠が表示されると思います。（表示されない場合はプレビューエリアの上の Resume を押しましょう）

<img src="https://i.gyazo.com/fa68758141793f9464d144d2025e76ca.png" alt="img" style="zoom:200%;" />

では、この `.padding()` を消してみてください。すると、以下のように余白が消えるはずです。

<img src="https://i.gyazo.com/51185510a79ca31860bd0b96185154f1.png" alt="img" style="zoom:200%;" />

さらに、`.padding(50)` というように数字を指定してみましょう。これにより、余白が 50 の範囲で取られます。

<img src="https://i.gyazo.com/096cb7dc3656167074ba6c79c2a647cc.png" alt="img" style="zoom:200%;" />

これは、テキスト以外でもボタンやリストなどなど、なんにでも付けることが出来る物になります。  
SwiftUI では、このように UI を宣言した後にピリオドでオプションを追加していくことで、UI をカスタマイズできるわけです。  
もちろん padding 以外にもいろいろあります。それはおいおい触れていきましょう。


<br>


## テキストを並べよう

さて、現状はテキストが1つしかないので、並べてみましょう。  
縦に並べる場合は以下のように `VStack` で囲みます。

````swift
VStack {
    Text("Hello, swiftUI!")
    	.padding()
    Text("Hello, text2!")
    	.padding()
}
````



以下のように並びました！

<img src="https://i.gyazo.com/5f65686cf77bc0b13d761eb7c09ff55b.png" alt="img" style="zoom:200%;" />

padding をいじったり、Text をさらに増やしたりしてみましょう。挙動が確認できると思います。  
また、横方向には `HStack` で並べられます。試してみましょう。


<br>


## 他にも UI のパーツや使い方を知りたい！

[カピ通信](https://capibara1969.com/swiftui/)  
↑ このサイトが神過ぎるので、これ見とけば何とかなります。  
ただ内容が多いので、いくつかピックアップしていきます  
とりあえず、以下の順で見ていってください

* [【SwiftUI】Textの使い方](https://capibara1969.com/1562/)
* [【SwiftUI】Buttonの使い方](https://capibara1969.com/1884/)
* [【SwiftUI】画像（Image）の使い方](https://capibara1969.com/1861/)
* [【SwiftUI】ForEachの使い方（1/2）](https://capibara1969.com/1634/)
  * 2/2 はまだ見なくていいです。
* [【SwiftUI】Listの使い方](https://capibara1969.com/2266/)
* [【SwiftUI】ScrollViewの使い方](https://capibara1969.com/2664/)