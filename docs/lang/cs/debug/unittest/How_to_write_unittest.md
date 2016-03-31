# UnitTestとは
関数のin,outが想定通りか、確認するために行うものです。

# UnitTestの作り方
## 準備するもの
* [NUnit](http://www.nunit.org/)
* Xamarin Studio

## 手順
1. NUnitをインストールする
1. XamarinStudioを起動する
1. 新しいプロジェクトを追加を選択<br>
![新しいプロジェクトを追加](unittest/add_new_project.png)
1. プロジェクト作成ウィザードあるNUnitライブラリプロジェクトを選択する。<br>
![NUnitライブラリを選択](unittest/select_NUnitProj.png)
1. プロジェクトの名前は「テストしたいプロジェクト名_UnitTest」とする。
1. プロジェクトが追加されている<br>
![プロジェクトの状態](unittest/project.png)
1. 必要なモジュールを参照できるようにする。
  1. テストプロジェクトを右クリックし、「参照アセンブリの追加」を選択する<br>
  ![参照アセンブリの追加](unittest/add_reference_to_assembly.png)
  1. 表示されたダイアログの「Projects」タブを選択し、テストしたいプロジェクトにチェックを入れ、OKをクリックする。
  1. 追加される。<br>
  ![追加された](unittest/added.png)
1. テストコードを実装する

# テストのやり方
## 準備するもの
* 動作するテストプロジェクトとテストコードとテストしたいモジュール

## 手順
1. Xamarinのメニューバーの[ツール]→[単体テストを実行]を選択。
1. テスト結果が表示される<br>
![テスト結果](unittest/test_result.png)
1. 単体テストツール(というのか知りませんが)を使用すると、好きなテストコードのみを実行することも可能<br>
![テストツール](unittest/unittest_tool.png)
