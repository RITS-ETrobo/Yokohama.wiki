# UnitTestとは
関数のin,outが想定通りか、確認するために行うものです。

# UnitTestの作り方
## 準備するもの
* [NUnit](http://www.nunit.org/)
* Xamarin Studio

## 手順
1. NUnitをインストールする
1. XamarinStudioを起動する
1. 新しいプロジェクトを追加を選択
![新しいプロジェクトを追加](unittest/add_new_project.png)
1. プロジェクト作成ウィザードあるNUnitライブラリプロジェクトを選択する。
![NUnitライブラリを選択](unittest/select_NUnitProj.png)
1. プロジェクトの名前は「テストしたいプロジェクト名_UnitTest」とする。
1. プロジェクトが追加されている<br>
![プロジェクトの状態](unittest/project.png)
1. 最初から作成済みの`Test.cs`に対してテストを実装するなどする。