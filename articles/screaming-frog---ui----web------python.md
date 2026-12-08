---
title: "Screaming Frogの英語UIがつらいWeb制作者向け：Python標準ライブラリで作る日本語納品前チェックレポート"
emoji: "🛠️"
type: "tech"
topics: ["python", "seo", "web", "qa"]
published: true
---

# Screaming Frogの英語UIがつらいWeb制作者向け：Python標準ライブラリで作る日本語納品前チェックレポート

Web制作の公開・納品直前チェックで定番の Screaming Frog SEO Spider は強力ですが、**UIが完全英語で日本語化できず**、さらにクライアント提出用の日本語サマリーを作るにはエクスポート後のCSV加工が必要です。

本記事では、Python標準ライブラリ（`urllib.request` + `html.parser` + `concurrent.futures`）だけで、公開URLリストから **404・`noindex`（HTMLタグ＋HTTP `X-Robots-Tag` ヘッダー両方）・`title` 重複・OGP・`alt` 漏れ** を並列検査し、Excelで文字化けしない UTF-8 BOM付 CSV と日本語Markdownレポートを生成する実務設計を解説します。

## なぜ `X-Robots-Tag` ヘッダーまで見る必要があるのか

ステージング環境から本番へ移行した際、HTML内の `<meta name="robots" content="noindex">` は消したのに、**Nginx / Apache / Caddy 側の `X-Robots-Tag: noindex` ヘッダーが消し忘れられている** ケースがあります。

```python
import urllib.request

def fetch_status_and_robots(url: str) -> tuple[int, str, str]:
    req = urllib.request.Request(url, headers={"User-Agent": "AuditBot/1.0"})
    with urllib.request.urlopen(req, timeout=8.0) as resp:
        x_robots = resp.headers.get("X-Robots-Tag", "")
        html_text = resp.read(1_500_000).decode("utf-8", errors="replace")
        return int(resp.status), x_robots, html_text
```

## 50URLを安全・高速に回すポイント
- `ThreadPoolExecutor(max_workers=5)` で並列取得し、`pool.map` で入力URL順を維持する
- `charset` 判定（UTF-8 → CP932フォールバック）を入れてShift-JISの日本語サイトでも `<title>` 文字化けを防ぐ
- 出力CSVは `utf-8-sig` + `CRLF` にしてWindows版Excelの文字化けを防ぐ

## ブラウザだけで日本語レポートの仕上がりを確認する

案件ごとにスクリプトを回す手間を省きたい方向けに、同一ドメイン最大50URLを一括検査して日本語レポート＋Excel用CSVを即納品するワンコインツール（500円税込・買い切り）と、ブラウザ完結の無料デモを公開しています。

- [無料デモで日本語レポート出力を確認する（登録不要・送信ゼロ）](https://orbit-tools.com.co/p/PRJ-WEB-003/demo?utm_source=zenn&utm_medium=referral&utm_campaign=sf_alt_zenn_01)
- [Web制作 納品前URL一括チェック＆日本語エビデンスレポート（詳細）](https://orbit-tools.com.co/p/PRJ-WEB-003/?utm_source=zenn&utm_medium=referral&utm_campaign=sf_alt_zenn_01)
