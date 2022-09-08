# クラス

みなさん、ここで**人間**を、プログラムで表現するとどうなるかを考えてみましょう。人間には

- 身長
- 性別
- 名前
- 人種

などいろいろあります。ここでは **人間は、「身長」、「性別」、「名前」** という3つのパラメータを持つとします。これをDartで書いてみましょう。

```dart
double sincho = 170.0;
String sex = 'M';
String name = 'Yuta Uchijo';
```

では、人間が2人いたらどう記述すればいいでしょうか？配列を利用してみると、次のように書けます。

```dart
List<double> sincho = [170.0, 182.0];
List<String> sex = ['M', 'F'];  
List<String> name = ['Yuta Uchijo', 'Kosuke Nakagawa'];
```

このように書くことができました。

ですが、実際の人間は、多くのパラメータを持ち、これからどんどん追加するかもしれません。長年運営するシステムで「人間」という情報を持つなら、**需要に応じて人間の持つ情報の追加や削除が運用の中で発生します**。

例えば、人間が長ーいソースコードの中で何回(300回とか)も人間を定義している場合、それを全部直さないといけません。人間はミスする生き物です。**どこかで追加や削除ミスが起きてプログラムが止まるなんてこともあり得ます。その修正、苦行ですよね？**

こういうのを防ぐために、Dartなどの**オブジェクト指向プログラミング言語**では、**一緒くたにしたいデータの束をまとめる「クラス」** という機能を提供しています。

```dart
class Human {
	double sincho;
	String sex;
	String name;
	
	Human(this.sincho, this.sex, this.name);

	Human(Double _sincho, String _name){
		this.sincho = _sincho;
		this.name = _name;
		sex = 'F';
	}
}

void main(){

	Human hito1 = Human(170.0, 'M', 'Uchijo Yuta');

	Human hito2 = Human(182.0, 'F', 'Kosuke Nakagawa');

}
```

これを見てみましょう。まずは、一番上の変数宣言。

```dart
double sincho;
String sex;
String name;
```

これは今までと変わりません。

## コンストラクタ

クラスをソースコードの中で使う時は、

```dart
Human hito1 = Human(170.0, 'M', 'Uchijo Yuta');
Human hito2 = Human(182.0, 'F', 'Kosuke Nakagawa');
```

このように、型の名前のごとくクラス名を書いて、変数のように宣言します。では、代入はどうするのか？

普通の変数は`int num = 4;`のように、数字や文字列を直接書きます。この作ったHumanクラスの、いわばHuman型のデータは

```dart
Human(....)
```

のように作れます。ここで、`....`に何を入れればいいのか？**実は、ここもHumanクラスを作った人がどうにでもカスタムできますし、それを定めたのがコンストラクタです**。

```dart
Human(Double _sincho, String _name){
	this.sincho = _sincho;
	this.name = _name;
	sex = 'F';
}
```

これの意味を説明します。`function`宣言と似てますが、名前のないこと、**returnはしない(再帰できない)こと以外は`function`と全く同じです**。

この中で、`this`というのが使われていますが、これは**Humanクラスの変数のsincho**と明示しています(別に`double sincho = 180.0;`と外で定義されてるかもしれないので、はっきりと区別をつけるため)。

コンストラクタの中は、**Humanクラスで定義された`sincho, name, sex`に値を入れる**コードを書きますが、他にいろんな操作もできます(つまり、中でデータを加工して成果物を代入だってできます)

上のコンストラクタを定義したら、

```dart
Human(170.0, 'Uchijo Yuta');
```

このように、Human型のデータを作れるようになります。(それを`Human hito3 = Human(173.0, 'Uchijo Yuta');`で代入に使ったりできます)

## Sugar Syntax

コンストラクタで一番よく見るのは、

```dart
class Human {
	double sincho;
	String sex;
	String name;
	
	Human(Double _sincho, String __sex, String _name){
		this.sincho = _sincho;
		this.sex = __sex;
		this.name = _name;
	}
}
```

こんな風に順番に、クラスの変数の値を入れるもの。カスタムできるというが、**毎回こんな決まり切ったコードを書くのは冗長である**。

こんな時、

```dart
Human(Double _sincho, String __sex, String _name){
	this.sincho = _sincho;
	this.sex = __sex;
	this.name = _name;
}
```

この代わりに

```dart
Human(this.sincho, this.sex, this.name);//順番は変えてもOK
```

と書けば、簡単にコンストラクタを定義できる(こっちの方をむしろ使うかも)。

(ちなみに、こんな風にコンストラクタ設定したら、`Human hito4 = Human(175.0, 'M', 'Takeru Ohta');`のようにHuman型のデータの定義と代入ができる)


## データの取り出し方

このようにして作り出した`Human`型のデータから実際に`sincho`や`name`,`sex`を取り出すのにはどうすれば良いのでしょうか？答えは簡単です。以下のように、データが入っている変数の直後に `.`を付け、その直後に取り出したいクラス内の変数名を書くだけです。

```dart
/// 取り出す対象のデータを定義
var hito1 = Human(300.0, 'M', '名無しの権兵衛');

/// 名前を取り出す
print(hito1.name); // 名無しの権兵衛 が出力される。

/// 性別を取り出す
print(hito1.name); // M が出力される。
```