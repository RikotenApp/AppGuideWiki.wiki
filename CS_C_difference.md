## C言語とC#の違う点  
　以下は早稲田大学基幹理工学部の1年生向けのwikiです。春学期のCプログラミング入門を完了した前提です。  
## 型について
　C#ではstring型、bool型、var型があります。(var型はC言語との混乱を避けるため、ここでは省略します)

### string型について  
　string型は文字列を表しています。C言語、C#のchar型は一文字しか表せず、''(シングルクォーテーション)で囲いますが、string型は文字列として表すことができ、""(ダブルクォーテーション)で囲います。

~~~csharp
string name;
name = "矢口くん";
Debug.Log(name);//矢口くんが出力される
~~~

### bool型について  
　bool型は真偽値ともいい、trueとfalseという2種類の値を取ります。

~~~csharp
bool isWindows = true;

if(isWindows){
    Debug.Log("私はwindowsユーザです");
}else{
    Debug.Log("私はwindowsユーザではありません");
}
~~~



## 配列の宣言方法について

