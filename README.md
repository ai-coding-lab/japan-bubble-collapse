# japan-bubble-collapse

国土交通省の公式地価公示データを使い、2025年版に含まれる同一標準地の `1990年平均価格` と `2025年平均価格` を都道府県別に比較して崩落アニメーション化した縦長ビジュアライゼーションです。

## Quick Start

```bash
docker compose up --build
```

`http://localhost:8887` で確認できます。

## Notes

- 地図形状は repo 内の既存 `japan-simple.geojson` を再利用
- 地価データは `japan-land-price-map/data/L01-25_GML.zip` に含まれる公式DBFを使用
- 比較対象は、2025年版データ内で `1990年` と `2025年` の両方の価格が存在する同一標準地 `5,494地点`
- 描画上は対数スケールで高さを圧縮しているが、元値は実際の円/㎡データ
