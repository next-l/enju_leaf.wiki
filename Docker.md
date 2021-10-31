```sh
$ git clone https://github.com/next-l/enju_leaf.git
$ cd enju_leaf
$ git checkout docker-1.3
$ cp .env.template .env
$ docker-compose build
$ docker-compose up -d
$ docker-compose run web rake db:create
$ docker-compose run web rake db:migrate
$ docker-compose run web rake enju_leaf:setup
$ docker-compose run web rake db:seed
```

上記のコマンドの実行が完了したら、Webブラウザで http://localhost:3000 にアクセスします。