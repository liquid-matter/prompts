# 自分の街のGTA風3Dマップを作る（three.js + OpenStreetMap）

AIコーディングエージェントが、実在の街を車で走れる3Dマップにしてくれるプロンプトです。HTMLファイル1つ、サーバーもAPIキーも不要です。

[English](README.md) · [한국어](README.ko.md) · [すべてのプロンプト](../README.ja.md)

![完成したマップで走る東京、ソウル、ハリウッド](preview.jpg)

## プロンプト

`[YOUR LANDMARK]`を好きなランドマークに書き換えて、空のフォルダでエージェントに貼り付けます。

```text
Build one index.html: a realistic GTA-style 3D map of any town, that I can drive around.
- three.js from a CDN. No build step, no API keys. Must work when I double-click it.
- Search box: Nominatim finds the place, Overpass gives buildings, roads, water and parks 800 m around. Hills: AWS Terrarium tiles.
- Model [YOUR LANDMARK] in detail at its real spot.
- Car: CarConcept.glb from KhronosGroup/glTF-Sample-Assets, no logos. Arrow keys or touch, chase camera, stops at walls.
- Poly Haven sunset sky, asphalt and wall photos. Soft shadows, haze, puddles.
- Buildings with deep windows, shops and roof details. Trees, traffic.
- Round radar, M for full map, big place name. Credit OpenStreetMap and every asset.
Look at screenshots and keep fixing the worst thing.
```

ランドマークを東京タワーにして、このプロンプトだけをClaude Opus 5.6に一度貼り付けた結果です。37分かかりました。

![夕焼けの東京タワーのそばを走る画面と全体マップ](prompt-only.jpg)

最初の画像に近づけるには、[details.txt](details.txt)も渡してください。素材のリンク、ライセンス、光・道路・建物の作り方が書いてあります。

## 動かす

Chromeで`index.html`を開いて、街の名前を入力します。矢印キーで運転、Mで全体マップ。地図データと素材の取得にインターネットが必要です。

## 公開する

`index.html`をGitHubリポジトリに置いて、**Settings → Pages**をオンにします。ほかの静的ホスティングでも動きます。ページの出典表示は残してください。

## 知っておくこと

- 最初の画像の結果は、Claude Opus 5.6とプロンプトを3往復して約100分かかりました。`details.txt`はその作業をまとめたものです。
- 道、建物の輪郭、丘は実際のデータです。建物の見た目と多くの高さは推測です。
- 無料の地図サーバーはみんなで使うものです。検索は一か所ずつ。アクセスの多いサイトでは、自分の地図データサーバーを使ってください。
- Rockstar Games、Take-Twoとは関係ありません。

## 出典

地図: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)（ODbL）。地形: Mapzen、AWS。車: Eric Chadwick / Darmstadt Graphics Group（CC BY 4.0、改変あり）。空と素材: [Poly Haven](https://polyhaven.com)（CC0）。
