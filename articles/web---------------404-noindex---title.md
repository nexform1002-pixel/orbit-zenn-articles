---
title: "Web制作の納品前チェックを自動化：404・noindex残留・title重複・alt漏れを一括検査するPython設計"
emoji: "🛠️"
type: "tech"
topics: ["python", "web", "seo", "qa"]
published: true
---

# Web制作の納品前チェックを自動化：404・noindex残留・title重複・alt漏れを一括検査するPython設計

Webサイトの本番公開・クライアント納品直前に最もヒヤッとする事故が、**「テスト環境の `noindex` を外し忘れた」「下層ページが 404 のまま公開されていた」「複数ページで `title` がコピペ重複していた」** という見落としです。

本記事では、Python 標準ライブラリ（`urllib.request` + `html.parser` + `ipaddress`）だけで、公開URLリストから納品前チェック一覧CSVと日本語レポートを生成する設計ポイントを解説します。

## チェックすべき最小・最重要項目

1. **HTTP ステータス**: `404` / `5xx` / タイムアウトの検知
2. **noindex 残留**: `<meta name="robots" content="noindex">` だけでなく HTTP ヘッダーの `X-Robots-Tag: noindex` も確認
3. **title の未設定・ページ間重複**: テンプレートのコピペミスを横断検知
4. **description / canonical / og:image の設定漏れ**
5. **`h1` の個数異常（0件または複数）** と **`img` の `alt` 漏れ件数**

## Webツール化する際に必須の SSRF 防止

URL一覧を受け取ってサーバー側からクロールする仕組みを作る場合、必ず以下をブロックする必要があります。

- `http` / `https` 以外のスキーム（`file://`, `ftp://` など）
- `localhost` / `.local` / `.internal`
- プライベートIP・ループバック・リンクローカル（`127.0.0.1`, `169.254.169.254`, `192.168.x.x` 等）を DNS 解決結果も含めて検証し、`ip.is_global` でないアドレスを拒否

```python
import ipaddress
import socket
from urllib.parse import urlparse

def assert_public_url(url: str) -> str:
    p = urlparse(url.strip())
    if p.scheme not in ("http", "https") or not p.hostname:
        raise ValueError("Invalid URL")
    for info in socket.getaddrinfo(p.hostname, p.port or 443):
        ip = ipaddress.ip_address(info[4][0])
        if not ip.is_global:
            raise ValueError(f"Blocked non-global IP: {ip}")
    return url
```

## Excelで文字化けしないエビデンス出力

納品報告書としてそのまま渡せるよう、CSV は必ず **UTF-8（BOM付き / `utf-8-sig`）＋ CRLF** で出力し、サマリーと指摘表をまとめた Markdown レポートをセットで出力すると確認作業が一気に短縮できます。

## ブラウザでレポート出力イメージを試す

納品案件ごとにスポットで使えるよう、同一ドメイン最大50URLを一括検査して日本語エビデンスレポート＆CSVを出力するツール（1回500円買い切り）と、ブラウザ完結の無料デモを公開しています。

- [無料デモでチェック結果・日本語レポートを見る（送信ゼロ）](https://orbit-tools.com.co/p/PRJ-WEB-003/demo?utm_source=zenn&utm_medium=referral&utm_campaign=web_audit_01)
- [Web制作 納品前URL一括チェック＆日本語エビデンスレポート（詳細）](https://orbit-tools.com.co/p/PRJ-WEB-003/?utm_source=zenn&utm_medium=referral&utm_campaign=web_audit_01)
