# はじめに
* バランスパラメータを決定するまでの経過を記録する.
* パラメータの決定方法については[こちら](バランスパラメータの決定)を参照のこと.

# 1.まず,初期状態でパラメータの導出を試してみる
* パラメータ調整の手順を実践してみる.

## まとめ 
* [Octave 3.8.2](http://www.gnu.org/software/octave/)をインストールする.
* Octave 3.8.2の環境で,`control` [パッケージ](http://octave.sourceforge.net/control/)をインストールする.

  ```
  >>> pkg install control-2.8.1.tar.gz
  For information about changes from previous versions of the control package, run 
   'news control'.
  ```

* パッケージをロードしてスクリプトを実行.

  ```
  >> pkg load control
  >> param_plant
  >> param_controller
  >> k_f
  >> k_i
  ```

* `k_f`, `k_i`で表示された値がバランスパラメータとなる.




## やったこと
パラメータの調整を行わず,以下のコマンドを実行した.
```
param_plant
param_controller
```

## 結果
以下のような表示となった.
```
error "lqr" undefined near line 14 column 4
```
手順には

> エラーが出ても気にせず

とあるので,エラーを気にせず,以下のように入力した.
```
k_f
k_i
```
しかし,それぞれ
```
error "k_f / k_i" undefined near line xx column yy
```
と表示された.


## 原因?
ソースコードを確認したところ,
```
RR = 1e3 * eye(2);
KK = lqr(A_BAR, B_BAR, QQ, RR);
k_f = KK(1, 1:4);                   % feedback gain
k_i = KK(1, 5);                     % integral gain
```
lqrという関数がないということで,k_f,k_iの計算ができていない模様.<br>
lqr関数は[こちら](http://octave.sourceforge.net/control/function/lqr.html)にリファレンスがある.<br>
このパッケージ情報を確認したところ,バージョン3.8以降のoctaveにしか入っていない模様.<br>
自分のPCにインストールしたoctaveのバージョンが3.6.2だったので,3.8.2を入れなおして試してみる.

## Octave 3.8.2で試す
Octave 3.8は[こちら](http://www.gnu.org/software/octave/)から落とした.<br>

実行結果
````
>> cd models
>> param_plant
>> param_controller
warning: the 'lqr' function belongs to the control package from Octave Forge
which seems to not be installed in your system.

Please read `http://www.octave.org/missing.html' to learn how you can
contribute missing functionality.


error: 'lqr' undefined near line 14 column 6
error: called from:
error:   C:\Users\z00s000770\Downloads\nxtway_gs\nxtway_gs\models\param_controller.m 
 at line 14, column 4
````
どうやら,パッケージが入ってない模様.<br>

### パッケージをインストールする
パッケージは[ここ](http://octave.sourceforge.net/control/)から落とした.

```
>> pkg install control-2.8.1.tar.gz
For information about changes from previous versions of the control package, run 'news 
 control'.
```

## 結果
パッケージを使用するには,``` pkg load packageName ```と入力する必要があるようだ.

```
>> pkg load control
>> param_plant
>> param_controller
```

なにも起きなかった.<br>
成功した模様.

```
>> k_f
k_f =

   -0.83508  -34.18958   -1.09951   -2.81409

>> k_i
k_i = -0.44721
```

表示された！<br>
でも,これ,バージョン3.6.2でも動いたかもしれない.

# 2.ロボットの情報(重さとか長さとか)をはかってバランスパラメータを導出する
* ロボットの個体値を入力して,最適なパラメータを導出しよう.

## やったこと
### 本体のパラメータの計測
ロボット本体のパラメータを(つくるーむで！)計測した。結果は以下の通り。

|変数名|英語名|これはなに？|結果|
|----|----|----|----|
|m|wheel weight|車輪の重さ|29g|
|R|wheel radius|車輪の半径|4.1cm|
|M|body weight|車体の重さ|843g|
|W|body width|車体の幅|16.0cm|
|D|body depth|車体の奥行|13.0cm|
|L|distance of ...|車輪軸から重心までの距離|7.3cm|
|H|body height|車体の高さ|21.2cm(?)|

### スクリプトの修正
スクリプト`param_plant.m`を以下のように修正

```
% NXTway-GS Parameters
m = 0.08;           % wheel weight [kg]
R = 0.041;          % wheel radius [m]
Jw = m * R^2 / 2;   % wheel inertia moment [kgm^2]
M = 0.92;           % body weight [kg]
W = 0.16;           % body width [m]
D = 0.13;           % body depth [m]
L = 0.073;          % distance of the center of mass from the wheel axle [m]
H = L * 2;          % body height [m]
```

### スクリプトの実行と結果
スクリプトを実行した。
結果は以下の通り。

```
>> param_plant
>> param_controller
>> k_i
k_i = -0.44721
>> k_f
k_f =

   -0.84224  -34.86983   -1.11092   -2.82757

```

### パラメータの適用と動作結果
パラメータを適用して動作を調査した。
結果立たなくなった。
<br>
モータの性能などがNXTと異なるからではないかと考えた。<br>
しかし、[調査](http://www.afrel.co.jp/archives/96)したところ、ほぼ同じとのこと。<br>
ここは変えなくてもよさそう。<br>
<br>
ほかに関係ありそうなのは、K_THETADOTとRRとK_PHIDOTくらいである。これを調整すればいよいのだろうか。<br>
<br>
調整した。(ロボットに設定されている数値に書き換えた。)

```
RR = 1e3 * eye(2); % これが時間間隔を表しているらしいが、関数を呼び出している。書き換えていいのだろうか。
...
....
% User Setting Values
k_thetadot = 7.5;                % speed gain (0.3 [m/sec])
k_phidot = 125;                        % rotation speed gain
```

結果、それなりの動きではあるが、動作した！

### パラメータの微調整
出力したパラメータは、まだまだ改善の余地があると感じた。<br>
しかし、ほとんどのパラメータについては、きっちりはかっているため、間違えようがないと考えられる。<br>
そこで、一番自信のない、"重心"の値を調整することで、なめらかな走行を実現できると考えた。

|重心位置|K_F|結果|
|-----|-----|---|
|7.5cm|-0.83606  -35.18715   -1.09940   -2.93974|揺れる上に、揺れがどんどん大きくなる。このまま走らせると、間違いなく転ぶ|
|8cm|-0.83635  -36.16948   -1.09986   -3.15264|立ち上がり(動作開始)は早い(機敏)がゆらゆら揺れる|
|9cm|-0.83746  -38.09079   -1.10162   -3.58292|定期的にガクっとなるがこれまでよりましなレベル。|
|10cm|-0.83906  -39.95890   -1.10418   -4.01873|定期的にガクッとなるのは治っていないが、ガクッとなる揺れの大きさが小さくなった？|
|11cm|-0.84101  -41.77879   -1.10728   -4.45962|定期的にガクッとなる。またガクッとなるあとに小刻みに震える。悪化している|
|10.5cm|-0.84000, -40.87459, -1.10567, -4.23856|小刻みに震えるのは小さくなったがまだある。|
|9.5cm|-0.83821, -39.03117, -1.10282, -3.80017|ガクッとなるのが大きい気がする|
|12cm|-0.84318, -43.55486, -1.11076, -4.90524|よくガクッとなる|
|10.5cm<br>アレンジ|-0.84000, -40.87459, -0.90567, -4.23856|よくなった気がする|

資料では、K_F[2]を計算結果より少し小さく調整しているので、10.5cmのときの値をさらに少し調整した。<br>
結果として、ガクッとなる動作は変わらなかったが、よくなった気がする。

また、10.5cmアレンジを使用した状態で、K_THETADOT(直線の機敏さを決めるパラメータ)は14.7が最大値とわかった。(これ以上大きくすると、転ぶ。)