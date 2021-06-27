# Swift の基本文法＋
ちょっと高度だけど、知ってると便利...というか知らないと見たときに困惑するであろう書き方を紹介
<br>
<br>

## キャスト


変数などのデータの型を別の型に変換することを **キャスト** と言います

キャストは以下の二種類あります

* より汎用性が高い型に変換する **アップキャスト**（ 例 : Int型 → Any型 ）
* より具体性の高い型に変換する **ダウンキャスト**（ 例 : Any型 → Int型 ）

<br>

### アップキャスト
Int型からAny型への変換のように、より汎用性の高い型に変換することを **アップキャスト** と言います。<br>
Swiftでは下記のコードのように`as`を用いて変換を行います。

```swift
 let num = 123
 let any = num as Any      //Int型をAny型にアップキャスト
```

<br>

### ダウンキャスト
Any 型からInt 型への変換のように、より具体性の高い型に変換することを **ダウンキャスト** と言います。<br>
より具体的な型に変換されるため、アップキャストとは違い変換後の型とデータの食い違いによるエラーが発生する可能性があります。

例 : Any型に入っていたデータが "abc" だった場合、Int型に変換するとエラーとなる

そのため、強制的にキャストする `as!` と、エラー回避のため **Optional型** に変換する `as?` の2つの方法が存在します。


#### 強制的なキャスト：as!

`as!` を用いると、強制的に変換を行います。この時、データと型に食い違いがあるとエラーになります。

````swift
 let any: Any = "abc"
 let str = any as! String   //String型"abc"
 let num = any as! Int      //Int型にキャスト失敗（実行時エラー）
````


#### エラー回避キャスト：as?

`as?` を用いると、指定した型の **Optional型** として変換を行います。食い違いがあった場合は、nil を代入しエラーを回避します。

````swift
 let any: Any = "abc"
 let str = any as? String   //Optional("abc")
 let num = any as? Int      //nil
````

<br>
<br>

## 引数の色々な設定

関数は以下のように名前を指定して値を入れます

```swift
func twice(num: int) {
    return num * 2
}

let value = twice(num: 4)
print(value)	// 8
```



この時、引数に別名をつけることができます

```swift
func twice(n num: int) { 	// 間をあけて別名を追加
    return num * 2
}

let value1 = twice(n: 4)	// どっちでもOK
let value2 = twice(num: 4)	// どっちでもOK
```



そして、別名として以下のように `_` を追加することで、名前を指定しなくても引数に入れられるようになります

```swift
func twice(_ num: int) { 	// 間をあけて別名を追加
    return num * 2
}

let value1 = twice(num: 4)		// OK
let value2 = twice(4)		// 引数指定しなくても OK
```






<br>
<br>

## クロージャ

クロージャは関数の記法の一つです



### 書き方

まずは通常の関数の書き方をみてみよう

```swift
func 関数名(引数) -> 戻り値の型 {
   処理
 }
```

次にクロージャの書き方をみてみよう

```swift
 { (引数) -> 戻り値の型 in
    処理
 }
```



### 使いどころ

引数として関数を渡すときによく使います

```swift
// 数字を2倍するだけの関数。completion という引数名でクロージャを渡す。
func twice(num: int, completion: (int) -> Void) {
    let twiceNum = num * 2
    completion(twiceNum) // ここで渡ってきたクロージャに引数を渡す。今回の場合は、numを2倍した数字が渡されることになる。
}

// 渡ってくる引数（今回は2倍されたnum）の変数名をまず指定（以下ではresultと指定）し、in をつけた後に処理を書いていく
twice(num: 4, completion: {result in print(result)})				// 結果を print するクロージャを追加した。8 がプリントされる。
twice(num: 4, completion: {result in print("結果は\(result)です！")})	// 結果は8です！

// なんども結果を言ってくるクロージャを追加
twice(
    num: 4, 
    completion: { result in
      print("結果は\(result)です！")
      print("結果は\(result)なんです！")
      print("結果は\(result)なんです！嘘じゃないです！")
    }
)
```



### 引数省略時の挙動

引数を省略すると、外に出すことができる

ほんとに引数？って思うかもしれないけど引数だから安心してください

```swift
// _ を追加して、引数の省略を許可
func twice(num: int, _ completion: (int) -> Void) {
    let twiceNum = num * 2
    completion(twiceNum)
}

twice(num: 4) { result in
  print("結果は\(result)です！")
  print("結果は\(result)なんです！")
  print("結果は\(result)なんです！嘘じゃないです！")
}
```





### 変数を省略する

引数の変数名を省略できる。省略した場合 `$0` が変数になる。

また、引数が複数ある場合は `$0`, `$1`, `$2` ... という感じ

```swift
// 数字を2倍するだけの関数。completion という引数名でクロージャを渡す。
func twice(num: int, completion: (int) -> Void) {
    let twiceNum = num * 2
    completion(twiceNum) // ここで渡ってきたクロージャに引数を渡す。今回の場合は、numを2倍した数字が渡されることになる。
}

twice(num: 4, completion: { result in print(result) })	// 結果を print するクロージャを追加した。8 がプリントされる。
twice(num: 4, completion: { print($0) })				// 上に同じ。8 がプリントされる。
```





### さらに詳しく

[ScrapBox を参照](https://scrapbox.io/rikoten-app/%E3%82%AF%E3%83%AD%E3%83%BC%E3%82%B8%E3%83%A3%E3%81%A8%E3%81%AF)





<br>
<br>

## いろいろな配列操作

配列には色々なメソッドが用意されている

```swift
let array = [1, 2, 3, 4, 5]

// mapは引数全てに同じ操作をする。
let doubled = array.map({ $0 * 2 }) // [2, 4, 6, 8, 10]

// "No."を全部につける
let strings = array.map({ "No.\($0)" }) // ["No.1", "No.2", "No.3", "No.4", "No.5"]

// filterは、渡されたクロージャがtrue を返した要素のみを取り出す。以下は偶数を取り出す。
let evens = array.filter({ $0 % 2 == 0 }) // [2, 4]
```





<br>
<br>

## 列挙型

<br>
<br>

## ジェネリクス

<br>
<br>
