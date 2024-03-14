# インストール / How to install Next-L Enju Leaf

* **開発者向けのインストール方法は、[[DevelopmentInstall]]を参照してください。**
* **[旧バージョンの1.3系のインストール方法は、マニュアルをごらんください。](https://next-l.github.io/manual/1.3/)**

## 必要なもの

* Unix系OSのシェル実行環境
    * Windowsをお使いの方は、[WSL2](https://docs.microsoft.com/ja-jp/windows/wsl/install)と[Ubuntu](https://apps.microsoft.com/store/detail/ubuntu/9PDXGNCFSCZV?hl=en-us&gl=US)か[Debian](https://apps.microsoft.com/store/detail/debian/9MSVKQC78PK6?hl=en-us&gl=US)をインストールしてください
    * macOSをお使いの方は、標準で「端末」(Terminal.app)が利用できます
* Git
* [Docker](https://docs.docker.com/engine/install/)
* [Docker Compose](https://docs.docker.com/compose/)
    * [Docker Desktop](https://www.docker.com/products/docker-desktop/)をインストールすると、DockerとDocker Composeが同時にインストールされます
    * WindowsでDocker Desktopをお使いの方は、["Use WSL 2 based engine"オプションを有効にしてください](https://docs.docker.com/desktop/windows/wsl/)

## インストール方法

以下の例は、Ubuntu・Debianでの操作を前提としています。

Unix系OSのシェルを開き、Gitをインストールします。

```sh
$ sudo apt-get update
$ sudo apt-get install git
```

ソースコードを取得します。

```sh
$ git clone -b 1.4 https://github.com/next-l/enju_leaf.git
```

初期設定ファイルを作成します。

```sh
$ cd enju_leaf
$ cp .env.template .env
$ docker compose build
$ echo SECRET_KEY_BASE=`docker compose run --rm web bundle exec rake secret` >> .env
```

データベースを作成し、初期データを投入します。
1.4系では以下のコマンドを実行してください。

```sh
$ docker compose up -d
$ docker compose run --rm web bundle exec rake db:create
$ docker compose run --rm web bundle exec rake db:migrate
$ docker compose run --rm web bundle exec rake db:seed
```

mainブランチ（開発版）では以下のコマンドを実行してください。

```sh
$ docker compose up -d
$ docker compose run --rm web bundle exec rails db:prepare
$ docker compose run --rm web yarn install
```

CSS・JavaScriptのビルドと、インデックスの更新を行った後、アプリケーションを停止します。

```sh
$ docker compose run --rm web bundle exec rake assets:precompile
$ docker compose run --rm web bundle exec rake sunspot:reindex
$ docker compose down
```

## アプリケーションの起動

```sh
$ docker compose up -d
```

上記のコマンドの実行が完了したら、Webブラウザで http://localhost:8080 にアクセスします。
初期ユーザ名は "enjuadmin", パスワードは "adminpassword" です。

## ログの出力

Ctrl + Cキーで出力を停止します。

```sh
$ docker compose logs -f web
```

## アプリケーションの停止

```sh
$ docker compose down
```

## コンソールの起動

```sh
$ docker compose run --rm web bundle exec rails c
```

## コンソールの終了

```
> exit
```

## 動作環境の設定

サーバ名などの動作環境の設定は、環境変数で行います。[[EnvironmentVariables]]をごらんください。

## 外部への公開

Enjuを実際に公開する際には、[外部への公開方法](https://github.com/next-l/enju_leaf/wiki/Production)をごらんください。

## バックアップ

[[Backup]]をごらんください。

## アプリケーションのアップデート

[[Update]]をごらんください。