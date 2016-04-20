# Ubuntu Server 14.04 LTSインストール & 開発環境構築手順
## 目的
「ビルド環境として、Ubuntu Serverを利用する」為に、開発者がUbuntuをインストール出来るようにする

## セットアップ後の状態
* Ubuntu Serverにログオンできる
* Ubuntu Serverでapt-getが実行できる
* Ubuntu ServerでDesktopが表示される

## 用意するもの
以下のセットアップイメージ
* [Oracle VM VirtualBox](https://www.virtualbox.org/)(以降、VirtualBoxと記載する)
  * [ライセンス](https://www.virtualbox.org/manual/ch01.html#intro-installing)
    * 本体 : 商用利用可能(GPLv2)
    * extension pack : [商用利用不可](http://d.hatena.ne.jp/replication/20110207/1297005506)(Personal Use and Evaluation License (PUEL))
* [Ubuntu Server 14.04.4 LTS](http://www.ubuntu.com/download/server)(以降、Ubuntuと記載する)

## 手順
### 1. Ubuntuのインストール
1. VirtualBoxをインストールする
1. VirtualBoxを起動する
1. [新規]を押下する
  1. 以下を入力し、[次へ]を押下する
    * 名前 : (任意)
    * タイプ : Linux
    * バージョン : Ubuntu (64-bit)
  1. 以下を入力し、[次へ]を押下する
    * メモリーサイズ : 1024MB以上
  1. 以下を入力し、[次へ]を押下する
    * ハードディスク : 仮想ハードディスクを作成する
  1. 以下を入力し、[次へ]を押下する
    * ハードディスクのファイルタイプ : VDI(VirtualBox Disk Image)
  1. 以下を入力し、[次へ]を押下する
    * 物理ハードディスクにあるストレージ : 可変サイズ
  1. 以下を入力し、[作成]を押下する
    * 仮想ハードディスクのサイズ : 30GB以上
1. 3で作成した仮想マシンを選択し、[設定]を押下し、以下の設定を変更する。変更が終わったら、[OK]を押下する
  * 一般-高度
    * クリップボードの共有 : 双方向
    * ドラッグ&ドロップ : 双方向
  * ディスプレイ-スクリーン
    * ビデオメモリー : 128MB
  * ストレージ : 光学ドライブにUbuntuのISOファイルを指定する
1. 4で設定を変更した仮想マシンを選択し、[起動]を押下し、[Ubuntu Serverをインストール]を選択する
1. インストールが完了したら、仮想マシンを[起動]する。
1. apt-getコマンドをProxy経由で使用できるように設定を変更する
  * 参考資料 : [apt-getコマンドをProxy経由で使用する - hogehoge foobar Blog Style5](http://d.hatena.ne.jp/mrgoofy33/20100726/1280154695)
1. wgetをProxy経由で使用できるように設定を変更する。
  * 参考資料 : [[Linux] wgetをプロキシ経由で実行する方法 - Qiita](http://qiita.com/nutti/items/4ed09d3d61ccad49069b)
1. Ubuntu Server にデスクトップ環境(Unity)をインストールする。
  * 参考資料 : [Ubuntu Server にデスクトップ環境をインストール : すぐに忘れちゃうので覚書](http://blog.livedoor.jp/suguniwasurechau/archives/31856172.html)
1. Guest Additionsをインストールする
  * 参考資料 : [VirtualBox にインストールした Ubuntu の画面サイズ（解像度）を640×480以外に変更する方法 | mogi2fruitsどっとねっと](http://mogi2fruits.net/blog/os-software/windows/2389/)

### 2. 開発環境構築
1. Gitをインストールする
  * 参考資料 : [[手順書]Ubuntu Server 14.04 LTSへのGit 2.7.4のインストール - Qiita](http://qiita.com/masanori1102/items/4d43d4a0c7211c3061ac)
1. Gitの初期設定をおこなう
  * プロキシ設定
    * 参考資料 : [いつか見た惑星: プロキシ環境下でgitを使う](http://sushichop.blogspot.jp/2013/09/git.html)
  * 名前、メールアドレス
    * 参考資料 : [Git - 最初のGitの構成](https://git-scm.com/book/ja/v1/%E4%BD%BF%E3%81%84%E5%A7%8B%E3%82%81%E3%82%8B-%E6%9C%80%E5%88%9D%E3%81%AEGit%E3%81%AE%E6%A7%8B%E6%88%90)
1. Git
1. リポジトリをcloneする
  * `git clone https://github.com/RITS-ETrobo/Yokohama.git`
1. 開発環境を構築する
  * 参考資料
    * [Linuxでの環境構築方法（Ubuntu Linux）](http://dev.toppers.jp/trac_user/ev3pf/wiki/DevEnvLinux)
      * 訂正箇所
        * 訂正前 : `$ sudo apt-get install gcc-arm-none-eabi=4.9.3.2015q1-0trusty13 u-boot-tools libboost1.55-all-dev`
        * 訂正後 : `$ sudo apt-get install gcc-arm-none-eabi=4.9.3.2015q3-1trusty1 u-boot-tools libboost1.55-all-dev`
        * 背景 : https://answers.launchpad.net/gcc-arm-embedded/+question/279671
    * [ETロボコン　EV3開発環境構築ガイド](/ETrobocon/etroboEV3/wiki/)