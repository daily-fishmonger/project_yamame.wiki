# club_vue製作ゲーム仕様書

**目次**

- ゲームタイトル
- キャラクター
- ストーリー
- 画面構成
- 機能要件
- 非機能要件

## ゲームタイトル
**魚屋の日常**

## キャラクター
- 魚屋のおじさん
- クロアシネコ
- ヤマメ

## ストーリー
魚屋のおじさんがある軌跡に沿って放ってくるヤマメをクロアシネコが食べに行く

## [画面構成](https://github.com/daily-fishmonger/project_yamame/issues/6)

|画面遷移図|LOADING画面|START画面|PLAYING画面|PAUSEモーダル|RESULT画面|
|---|---|---|---|---|---|
|<img src="https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/436259/8b952047-ca61-b1a3-022e-c6e8ab81ebe9.png" width="500">|<img src="https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/436259/92bba3b6-2e26-cb03-b54d-56f5f60e4ae0.png" width="160">|<img src="https://user-images.githubusercontent.com/28529274/108503076-1f25ed80-72f7-11eb-91dc-52d789a63811.png" width="160">|<img src="https://user-images.githubusercontent.com/28529274/108503269-6d3af100-72f7-11eb-91bb-65bcafc4e2c4.png" width="160">|<img src="https://user-images.githubusercontent.com/28529274/108503382-a5423400-72f7-11eb-8af0-6df85422a7f1.png" width="160">|<img src="https://user-images.githubusercontent.com/28529274/108503507-d7ec2c80-72f7-11eb-95fe-391c80e475a4.png" width="160">|

## 機能要件
### 操作方法
タップorクリックした箇所まで直線的に移動する

### 当たり判定
クロアシネコがヤマメに(1px単位で)接触した時点で当たりとする

### 制限時間
ゲームの終了はライフ機能を用いず制限時間のみで確定する

### [弾幕](https://github.com/daily-fishmonger/project_yamame/issues/4)
以下の軌跡が候補に上がっている
- サイクロイド
- アステロイド曲線
- カージオイド曲線
- 対数螺旋
- リサージュ図形
- レムニスケート
- インボリュート曲線
- https://mathtrain.jp/sevencurve

### [スコア定義](https://github.com/shinonome-inc/project_yamame/issues/5)
**検討中**

### [フィーバータイム](https://github.com/shinonome-inc/project_yamame/issues/8)
**検討中**

## 非機能要件

### デザイン要件

| 項目 | 内容 |
|:-:|:-:|
| テーマカラー | #96C3ED |
| [ロゴ](https://github.com/daily-fishmonger/project_yamame/issues/3) | 作成中 |
| フォント | [DotGothic16](https://github.com/daily-fishmonger/project_yamame/issues/7) |

### ホスト先
**Netlify**
