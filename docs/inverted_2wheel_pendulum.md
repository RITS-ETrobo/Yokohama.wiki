# 倒立二輪振子とは
* 左右にタイヤを備え、地面には二輪のみ接地した状態で倒れずに立っていられるものを**倒立二輪振子**といいます。
* ざっくり言うと、セグウェイです。

# 倒立二輪振子をする
## 使用する部品
* ジャイロセンサー
  * セグウェイがどっちの方向にどれくらいの速度で倒れているかを測定することができます。
* モーター
  * 倒れそうな状態から安定した状態に戻します。

## 使用するクラス(C#)
```C#
class EV3GyroSensor
```
* ジャイロセンサーからの情報を取得できます。
* 二つのモードを持っています。コンストラクタでどちらのモードとするか指定可能です。
  * 回転角を取得するモード
  * 角速度を取得するモード

```C#
class Motor
```
* モーターを制御します。
* モーターの回転角や現在モーターに出力しているパワー(以降、PWMと呼びます)を取得できます。
* モーターに出力しているパワーを変更できます。

```C#
static class Balancer
```
* 倒立二輪振子として倒立するためにモーターに与えるべきPWMを計算します。
* この関数は、4msecおきに呼び出す必要があります。
    * 未確認ですが、```Balancer.EXEC_PERIOD```という変数を持っており、バランス制御実行周期を司っているようなので、もしかすると、これを変更することで、4msecおきに呼び出せなくても動作するかもしれません。

## シンプルな倒立二輪振子のプログラム
```C#
public void Main()
{
    Motor motorL = new Motor( MotorPort.OutC );
    Motor motorR = new Motor( MotorPort.OutB );
    EV3GyroSensor gyro = new GyroSensor( SensorPort.In1, GyroMode.AngularVelocity );
    Balancer.init();

    // センサーやモーターに対し、初回アクセスをする必要があるっぽい。
    motorL.SetPower( 0 );
    motorR.SetPower( 0 );
    gyro.Read();

    int pwmL = 0;
    int pwmR = 0;
    while( true )
    {
        Balancer.control( (float)前進速度,
                          (float)回転,
                          (float)gyro.Read(),
                          GYRO_OFFSET,
                          (float)motorL.GetTachoCount(),
                          (float)motorR.GetTachoCount(),
                          (float)Brick.GetVoltageMillivolt,
                          out pwmL, out pwmR );
        motorL.SetPower( pwmL );
        motorR.SetPower( pwmR );

        Thread.Sleep( 3 );
    }
}
```