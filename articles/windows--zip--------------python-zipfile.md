---
title: "Windows標準ZIPの日本語ファイル名文字化けをPython zipfileで安全に復元する実装メモ"
emoji: "🛠️"
type: "tech"
topics: ["python", "zip", "windows", "文字コード", "ec"]
published: true
---

Windowsのエクスプローラーで「送る → 圧縮（zip形式）フォルダー」で作られたZIPファイルをLinuxサーバー上のPython `zipfile` で展開すると、日本語ファイル名が文字化けすることがよくあります。

原因は、Windows標準ZIPがUTF-8フラグ（`flag_bits & 0x800`）を立てずに `cp932`（Shift-JIS）バイト列をそのまま格納し、Python `zipfile` がそれを `cp437` としてデコードしてしまうためです。

## 安全に元の日本語ファイル名を復元するヘルパー

```python
import zipfile

def decode_zip_filename(info: zipfile.ZipInfo) -> str:
    # UTF-8フラグ (0x800) が立っていればそのまま
    if info.flag_bits & 0x800:
        return info.filename
    try:
        return info.filename.encode("cp437").decode("cp932")
    except (UnicodeEncodeError, UnicodeDecodeError):
        return info.filename
```

あわせて、ZIP展開時は必ずパストラバーサル（`../` や絶対パス）と暗号化ZIP（`flag_bits & 0x1`）、およびMac特有の `__MACOSX/` ゴミファイルを除外しておくと本番バッチで事故を防げます。

---

### EC商品画像ZIPの一括整形ツール（3枚まで無料・最大50枚ZIP ¥200）

このWindows日本語ZIP対応を組み込んだEC商品画像一括整形ツール（正方形＋白余白・2MB以下圧縮・EXIF削除・SKU連番リネーム＋対応表レポート）を公開しています。

- 無料ツール（3枚まで送信ゼロ）：https://orbit-tools.com.co/p/PRJ-IMG-003/demo?utm_source=zenn&utm_medium=referral&utm_campaign=win_zip_cp932_01
- 詳細ページ：https://orbit-tools.com.co/p/PRJ-IMG-003/?utm_source=zenn&utm_medium=referral&utm_campaign=win_zip_cp932_01
