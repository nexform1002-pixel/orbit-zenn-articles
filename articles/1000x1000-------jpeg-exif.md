---
title: "サーバー送信ゼロで商品画像を1000x1000正方形＋白余白JPEG・EXIF削除するブラウザCanvas実装パターン"
emoji: "🛠️"
type: "tech"
topics: ["javascript", "canvas", "ec", "画像処理", "frontend"]
published: true
---

ECサイトの商品画像を「切り抜かずに正方形＋白余白」へ統一したいケースでは、サーバーに画像をアップロードしなくてもブラウザの `<canvas>` APIだけで高速に処理できます。

しかも Canvas へ再描画して `toDataURL("image/jpeg", 0.88)` で書き出すだけで、元のJPEGに含まれていた **EXIF / GPS位置情報も自然にすべて除去** できるのが大きなメリットです。

## 実装コア（縦横比維持＋中央配置＋白余白パディング）

```javascript
function toSquareWhiteJpeg(img, size = 1000, quality = 0.88) {
  const canvas = document.createElement("canvas");
  canvas.width = size;
  canvas.height = size;
  const ctx = canvas.getContext("2d");

  // 透過PNG対策：先に白で塗りつぶす
  ctx.fillStyle = "#ffffff";
  ctx.fillRect(0, 0, size, size);

  const scale = Math.min(size / img.width, size / img.height);
  const w = Math.round(img.width * scale);
  const h = Math.round(img.height * scale);
  const x = Math.floor((size - w) / 2);
  const y = Math.floor((size - h) / 2);

  ctx.drawImage(img, x, y, w, h);
  return canvas.toDataURL("image/jpeg", quality);
}
```

## 実務での注意点

- **透過PNGの黒潰れ防止**：`drawImage` の前に必ず `#ffffff` でキャンバス全体を塗りつぶす。
- **大量画像（数十枚）やZIP一括処理**：ブラウザメモリ負荷やWindows Shift-JIS ZIPファイル名の文字化け対策、SKU連番リネーム＋対応表レポート出力まで行う場合はサーバー側（Python Pillow）での一括処理が安定します。

---

### ブラウザ内完結でそのまま使える無料デモ（3枚まで無料DL）

上記Canvasロジックを組み込んだ無料ツール（3枚まで送信ゼロで無料DL、最大50枚ZIP一括＋SKU連番・対応表レポートは1回200円買い切り）を公開しています。

- 無料ツールを開く：https://orbit-tools.com.co/p/PRJ-IMG-003/demo?utm_source=zenn&utm_medium=referral&utm_campaign=img_canvas_exif_01
- 詳細ページ：https://orbit-tools.com.co/p/PRJ-IMG-003/?utm_source=zenn&utm_medium=referral&utm_campaign=img_canvas_exif_01
