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
資料([Word](../GitHub運用ルール.docx) / [PDF](../GitHub運用ルール.pdf))を参照する事

## コミットメッセージの書き方
### 世間で言われていること
#### 1行目 : 変更の概要

* 要求仕様を書け　→ [\[3\]](http://qiita.com/magicant/items/882b5142c4d5064933bc)
* 分かりやすくかつシンプルに(目安は80文字以内) → [\[2\]](http://qiita.com/yshr04hrk/items/39e54334b98f43544f22)
* 英語で書け → [\[2\]](http://qiita.com/yshr04hrk/items/39e54334b98f43544f22)[\[4\]](http://www.clear-code.com/blog/2012/2/21.html)
* プログラムに対する命令形で書け → [\[2\]](http://qiita.com/yshr04hrk/items/39e54334b98f43544f22)[\[3\]](http://qiita.com/magicant/items/882b5142c4d5064933bc)
* 大文字で始め, ピリオドは付けない → [\[4\]](https://gist.github.com/hayajo/3938098)
* 概要の冒頭にはコミット種別([Change][Fix][Add]など)を書け → [\[1\]](http://qiita.com/itosho/items/9565c6ad2ffc24c09364)
* 一方で, Changed, Fixed, Modifyなどの単語には, 意味が無いという意見も → [\[3\]](http://qiita.com/magicant/items/882b5142c4d5064933bc)

(あまり良くない例) `Changed how to show thumbnail images (サムネイル画像の表示法を変更した)`

(良い例) `Trim thumbnail images larger than 200x200 px (200x200 px より大きいサムネイル画像を切り落とす)`

#### 2行目 : 空行
* 2行目には何も書かない

#### 3行目以降 : 変更の詳細
* 特にこれといったしきたりは無い
* 変更の詳細だけでなく, その変更にまつわる補足的なことを書く → [\[2\]](http://qiita.com/yshr04hrk/items/39e54334b98f43544f22)[\[5\]](http://www.clear-code.com/blog/2013/4/24.html)
  * 変更の意図(重要)
  * 変数名変更やtypo修正の場合, どの語をどの語に直したのか
  * 障害対応コミットの場合, 障害の再現方法
  * 作成した機能の使用方法
  * その変更に対する注意事項
  * その機能の性能・ベンチマークの結果

参考

[1] Gitのコミットメッセージの書き方 :　http://qiita.com/itosho/items/9565c6ad2ffc24c09364

[2] オレオレコミットメッセージの生煮え書き方 : http://qiita.com/yshr04hrk/items/39e54334b98f43544f22

[3] 提言: コミットメッセージの一行目には要求仕様を書け : http://qiita.com/magicant/items/882b5142c4d5064933bc

[4] ChangeLog を支える英語 : https://gist.github.com/hayajo/3938098

[5] わかりやすいコミットメッセージの書き方 : http://www.clear-code.com/blog/2013/4/24.html

### 私たちのコミットメッセージ
基本的に, 「世間で言われていること」に従う. ただし, 以下のようにする.

* 1行目に「要求仕様」を書く/書かないは場合による

  要求仕様単位でのコミットでは, まだちょっとコミット粒度が大きいような気がする. より細かい単位(実装レベルの)でコミットしたほうが良いような気がする.

* 日本語で書く

  英語に不慣れなメンバーがいる. 英語だとコミットメッセージを考えるコストが増える.
  日本語でのコミットメッセージを書くことに慣れてきたら, その後はプライベートな開発とかで英語のコミットメッセージを書く研鑽を積むのがいいと思います.

  本リポジトリは日本人以外はあまり見ないのではないか. ETロボコンは日本の大会なので.

* Issueの紐付けを行う

  紐付けは`refs #XXX`で行う.

  `refs #XXX`を書くのは, 1行目に書く派 と 3行目以降に書く派がいるようだ.
  * 1行目に書く : Issue=要求である. どの要求を満たすためのコミットなのかは1行目に示すべき.
  * 3行目以降に書く : コミットメッセージ1行目だけでコミットの内容が分かるようにするべき. `refs #XXX`という, これだけでは意味の無い文字列を1行目に含めるのは良くない.

  どちらでも良いが, 私たちは1行目の冒頭に書くことにする.

  (例)
  ```
refs #XXX 変更の概要

変更の詳細
```

* コミット種別は書かない

  これを書くことによって役に立ったことはあまりない.





# プロジェクト
以下のように、ソースコードを置く

> src  
+-[solution for EV3]  
+-[solution for remote]  
bin  
doc