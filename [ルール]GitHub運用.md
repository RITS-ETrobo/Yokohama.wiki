# 本文書の目的
新横浜チームのGitHub運用ルールを記載する

# GitHub運用ルール
## ブランチ
以下のブランチを設ける。

|役割|ブランチ名|git-flowでいうと|
|--------|--------|---------|
|その時点の安定版|master|master|
|安定版リリース前の最終確認用|無し|release|
|安定板リリース前のリリース準備作業|feature/80|release|
|次回リリースに向けた<br />機能やバグ修正が反映されている<br />開発の本流|develop|develop|
|開発した機能・修正と,<br />既にあるコードとの相性の確認.|release|無し|
|機能開発やバグ修正の実装.<br />その機能・修正の動作確認.|feature|feature|
|安定板リリース時の<br />スナップショットを格納する|tags|ブランチとしては無し|

git-flowの詳細な説明は、以下のドキュメントを参照する事
* [Gitブランチを使いこなすgit-flow／GitHub Flow入門（2）：git-flowのインストールとブランチ運用前のリポジトリ準備 (1/2) - ＠IT](http://www.atmarkit.co.jp/ait/articles/1311/28/news042.html)
* [Gitブランチを使いこなすgit-flow／GitHub Flow入門（3）：図とコマンドで分かる！ git-flowによる開発の流れと使い方 (1/2) - ＠IT](http://www.atmarkit.co.jp/ait/articles/1311/18/news017_2.html)

## 運用ルール
資料([Git.asta](../wiki/Git.asta) / [develop.png](../wiki/develop.png) / [pullrequests.png](../wiki/pullrequests.png) / [merge_to_develop.png](../wiki/merge_to_develop.png))を参照する事

## コミットメッセージの書き方
[[テンプレート]コミットログ](../wiki/Template_CommitLogs)参照

# プロジェクト
以下のように、ソースコードを置く

> bin  
docs  
src  
+-[solution for EV3]  
+-[solution for remote]