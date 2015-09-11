# 経路制御（Routing Control）

二輪移動ロボットを「経路に沿って走行するように制御する」こと。ライントレースも経路制御の一種である。
ここでは、主に自己位置推定を利用する経路制御について、情報をまとめる。

# 経路制御の種類

[車輪移動ロボット](http://www.mech.tohoku-gakuin.ac.jp/rde/contents/course/robotics/wheelrobot.html)のHPを参考にすると、自己位置推定を利用する経路制御は下記2つがあげられている。

1. 仮想的なラインに追従
2. 仮想的なターゲットに追従

## 1. 仮想的なラインに追従

![](C:\Users\z00s000776\Desktop\thumbFH_linetrace1.eps.gif)