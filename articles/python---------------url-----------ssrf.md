---
title: "Python標準ライブラリで同一ドメインのURLを安全に自動収集する（SSRF防御＋sitemap.xml＋HTMLリンク抽出）"
emoji: "🛠️"
type: "tech"
topics: ["python", "security", "seo", "crawler", "web開発"]
published: true
---

Webサイトの診断ツールで「トップページのURLを1つ入力するだけで配下の主要ページを自動収集したい」という要件は多いですが、外部URLを受け取るサーバー側クロールでは **SSRF（Server-Side Request Forgery）対策** が必須です。

## 安全に同一ドメインURLを収集する3つのルール

1. **DNS解決後の全IPを `ipaddress.ip_address(ip).is_global` で検証する**（`127.0.0.1`・`169.254.169.254`・プライベートIPを遮断）
2. **ホスト名完全一致（同一ドメイン）＋非HTML拡張子（`.jpg`/`.pdf`/`.zip`等）を除外する**
3. **上限件数（例：最大50URL）と1リクエストあたりのタイムアウト・最大読み込みバイト数を必ず固定する**

トップページの `<a href>` と `/sitemap.xml` の `<loc>` の両方を組み合わせることで、ナビゲーションに載っていない下層ページも漏れなく拾えます。

---

### 実際の無料診断ツール（トップURL自動収集対応・3URLまで無料）

上記ロジックを組み込んだ公開前チェックツール（3URLまで無料診断、最大50URL一括＋印刷用HTMLレポート・Excel用CSV出力は1回200円）を公開しています。

- 無料診断を試す：https://orbit-tools.com.co/p/PRJ-WEB-003/demo?utm_source=zenn&utm_medium=referral&utm_campaign=ssrf_crawl_01
