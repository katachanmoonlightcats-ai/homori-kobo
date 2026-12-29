# ハモリ工房

歌の音声や動画から、声のハモリを作るWebアプリです。音声はアップロードされず、使う人の端末の中で処理します。

## 公開のしかた（GitHub Pages）
1. GitHubで新しいリポジトリを作る（無料プランは Public）
2. 「Add file」→「Upload files」で、このフォルダの中の4ファイルをすべてアップロードして Commit
3. Settings → Pages → Source を「Deploy from a branch」、Branch を「main」「/(root)」にして Save
4. 数分後に表示されるURLを、使ってほしい人に送る

## 使う人へ
- パソコンのChromeがおすすめです。伴奏入りの曲は数分以上かかります
- 自分が使ってよい音源で使ってください

## 利用しているもの
- 歌声分離モデル: UVR_MDXNET_9482（Ultimate Vocal Remover）
- Rubber Band Library（rubberband-wasm、GPLv2。このアプリもGPLv2で公開してください）
- onnxruntime-web / lamejs / mp4-muxer / mp4box（CDNから読み込み）
