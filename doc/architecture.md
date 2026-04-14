# japan-bubble-collapse アーキテクチャ

## ディレクトリ構成

```text
japan-bubble-collapse/
├── PROMPT.md
├── README.md
├── CONVERSATION.md
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── doc/
│   └── architecture.md
└── src/
    ├── index.html
    ├── summary.html
    ├── narration-script.json
    └── data/
        ├── bubble-prefectures.json
        └── japan-simple.geojson
```

## 使用ライブラリ

| ライブラリ | バージョン | 用途 |
|-----------|-----------|------|
| Vanilla JS | ES2020 | アニメーション制御、GeoJSON処理、HUD更新 |
| Canvas 2D API | ブラウザ標準 | 日本地図、疑似3Dタワー、パーティクル描画 |
| nginx:alpine | latest | 静的ファイル配信 |

## コンテナレベルのデータフロー

```mermaid
graph LR
    Browser -->|HTTP GET :8887| Nginx
    Nginx -->|index.html / summary.html / JSON / GeoJSON| Browser
    Browser -->|Canvas render| Screen
```

## モジュールレベルのデータフロー

```mermaid
graph TD
    A[L01-25_GML.zip 由来の集計JSON] --> B[mergePrefectureMetrics]
    C[japan-simple.geojson] --> D[fitProjection]
    D --> E[buildPrefectureShapes]
    B --> F[buildTowers]
    E --> F
    F --> G[requestAnimationFrame loop]
    G --> H[drawMapBase]
    G --> I[drawTowers]
    G --> J[updateParticles]
    G --> K[updateHudAndRanking]
    G --> L[loop / replay]
```

## 設計メモ

- 都道府県ポリゴンは軽量 GeoJSON をロードし、独自の線形投影で Canvas 座標へ変換する
- `bubble-prefectures.json` は国土交通省「地価公示」2025年版 DBF の同一標準地だけを使い、`1990 / 1992 / 1997 / 2008 / 2011 / 2025` の都道府県平均へ集計したもの
- 描画高さは実額のままだとレンジ差が大きすぎるため、平均価格の対数値を線形変換している
- 地図直下にはイベント字幕を常時出し、各ステップで何が起きた年かを短文で説明する
- 崩壊は物理エンジンではなく、塔の高さ減衰・時間差崩落・衝撃波・粉塵の組み合わせで「重量感」を表現する
