# S3の設定を追加する方法

Next-L EnjuをHerokuで動作させる場合には、ファイルのエクスポートやインポートにおいてAmazon S3サービスを使用します。
Enju Leaf 1.1.0 rc18 から、このS3環境でのファイル操作に対応するようになりました。

ここでは、HerokuおよびAmazon Web Services (AWS)の環境において、これらの設定を行う手順について説明します。

なお、以下ではAWSへのアカウント作成や課金、認証設定等は完了していることを前提とします。

## AWS S3のバケットを作成する

AWSのコンソールにアクセスし、S3サービスのページを開きます。

「バケットを作成」ボタンを押し、バケットを作成します。
「バケット名」として識別可能な文字列を指定します。
ここでは仮に「enju」という名称のバケットを作成することとします。
「リージョン」はHeroku上の環境とあわせるようにしてください。通常では「US Standard」を選ぶとよいでしょう。
「作成」ボタンを押すと、バケットが作成されます。

## AWSアクセスキーを設定する

AWSコンソールにアクセスし、「認証情報」からセキュリティ認証情報のページに移動して、アクセスキーを作ります。
「新しいアクセスキーの作成」ボタンをクリックします。

「アクセスキーは正常に作成されました。」とのメッセージが表示されたら、「キーファイルのダウンロード」ボタンを押し、キー情報を取得します。
キーファイルの内容は以下のような書式になっているのメモしておきます。

```
AWSAccessKeyId=xxxxxxxxxxxxxxxxxxxx
AWSSecretKey=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

## Herokuにおける設定追加

上記で設定したAWSキーおよびS3バケットを指定します。

```
heroku config:set ENJU_STORAGE=s3 \
	S3_BUCKET_NAME=enju \
	AWS_ACCESS_KEY_ID=xxxxxxxxxxxxxxxxxxxx \
	AWS_SECRET_ACCESS_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

最後に、Herokuサーバを再起動します。

```
heroku restart
```

