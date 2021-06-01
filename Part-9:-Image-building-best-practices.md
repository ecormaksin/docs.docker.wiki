# イメージ構築のベストプラクティス

- イメージを作成したら、`docker scan`コマンドを実行して、脆弱性をスキャンするのは良いプラクティス
- Dockerは脆弱性のスキャニング サービスを提供するために [Snyk](http://snyk.io/) と提携している
- 新しく構築したイメージをコマンド ラインでスキャンするのと同様、新しくプッシュしたイメージを自動的にスキャンするように [Docker Hubで設定](https://docs.docker.com/docker-hub/vulnerability-scanning/) できる。そして、Docker HubでもDocker Desktopでもスキャン結果を見ることができる。