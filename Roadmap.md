今後の製作予定です。

## Version 1.2

最初のベータ版は2014年夏を予定しています。

* 依存ライブラリの変更

| 用途 | 1.1 | 1.1.1? | 1.2 | 作業状況 |
|-----------|------------|------------|------------|------------|
| Rails | 3.2 | 4.1/4.2? | 4.1/4.2? | 完了 |
| 検索 | [sunspot](https://github.com/sunspot/sunspot) | sunspot | [elasticsearch-rails](https://github.com/elasticsearch/elasticsearch-rails) | Manifestationのみほぼ完了 |
| 認可管理 | <s>[cancancan](https://github.com/CanCanCommunity/cancancan)</s> ← pundit に移行| pundit | [pundit](https://github.com/elabs/pundit) | 完了 |
| 状態遷移 | <s>[state_machine](https://github.com/pluginaweek/state_machine)</s> ← statesman に移行| statesman | [statesman](https://github.com/gocardless/statesman) | 完了 |
| ファイル添付 | [paperclip](https://github.com/thoughtbot/paperclip) | paperclip | <s>[dragonfly](https://github.com/markevans/dragonfly)</s> | <s>移行は未決定</s> 移行見送り |
| モバイル画面振り分け| [mobylette](https://github.com/tscolari/mobylette) | Rails本体で対応 | Rails本体で対応 | 完了 |

* 一部のモジュールを別アプリケーションとして切り出し
 * enju_bookmark
 * enju_question

その他は[IssuesのMilestone](https://github.com/nabeta/enju_leaf/issues?sort=created&direction=desc&state=open&page=1&milestone=2)を参照のこと。

## Version 1.1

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