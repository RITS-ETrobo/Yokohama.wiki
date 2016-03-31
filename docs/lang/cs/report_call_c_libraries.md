# C#からCのライブラリを呼び出す方法

## 背景
C#のコードの動作はあまり早くないので、ロボットからCやC++のコードを呼んで高速化できたらいいなと思った。
また、C#ではDllImport属性を使用して、C++などで作ったDllを呼び出すことができるようになっている。

## 結果
* コードを呼び出すことはできない。
  * 厳密に言うと、オリジナル(自分が作成したdll)のCのコードを呼び出すことはできなかった。
    * オリジナルのDllはWindows用のバイナリであり、Linuxでは動作しないものだったため。
      * 試しにデバッグ出力してみたところ、```invalid ELF header```と出力されていた。
    * Linux上にあるlibmなどのライブラリから関数を呼び出すことはできた。

## 調査内容
* Add関数を実装したdllを呼ぶ方法を調べる
  * monoではdllは呼び出せないことがわかった。
    * Linuxではsoファイル(共有オブジェクト)となるらしい。
* ロボットに作成したsoファイルを転送する方法を調べる。
  * ビルド後のフォルダ(bin\debug)にファイルを置いておくと、中身を自動でロボットに転送してくれることがわかった。
* プログラムを動作させてみる。
  * ```DllNotFoundException```が発生した。<br>[原因解析方法](http://www.mono-project.com/docs/advanced/pinvoke/dllnotfoundexception/)から、```Invalid ELF header```が出ているため、Linux用のsoファイルでないと判定され、結果的に「Dllファイルが見つからない」ということになっている模様。
* Linux環境でロボット用のライブラリを作成する必要があるようである。

## CとC#の速度比較
libmという共有オブジェクトがMathライブラリであるらしい。これとC#の速度比較をしてみた。
``` C#
DateTime start1 = DateTime.Now;
DateTime end1 = DateTime.Now;
DateTime start2 = DateTime.Now;
DateTime end2 = DateTime.Now;

start1 = DateTime.Now;
for (int i = 0; i < 1000000; i++) {
	double y = sqrt (2.5);
}
end1 = DateTime.Now;

start2 = DateTime.Now;
for (int i = 0; i < 1000000; i++) {
	double z = System.Math.Sqrt (2.5);
}
end2 = DateTime.Now;

LcdConsole.WriteLine ("1: {0}.{1}", (end1 - start1).Seconds, (end1 - start1).Milliseconds);
LcdConsole.WriteLine ("2: {0}.{1}", (end2 - start2).Seconds, (end2 - start2).Milliseconds);
```

### 結果
C: 21.486 sec<br>
C#:27.438 sec<br>
ちょっとだけ速い。