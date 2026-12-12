---
title: "サーバー送信ゼロで入れ子JSONをドット記法CSVへ展開＋重複キー検知するブラウザJavaScript実装"
emoji: "🛠️"
type: "tech"
topics: ["javascript", "json", "csv", "frontend", "excel"]
published: true
---

機密性の高い商品マスタやAPIレスポンスのJSONをExcel用CSVへ変換したいとき、外部サーバーへ送信せずにブラウザ内だけで処理できればセキュリティ面のハードルが一気に下がります。

ただし `JSON.parse()` は同一オブジェクト内の重複キー（例：`{"price": 1980, "price": 2200}`）をエラーにせず後勝ちで黙って上書きしてしまうため、パース前の軽量チェックを挟むのが実務では重要です。

## 1. 入れ子オブジェクトをドット記法でフラット化する

```javascript
function flattenObject(obj, prefix = "", out = {}) {
  for (const [k, v] of Object.entries(obj)) {
    const key = prefix ? `${prefix}.${k}` : k;
    if (v !== null && typeof v === "object" && !Array.isArray(v)) {
      flattenObject(v, key, out);
    } else if (Array.isArray(v)) {
      out[key] = JSON.stringify(v);
    } else {
      out[key] = v === null ? "" : v;
    }
  }
  return out;
}
```

## 2. BOM付きUTF-8 CSVとして即時ダウンロードさせる

`new Blob(["﻿" + csvText], { type: "text/csv;charset=utf-8;" })` を使うことで、日本のExcelで開いても日本語が文字化けしません。

---

### ブラウザ内完結で試せる無料ツール（先頭30件まで無料DL・送信ゼロ）

上記ロジックに重複キー警告・型混在チェック・先頭ゼロ保持確認を加えた無料ツールを公開しています（最大2,000件の全件変換＋検証レポートは1回200円買い切り）。

- 無料ツールを開く：https://orbit-tools.com.co/tools/nested-json-flatten-csv-browser?utm_source=zenn&utm_medium=referral&utm_campaign=json_flatten_js_01
- 詳細ページ：https://orbit-tools.com.co/p/PRJ-JSON-002/?utm_source=zenn&utm_medium=referral&utm_campaign=json_flatten_js_01
