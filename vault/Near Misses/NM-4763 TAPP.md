---
near_miss: "NM-4763"
symbol: "TAPP"
contract: "0x4Fa769201f59909a51ED8c5D89F1a1a3A3d021C1"
detected_at: "2026-12-25T15:41:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 61/56=1.09 (need >=2)"
margin_diff: -0.911
margin_diff_pct: -45.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 64.323
max_drawdown_pct: 0.0
chg_30m_pct: 64.323
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 48.239
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4763 TAPP

Coin: [[TAPP-4fa721c1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 61/56=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +126% (need +50..+300), 1h +126% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $35,597 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 61/56=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 64.323%, max drawdown 0.0%, 30m change 64.323%, first touch TP, hypothetical exit TP 48.239% → WIN
