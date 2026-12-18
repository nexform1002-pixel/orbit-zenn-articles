---
title: "Excelで先頭ゼロのSKU・JANコードが消える問題をJSON→CSV変換パイプライン側で防ぐチェック設計"
emoji: "🛠️"
type: "tech"
topics: ["csv", "json", "excel", "python", "データ処理"]
published: true
---

ECの商品マスタでは `00123` や `0490123456789` のように先頭がゼロで始まるコードが頻繁に登場します。JSONからCSVへ変換する処理で数値型へ誤変換してしまうと、後続のモール取り込みで別商品扱いになる事故が起きます。

## パイプライン側で入れておくべき最小QAチェック

1. **変換前後のレコード件数完全一致**
2. **先頭ゼロ文字列セル（`^0\d+$`）の件数を変換前後で照合**
3. **同一カラム内の型混在（`int` と `str` の混在など）を検知してレポート出力**
4. **出力は必ず UTF-8（BOM付・`utf-8-sig`）＋ CRLF**

---

### ブラウザ内で試せる無料ツール（先頭30件まで無料DL・送信ゼロ）

同じ検証ロジックを組み込んだ無料JSON→CSV変換ツール（最大2,000件一括は1回200円買い切り）を公開しています。

- 無料ツールを開く：https://orbit-tools.com.co/tools/json-leading-zero-sku-csv-safe?utm_source=zenn&utm_medium=referral&utm_campaign=json_sku_zero_01
