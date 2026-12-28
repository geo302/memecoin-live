---
near_miss: "NM-5413"
symbol: "RUSHPAD"
contract: "0xADB84b30E3c5b7faE26bBeeD5F584f98c06D67e2"
detected_at: "2026-12-27T16:50:31-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.60 (need >=0.82)"
margin_diff: -0.217
margin_diff_pct: -26.46
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 61.912
max_drawdown_pct: -0.558
chg_30m_pct: 61.912
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 38.555
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5413 RUSHPAD

Coin: [[RUSHPAD-adb867e2]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.60 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +111% (need +50..+300), 1h +111% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.60 (need >=0.82)
- [[Rule F3]] PASS: liq $34,585 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 59/25=2.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 61.912%, max drawdown -0.558%, 30m change 61.912%, first touch TP, hypothetical exit TP 38.555% → WIN
