---
title: "ブラウザ内完結の無料ツールに「ファイル送信ゼロ」を保ったまま匿名利用回数だけ計測するsendBeacon設計"
emoji: "🛠️"
type: "tech"
topics: ["javascript", "privacy", "analytics", "frontend", "web開発"]
published: true
---

CSVや画像を扱うブラウザ完結ツールでは「本当にサーバーへファイルが送られないこと」が信頼の生命線です。一方で運営側としては「無料ツールが実際に何回使われたか」すら分からないと改善ができません。

## プライバシーと計測を両立する最小設計

- ファイル変換・ダウンロード処理自体は100%ブラウザメモリ内で完結させる
- 完了時に `navigator.sendBeacon()` で **イベント名のみ（`{"event_type": "demo_use"}`）** を送信する
- サーバー側ではIP・Cookie・User-Agentを一切保存せず、プロジェクト別・イベント別のカウントのみを記録する

```javascript
if (navigator.sendBeacon) {
  navigator.sendBeacon(
    "/api/p/PRJ-CSV-001/analytics",
    new Blob([JSON.stringify({ event_type: "demo_use" })], { type: "application/json" })
  );
}
```

---

### 実際のブラウザ完結CSV修復ツール（先頭50行まで無料DL・送信ゼロ）

- 無料ツールを開く：https://orbit-tools.com.co/p/PRJ-CSV-001/demo?utm_source=zenn&utm_medium=referral&utm_campaign=sendbeacon_privacy_01
