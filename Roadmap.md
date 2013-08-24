今後の製作予定です。

## Version 1.1 （2012年5月〜6月を予定）

### 本体
* <s>動作にRuby 1.9.2以上を必要とする</s>（作業済み）
* 利用者の個人情報管理を別アプリケーションに分離。<s>現在のUserモデルとPatronモデルの関連は削除</s>（作業済み）
* <s>動作にSolr 3.5以上を必要とする。Solrのクエリパーサを、luceneからedismaxに変更する</s> （作業済み、1.0.5で変更）
* <s>Ruby on Railsを3.2系に更新</s> （作業済み、1.0.5で変更）
* <s>Ruby on RailsのAsset pipelineを有効にする</s> （作業済み）
* <s>編者の入力画面を、著者の入力画面に統合する。Realizeモデルは使用しない</s> （方針撤回）
* TSVでの資料インポートについて、TSVのフォーマットを変更する。具体的には、「著」「訳」「画」「編」「監修」を指定するための入力規則を変更する
* <s>資料としてアップロードしたファイルからのテキスト抽出に、[Apache Tika](http://tika.apache.org/)を使用する</s> （作業済み）
* <s>デフォルトで使用するデータベースをSQLite3に変更</s> （作業済み）
* 受入ワークフローの改善
* <s>多言語表示のための入力書式をYAMLに変更。"ja:日本語の文章"ではなく、"ja: 日本語の文章"とする（キーの前にスペースを含める）必要がある</s> （作業済み）

## Version 1.2 以降 （リリース日未定）

[IssuesのMilestone](https://github.com/nabeta/enju_leaf/issues?sort=created&direction=desc&state=open&page=1&milestone=2)を参照のこと。