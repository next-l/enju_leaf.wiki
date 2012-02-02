今後の製作予定です。

## Version 1.1 （2012年2月〜3月を予定）

### 本体
* 動作にSolr 3.5以上を必要とする。Solrのクエリパーサを、luceneからedismaxに変更する
* Ruby on Railsを3.2系に更新
* Ruby on RailsのAsset pipelineを有効にする
* 編者の入力画面を、著者の入力画面に統合する。Realizeモデルは使用しない
* TSVでの資料インポートについて、TSVのフォーマットを変更する。具体的には、「著」「訳」「画」「編」「監修」を指定するための入力規則を変更する
* 資料としてアップロードしたファイルからのテキスト抽出に、[Apache Tika](http://tika.apache.org/)を使用する

## Version 1.2 以降 （リリース日未定）

### 貸出・返却
* SIP2対応
 * サーバも用意
* NCIP対応
