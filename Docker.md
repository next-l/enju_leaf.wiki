Git, Docker, Docker Composeのインストールが必要です。
Windows, macOSの方は[Docker Desktop](https://www.docker.com/products/docker-desktop/)をインストールしてください。

```sh
$ git clone -b main https://github.com/next-l/enju_leaf.git
$ cd enju_leaf
$ cp .env.template .env
$ docker-compose build
$ docker-compose up -d
$ docker-compose run web rake db:create
$ docker-compose run web rake db:migrate
$ docker-compose run web rake enju_leaf:setup
$ docker-compose run web rake db:seed
```

上記のコマンドの実行が完了したら、Webブラウザで http://localhost:3000 にアクセスします。