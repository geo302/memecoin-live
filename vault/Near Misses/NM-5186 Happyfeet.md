---
near_miss: "NM-5186"
symbol: "Happyfeet"
contract: "0xB6eA2D64BD88dFB43cF9Cf16451Be7cA90563b8c"
detected_at: "2026-12-26T14:59:23-05:00"
failed_check: "F1"
failed_detail: "5m +328% (need +50..+300), 1h +328% (need <= +3500)"
margin_diff: 28.0
margin_diff_pct: 9.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.871
max_drawdown_pct: -17.724
chg_30m_pct: 8.064
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 37.101
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-5186 Happyfeet

Coin: [[Happyfeet-b6ea3b8c]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +328% (need +50..+300), 1h +328% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +328% (need +50..+300), 1h +328% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $21,273 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 65/29=2.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 39.871%, max drawdown -17.724%, 30m change 8.064%, first touch TP, hypothetical exit TP 37.101% → WIN
