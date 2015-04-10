# 本文書の目的
新横浜チームのGitHub運用ルールを記載する

# GitHub運用ルール
## ブランチ
以下のブランチを設ける。

1. masterブランチ : 常に動作するプロジェクトの入ったブランチ
1. developブランチ : 開発用のブランチ
1. featureブランチ : 機能開発とバグフィックスをおこなうブランチ
1. releaseブランチ : featureブランチをマージし、developブランチに入れる前の確認用のブランチ
1. tagsブランチ : masterブランチをリリースする時のスナップショットを格納する為のブランチ

ブランチの詳細な説明は、以下のドキュメントを参照する事
* [Gitブランチを使いこなすgit-flow／GitHub Flow入門（2）：git-flowのインストールとブランチ運用前のリポジトリ準備 (1/2) - ＠IT](http://www.atmarkit.co.jp/ait/articles/1311/28/news042.html)
* [Gitブランチを使いこなすgit-flow／GitHub Flow入門（3）：図とコマンドで分かる！ git-flowによる開発の流れと使い方 (1/2) - ＠IT](http://www.atmarkit.co.jp/ait/articles/1311/18/news017_2.html)

## 運用ルール
資料([Word](../GitHub運用ルール.docx) / [PDF](../GitHub運用ルール.pdf))を参照する事

# プロジェクト
以下のように、ソースコードを置く

> src  
+-[solution for EV3]  
+-[solution for remote]  
bin  
doc