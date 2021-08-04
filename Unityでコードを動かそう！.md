# Unityでコードを動かそう!
## リポジトリを作る
　まずは、C#を学習するためのリポジトリを作ります。Unity Hubを開いて、画面右上にある「新規作成」をクリックしましょう。そうすると以下のような画面が出てきます。


<img width="960" alt="01_リポジトリ作成v2" src="https://user-images.githubusercontent.com/51013828/128113399-de3dcf5d-b7e6-4f75-8de1-d24ca235e2f0.png">



テンプレートは3Dを選択し、適当なプロジェクト名をつけましょう。(ここではCSharpPracticeとしました。)また、保存先は各自の環境によって変わります。基本的には特にいじらないで問題ありません。そうしたら「作成」をクリックしてください。Unityを起動して以下の画面が出たら成功です。



<img width="960" alt="01_Unity起動画面" src="https://user-images.githubusercontent.com/51013828/128113647-65f66755-e714-4967-b545-4903174d2e52.png">


## スクリプトを作ろう!
　まずは以下の図のようにHierarchyのタブの中でカーソルを合わせ、右クリックを押します。そうすると以下のような項目が現れるので、3D Object->Cubeと選択をします。


<img width="960" alt="01_cubeの選択" src="https://user-images.githubusercontent.com/51013828/128114070-11ed7ab8-ab2b-4f4e-a2fa-2886c3e28420.png">



そうすると以下のような画面になります。


<img width="960" alt="01_Cube作成" src="https://user-images.githubusercontent.com/51013828/128114307-2138e4ca-967a-4018-9981-f2798f765e99.png">


右側にあるInspectorのタブを下にスクロールすると、以下のような「Add Component」のボタンがあるのでクリックしましょう。


<img width="960" alt="01_addComponent" src="https://user-images.githubusercontent.com/51013828/128114568-dc8d7973-f8b3-4415-b3a5-022d45eaae17.png">


「Add Component」を下にスクロールすると、一番下に「New Script」の項目があるのでそれをクリックすると以下のような画面になります。


<img width="175" alt="01_07_newScript" src="https://user-images.githubusercontent.com/51013828/128114976-7a85ac97-f975-4490-a9fb-00db3974a864.png">

Nameを「Sample」とし「Create and Add」をクリックするとSample.csのスクリプトが新たに生成されます。この状態で一度保存をしておきましょう。Ctrl+Sで保存することができます。(キーボードにあるCtrlキーを押しながらSキーを押すと保存されます)生成されたSample.csのスクリプトをダブルクリックすると以下のような画面になります。(それぞれの使っているエディタによって表示形式が違うかもしれません。コードの文が同じようであれば問題ありません)


<img width="960" alt="01_08_vsCode" src="https://user-images.githubusercontent.com/51013828/128115482-32a7c8e5-6cfd-41d6-83d8-7ccd6c78cf89.png">


## Hello World!を出力させよう。
　ここから実際にスクリプトを変更してプログラミングを始めていきます。Start()の内部を以下のように変更します。

変更前
~~~csharp
 void Start()
    {
       
    }
~~~

変更後
~~~csharp
 void Start()
    {
        Debug.Log("Hello World!");
    }
~~~

Sample.csの全体は以下のようになります。
~~~csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Sample : MonoBehaviour
{
    // Start is called before the first frame update
    void Start()
    {
        Debug.Log("Hello World!");
    }

    // Update is called once per frame
    void Update()
    {
        
    }
}
~~~

完了したらCtrl+Sでこれを保存します。そして改めてUnityを開きましょう。Unityの中央上部にある「▶」の実行ボタンをクリックして実行すると、下部にHello World!の文字が現れます。また、Hello World!の部分をダブルクリックするとConsoleウィンドウが出て以下の図のようになります。


<img width="960" alt="01_09_HelloWorld" src="https://user-images.githubusercontent.com/51013828/128117261-a9ab3aa3-4fce-4637-b0e6-e01724161462.png">


もう一度「▶」ボタンを押して実行を停止しましょう。

プログラミングが成功しました！おめでとうございます！

これからさらにプログラムを学んでいきましょう！






