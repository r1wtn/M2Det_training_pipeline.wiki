## Dockerとは
* １台のPC上で複数のゲストOSを動かしたい、Linux限定、１コンテナ１アプリ限定ならもっともっと早く動かせるよね、の思想の元に作られたアプリのコンテナ化のためのツール
* Linuxコンテナと違い、１コンテナ１アプリケーションとし、直接アプリケーションを起動する。
## Dockerfile
### dockerfileに何を書くか
dockerfileの目的はイメージを作成すること。開発時にほとんど変更することがないベースの環境を整えることが目的になる。  
例えばdjnagoを使って開発する場合、コンテナの起動時にいちいちpip installするのはナンセンスなので、必要なモジュールをあらかじめ全てインストールしたイメージを用意しておき、実装内容はコンテナ起動時にマウントして反映させる、という使い方がベスト。
## docker-compseとは
* コンテナオーケストレーションツール
* コンテナ間に仮想ネットワークを作成し、コンテナ間のデータのやりとりなどを可能にする。
* 他にも同一コンテナを複製して負荷分散したりと、玄人っぽいこともできる。
* ちなみに１つの物理サーバ内でのオーケストレーションには対応しているが、マルチサーバになると無理。これに対応しているのが kubernetes。
* kubernetesはぜひ調べてみて欲しい！機械学習のワークフローをkubernetesで管理するkubeflowは激アツ。いつか導入したい。。。
## docker基本コマンド
```
# imageの確認
$ docker image ls

# imageの削除
$ docker image rm <image_id>

# containerの確認
$ docker container ls

# 停止したコンテナも含めた確認
$ docker container ls -a

# コンテナの削除
$ docker container rm <container_id>

# 起動中のコンテナに入る
$ docker exec -it <container_id> /bin/bash

# 起動中のコンテナのエラーログを確認する
$ docker logs <container_id>

# 起動中の仮想ネットワークを確認する
$ docker network ls

# ネットワークの情報を詳しくみる
$ docker network inspect <network_id>
```
## docker-compose 基本コマンド
```
# docker-compose.ymlで定義したdockerfileをビルドする。
$ docker-compose build

# ビルドしたイメージをdocker-composeのルールにしたがって起動する。
# この時、ローカルからのvolumeのマウントや、コンテナ間ネットワークが形成される。
$ docker-compose up -d

# ローカルで変更した実装内容を反映させる。
$ docker-compose restart

# コンテナとネットワークを削除する。
$ docker-compse down

# compose で起動したコンテナの全てのログを確認する
$ docker-compose logs
```