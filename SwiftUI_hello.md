# SwiftUI を使ってみる

1. Xcode を起動し、**Create a new Xcode project** を押そう
<img src="https://i.gyazo.com/66104c554ecec9e5acc1da2d0b2701e1.png" alt="img" width=600px />


<br>
<br>
<br>


2. **App** を選択しよう

<img src="https://i.gyazo.com/d470fb576cf54187819a16dbe2699579.png" alt="img" width=600px />


<br>
<br>
<br>



3. アプリの設定

**Product Name** はわかりやすい名前を付け、**Team** は自分の Apple ID を選ぼう。

**Organization Identifier** は `com.rikoten` でよい。（ここはアプリを世に出すときにかぶらないようにするやつだから、テストだけなら適当で良い）

そして、**Interface** は `SwiftUI` を選択しよう。

<img src="https://i.gyazo.com/b07c29caaa31c975f9124fd6e1e817c2.png" alt="img" width=600px />


<br>

Next を押すと保存先を決める画面が出る。

**create Git repository on my Mac のチェックを外そう。**

<img src="https://i.gyazo.com/bcc39c3f1f29262e1770290e8dd059d2.png" alt="img" width=600px />


<br>
<br>
<br>



4. 画面の見方

<img src="https://i.gyazo.com/50f2e637309056d97ebb03b5cbbc31dc.png" alt="img"/>



<br>
<br>
<br>


5. Hello, World!

さて、それでは **Hello, World!** でアプリプログラマーとしての産声をあげましょう。

左から ContentView.swfit を開いてください。すると以下のようなコードが表示されるでしょう。

````swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        Text("Hello, World!")
        	.padding()
    }
}

struct ContentView_Previews: PreviewProvider {
    static var previews: some View {
        ContentView()
    }
}
````

もうすでに、Hello, World! されていますね...なんか適当に書き変えちゃいましょう。

書き変えたらプレビューの Resume を押してください。

すると以下のようにプレビューが表示され、書き換わったテキストが表示されているでしょう。

<img src="https://i.gyazo.com/67f3e1d8384917c712e4394f0bb1a16c.png" alt="img"/>


<br>
<br>
<br>


6. エミュレータで動かしてみよう

エミュレータとは、PC上で動く仮想 iPhone 的なものです。  
これを使うことで、実際のスマホでの動作を確認できます。  

OS は左上から色々選べるので、好きなものを選択しましょう。最近は iPhone 11 あたりがちょうどいいと思われます。  
そして、⌘ + R を押すとエミュレータが起動し、アプリが開きます。しばらく時間がかかるので待ちましょう。  
（アプリが開いてもしばらくの間真っ白だと思いますが、待てば表示されます。）   

<img src="https://i.gyazo.com/5b91dfcfbb62c766190a838ce613d314.png" alt="img" width=600px />