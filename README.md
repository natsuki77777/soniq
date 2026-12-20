# SONIQ

音楽をグラフィックにするサイトです。声・楽譜・顔と手の動きから、楽器のグラフィックが黒い画面に現れ、演奏全体が1枚の作品と動画になります。

- 01 SOUND：マイクの音からグラフィック
- 02 SHEET：楽譜（MusicXML・MIDI・ABC・画像・PDF）からグラフィック・スコア・動画・3D
- 03 PERFORM：カメラで顔と手を使って演奏

## 公開のしかた（GitHub Pages）
1. このフォルダの中身をリポジトリにそのまま置く（`ai/` フォルダも含める）
2. リポジトリの Settings → Pages → Branch を `main`・`/ (root)` にして Save
3. 数分後に `https://<ユーザー名>.github.io/<リポジトリ名>/` で開けます

## メモ
- `index.html` が本体です。`ai/` には、楽譜の画像を読む AI のモデルが 20MB ずつに分けて入っています（画像・PDF の楽譜を読む時だけ読み込みます）。
- 画像の楽譜を AI で読む機能は Chrome / Edge で動きます。`index.html` を直接ファイルで開いた時は AI を使わない読み方になります。
- 楽譜画像の読み取りには homr（AGPL-3.0, https://github.com/liebharc/homr ）のモデルを使っています。
