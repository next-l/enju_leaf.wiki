Git, [Docker](https://docs.docker.com/engine/install/), [Docker Compose](https://docs.docker.com/compose/cli-command/)のインストールが必要です。
Windows, macOSをお使いの方は[GitHub Desktop](https://desktop.github.com)と[Docker Desktop](https://www.docker.com/products/docker-desktop/)をインストールするのが簡単です。

```sh
$ git clone -b main https://github.com/next-l/enju_leaf.git
$ cd enju_leaf
$ cp .env.template .env
$ docker-compose build
$ docker-compose up -d
$ docker-compose run --rm web rake db:create
$ docker-compose run --rm web rake db:migrate
$ docker-compose run --rm web rake enju_leaf:setup
$ docker-compose run --rm web rake db:seed
```

上記のコマンドの実行が完了したら、Webブラウザで http://localhost:3000 にアクセスします。