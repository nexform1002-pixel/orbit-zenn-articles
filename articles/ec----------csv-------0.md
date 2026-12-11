---
title: "EC移行で詰まりやすい「CSV文字化け・先頭0落ち・重複行」をブラウザ内だけで安全に直す設計メモ"
emoji: "🛠️"
type: "tech"
topics: ["csv", "excel", "javascript", "ec", "データ処理"]
published: true
---

BASE・楽天・ShopifyなどのEC運営現場でCSVを扱うとき、最も事故が多いのが「確認のためにExcelで開いてそのまま上書き保存してしまう」操作です。

Excelは標準で数値を自動解釈するため、JANコードや商品管理番号の先頭ゼロ（`00123`）が欠落したり、UTF-8（BOMなし）が文字化けしたりします。

## ブラウザ完結で非破壊クレンジングする設計ポイント

1. **BOM付きUTF-8出力を徹底する**
   - ダウンロード用の `Blob` を生成する際、先頭に `"﻿"` を付与することで、日本のExcelでそのまま開いても文字化けしないCSVになります。
2. **重複削除は「全列完全一致」と「空行」に限定する**
   - 特定キーだけの自動マージは意図しないデータ消失を招くため、非破壊を優先して全列完全一致の重複行と空行のみを安全に除去します。
3. **文字変換・数値丸めを一切行わない**
   - すべてのセルを文字列として扱い、先頭ゼロ・日付・小数点をそのまま維持します。

```javascript
function downloadExcelSafeCsv(csvText, filename) {
  const blob = new Blob(["﻿" + csvText], { type: "text/csv;charset=utf-8;" });
  const a = document.createElement("a");
  a.href = URL.createObjectURL(blob);
  a.download = filename;
  a.click();
}
```

---

### ブラウザ内完結の無料CSV修復ツール（先頭50行まで無料DL・送信ゼロ）

実データで試せるブラウザ完結版（先頭50行まで送信ゼロで無料DL、最大50,000行の一括修復＋7項目QAレポートは1回200円買い切り）を公開しています。

- 無料ツールを開く：https://orbit-tools.com.co/p/PRJ-CSV-001/demo?utm_source=zenn&utm_medium=referral&utm_campaign=csv_browser_clean_01
- 詳細ページ：https://orbit-tools.com.co/p/PRJ-CSV-001/?utm_source=zenn&utm_medium=referral&utm_campaign=csv_browser_clean_01
