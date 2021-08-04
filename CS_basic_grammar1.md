## 基本文法1
アプリを作り始める前に、まずは一緒にC#の基本文法を学んでいきましょう！！  
各項目ごとに練習問題も用意しています。実際に手を動かしながら覚えていきましょう。

## 目次
* [Debug.Log()](#print)
* [コメントの挿入](#comment)
* [四則演算・あまりの計算](#ope1)
* [文字列の結合](#ope2)
* [数値と文字列の違い](#ope3)
* [変数](#var)
* [変数の型](#type)
* [配列](#array)
 



### <a name="print"> Debug.Log() </a>
Debug.Log()という命令を用いると、実行結果をConsoleウィンドウに出力(画面に表示)することができます。様々な命令を用いることでプログラムを組むことができます。

まずは、以下のコードでHello World!という文字列を出力してみよう。(復習)  
~~~csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Sample : MonoBehaviour
{
    // Start is called before the first frame update
    void Start()
    {
        // プログラム1-1
        Debug.Log("Hello World!");
    }

    // Update is called once per frame
    void Update()
    {
        
    }
}
~~~

ここからより詳しい解説をします。

~~~csharp
Debug.Log("Hello World!");
~~~

先程出力した「Hello World!」は**文字列**と呼ばれます。文字列は""(ダブルクォーテーション)で囲まなければエラーとなります。また、C#では文末に;(セミコロン)を付ける必要があります。

それでは以下の練習問題を解いてみましょう！




練習問題1-1. 上のプログラム1-1を書き換えて、Hello Rikoten!と出力してみよう。
  

これ以降のプログラムで特に指示がない場合はStart()の{}の中にコードを書くようにしてください。



### <a name="comment"> コメントの挿入　</a>
プログラム中に`//`や`/*　　*/`を書くと、その行は「**コメント**」になりプログラムとして認識されなくなる。これを「**コメントアウト**」という。  
１行だけのコメントは`//`を左に書き、複数行のコメントは`/*　　*/`で囲む。  
コメントを書くと、思考が整理されたり、自分で書いたコードの意味を後で思い出す際に役立つ。  
さらにチーム開発では、書いたプログラムの意味や意図を他のメンバーに伝えるためにも重要なので、コメントはなるべく書くようにしよう。
~~~csharp
// プログラム1-2
// 一行のコメント
/* 複数行のコメント
   複数行のコメント
   複数行のコメント */
~~~


練習問題1-2. 好きな文章を書いてコメントアウトしてみよう。  
練習問題1-3. プログラム1-1のDebug.Log()をコメントアウトしてみよう。次に、プログラムを実行しても文字列が出力されないことを確認しよう。    

### <a name="ope1"> 四則演算・あまりの計算 </a>
以下の**演算子**を用いると、プログラム上で計算をすることができる。
| 演算子 | 意味 |
|:----:|:----:|
| + | 足し算 |
| - | 引き算 |
| * | 掛け算 |
| / | 割り算 |
| % | 割り算のあまり |

実際に以下のコードを実行してみよう

~~~csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Sample : MonoBehaviour
{
    // Start is called before the first frame update
    void Start()
    {
        Debug.Log(10+2);//12が出力される
        Debug.Log(10-2);//8が出力される
        Debug.Log(10*2);//20が出力される
        Debug.Log(10/2);//5が出力される
        Debug.Log(10%3);//「10÷3 = 3あまり1」なので、あまりの1が出力される

    }

    // Update is called once per frame
    void Update()
    {
        
    }
}
~~~
### <a name="ope2"> 文字列の結合 </a>
`""`で囲まれた値を**文字列**という。+演算子で文字列の結合が可能。
~~~csharp
// プログラム1-4
Debug.Log("Hello " + "World!");  //Hello World!と出力される
~~~

### <a name="ope3"> 数値と文字列の違い</a>
　数値と文字列は異なります。例えば、10と"10"では前者は数値、後者は文字列として扱われます。以下のプログラムをStart()の中に書いて実行結果を確認しましょう。
~~~csharp
Debug.Log(10+2);  //12と出力される
Debug.Log("10+2");  //10+2と出力される
~~~


練習問題1-4. 「2020を17で割ったあまり」と 3*7*7*11*13*37の計算結果をそれぞれ出力しよう。  
練習問題1-5. 2つの文字列"矢口"と"くん"を+演算子で結合し、出力しよう。  
練習問題1-6. 以下のコードの実行結果はどうなるか予測してみましょう。また実際に実行してみるとどうなるか確認しましょう。
~~~csharp
Debug.Log(4+3);
Debug.Log("4"+"3"); 
Debug.Log("4+3");
~~~
 


### <a name="var"> 変数 </a>
今まで数値や文字列と呼んできた値の種類は**データ型**と呼ばれます。まずは、**int型**と**string型**を覚えましょう！

| データ型 | 意味 | 具体例 |
|:----:|:----:|:----:|
| int型 | 整数(英語でinteger) | 5 |
| string型 | 文字列 | "矢口くん" |

**変数**を定義するということは以下の図のように、箱を用意するイメージだと考えてください。それぞれの箱には変数名(例えばnumber,nameなど)がついていて、その箱の中に値(例えば5,"矢口くん"など)が入っているイメージです。これらの値を書き換えたり、取り出したりしてプログラムを書いていきます。

<img width="424" alt="02_01_型" src="https://user-images.githubusercontent.com/51013828/128142994-8094ede2-3163-41dd-aea6-10ddc5404ff7.png">

ここからは実際のコードで解説します。まず、変数を定義します。これは箱を用意するイメージでした。以下のように「データ型 変数名」と書きます。

~~~csharp
int number;
~~~

~~~csharp
string name;
~~~
続いて値を代入します。これは箱の中に値を入れるイメージです。「変数名 = 値」とすることで値を代入できます。ここで注意することはプログラミングの「=」は数学の「=」とは異なるということです。プログラミングの「=」は等しいという意味ではなく、値を代入するという意味になります。
~~~csharp
int number;
number = 5;
~~~

~~~csharp
string name;
name = "矢口くん";
~~~

ではこの値を出力しましょう。変数をDebug.Log();に入れることで中に入っている値を出力することができます。

~~~csharp
int number;
number = 5;
Debug.Log(number);//5が出力される
~~~

~~~csharp
string name;
name = "矢口くん";
Debug.Log(name);//矢口くんが出力される
~~~

練習問題1-6. int型で変数ageを宣言し、自分の年齢を代入し、出力させよう。また、string型で変数nameを宣言し、自分の名前を代入し、出力させよう。


### <a name="var2"> 変数の続き </a>
変数は宣言と同時に値を代入することができます。(変数の初期化)

~~~csharp
int number = 5;
string neme = "矢口くん"
~~~

また以下のように変数同士でも計算や結合ができます。

~~~csharp
int number = 5;
Debug.Log(number + 3);//8が出力される

int number2 = 9;
Debug.Log(number + number2);//14が出力される
~~~


~~~csharp
string feeling = "大好き!";
Debug.Log("C#" + feeling);//C#大好き!が出力される
string name = "矢口くん";
Debug.Log(name + feeling);//矢口くん大好き!が出力される
~~~

また、変数は中に入っている値を上書きすることができます。  

<img width="373" alt="02_02_上書き" src="https://user-images.githubusercontent.com/51013828/128150384-196452a5-1439-4c80-8fab-b14b058249b7.png">

~~~csharp
string feeling = "大好き!";
Debug.Log(feeling);//大好き!が出力される

feeling = "ふつう";//上書きする。一度宣言しているのでstring feelingとしないでfeelingのみを書く。
Debug.Log(feeling);//ふつうが出力される
~~~




**変数**を定義すると、同じ値を何回も記述せずに済む。  
変数は、基本的に`変数の型 変数名= 値`のように定義する。変数の型については[後述の項目](#type)を参照。
~~~Swift
// プログラム1-5
var str: String = "Hello, "
var a: Int = 3
var b: Double = 1.234
print(str + "world!")
print(str + "swift!")
~~~
以下のように、型を省略して定義することもできる。（Swiftの型推論機能を利用）  
しかし、その分コンパイル速度が遅くなるデメリットもある。
~~~Swift
// プログラム1-6
var c = "Good morning!"
~~~
「変数」とは、後から値を変えられる数であり、後述の「定数」との違いに注意。
~~~Swift
// プログラム1-7
var a: Int = 3
a = 10   //値を変更してもエラーが起きない。
~~~
練習問題1-6. Int型変数yearを定義し、値として2019を代入しよう。その後、値を2020に変更しよう。   
練習問題1-7. String型変数projectを定義し、値として"Science cafe"を代入しよう。その後、値を"ワセリコセミナー"に変更しよう。   


### <a name="type"> 変数(定数)の型 </a>
変数や定数には**型**があり、代入するデータによって決まった型を用いる必要がある(下表参照)。
| 型 | データ | 例 | 
|:----:|:----:|:----:|
| Int | 整数 | 10, 9999 |
| Float | 単精度浮動小数点 | 2.5, 3.14 |
| Double | 倍精度浮動小数点 | 2.5, 3.14 |
| String |  文字列  | "こんにちは", "1月1日" |
| Bool | 真偽 | true, falseのみ |
~~~Swift
// プログラム1-9
var i: Int = 1000
var f: Float = 12.34
var d: Double = 1234.56
var s: String = "Apple"
var isOK: Bool = true
isOK = false
~~~
#### Tips
> 慣習的に、Bool型変数はisXXX(XXXは名詞や形容詞)と命名されることが多い。  

また、Swiftでは、int型+double型など、型の異なる値同士の計算はできない。  
Int(),Double(),Float()関数などで**型変換**する必要がある。
~~~Swift
// プログラム1-10(プログラム1-9の続き)
//var ans = i + dはエラー。
var ans = Double(i) + d   //2234.56
~~~
練習問題1-10. Bool型の変数isMacを定義し、値としてtrueを代入しよう。次に、Bool型の変数isWindowsを定義し、値としてfalseを代入しよう。     

### <a name="array"> 配列 </a>
配列を利用することで複数の値を持つ変数を定義できる。  
配列の定義は、`var(またはlet) 配列名: [要素の型] = [要素0、要素1、要素2…]`で定義する方法と、`var 配列名: [要素の型] = [要素の型]()`で宣言し後から要素を追加する方法の２つがある。  
配列にも、要素の変更や追加・削除ができる可変(ミュータブル)な配列と不変(イミュータブル)な配列がある。  
要素を変更する必要がない時は、不具合の防止やプログラムの見やすさの観点からできるだけイミュータブルな配列を使うことが望ましい。
| fruits[0] | fruits[1] | fruits[2] |
|:----:|:----:|:----:|
| Apple | Banana | Orange |
- 可変(ミュータブル)な配列
~~~Swift
var fruits: [String] = [String]()
fruits.append("Apple")    //「配列名.append(要素)」で新しく要素を追加
fruits.append("Banana")
fruits.append("Orange")
print(fruits[0])  //Apple
~~~
- 不変(イミュータブル)な配列
~~~Swift
let cities: [String] = ["Tokyo", "Osaka", "Nagoya"]
print(cities[1])  //Osaka
//cities.append("Yokohama")はエラーになる。
~~~


