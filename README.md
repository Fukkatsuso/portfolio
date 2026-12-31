# portfolio

[![Deploy](https://github.com/Fukkatsuso/portfolio/workflows/Deploy/badge.svg)](https://github.com/Fukkatsuso/portfolio/actions?query=workflow%3ADeploy)

[Hugo](https://gohugo.io/) 製のポートフォリオサイト。
GitHub Pages で公開している。

## ローカル立ち上げ

```sh
docker compose up
```

http://localhost:1313/portfolio/ を開く。

## 公開する

master にマージすると GitHub Actions の deploy workflow が走る。

それとは別に、ブログの新着を反映するために週 1 回 deploy workflow が走っている。

## コンテンツの更新

本文は [content/_index.md](content/_index.md) の 1 枚。
経歴と実績は、新しいものを上に足す。

「最近書いたブログ」は、ビルド時に[ブログ](https://blog.fukkatsuso.com/)の RSS から自動で入る。
