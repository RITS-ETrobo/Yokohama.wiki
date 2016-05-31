# 日時/場所/参加者
* 日時 : 2016/05/31 17:30-19:15
* 場所 : 大森事業所
* 参加 : [@masanori1102](/masanori1102), [@masaYajima](/masaYajima)

# 打ち合わせ
## 状況
### Iteration
会議開催日と次のイテレーションへの参照を記載する

* [今](../milestones/Iteration05(2016)
* [次](../milestones/Iteration06(2016)

### Branches
[Network](../network)

## 確認
### レビュー
[実機確認 : なしを含む](../labels/review) : #536, #548 Merged

# 議事録
1. 2016/06/12までの進め方
  * 定期的な打ち合わせを大森でおこなう
  * 技術教育への参加とレポート作成
  * `hrp2/sdk/workspace/hackEV`への機能の追加
  * [ETロボコン2015参戦記>メンバーインタビュー](http://jrits.co.jp/etrobo/2015/interview/guarana_ex.html)を基にした、走行シナリオ案の策定
1. 報告書
  * 指示語を無くしましょう
  * 正しい条件で伝わる文章を書きましょう
1. 他プロジェクトから機能をポーティングする
  * `while (1)`ループの中身は、評価できるように別関数にする
  * コメントは、`hackEV`プロジェクトを参考にDoxygen形式で書く

# アクションアイテム
* [@masanori1102](/masanori1102)
  * 2016/05/31
    * [#538](../issues/538) : 参加登録する
    * [#412](../issues/412) : HTMLファイルを更新する
  * 2016/06/01
    * [#5xx](../issues/5xx) : `hackEV`をリファクタリングする
  * 2016/06/03希望
    * [#5xx](../issues/5xx) : `ev3way-cpp`を`hackEV`にポーティングする
* [@masaYajima](/masaYajima)
  * 2016/06/03希望
    * [#531](../issues/531) : 正しく理解する
    * [#440](../issues/440) : 正しく理解する
    * [#417](../issues/417) : 確認し、修正が必要な箇所には、`**要修正**`と記載する
    * [#5xx](../issues/5xx) : `gyroboy`を`hackEV`にポーティングする
