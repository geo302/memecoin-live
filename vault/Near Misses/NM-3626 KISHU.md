---
near_miss: "NM-3626"
symbol: "KISHU"
contract: "0x509d5480DcC53F9be862Fb94819A36A7e3566b4B"
detected_at: "2026-12-22T18:32:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/89=1.01 (need >=2)"
margin_diff: -0.989
margin_diff_pct: -49.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.336
max_drawdown_pct: 0.0
chg_30m_pct: 26.336
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.854
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3626 KISHU

Coin: [[KISHU-509d6b4b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/89=1.01 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +163% (need +50..+300), 1h +163% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.23 (need >=0.82)
- [[Rule F3]] PASS: liq $37,820 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/89=1.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 26.336%, max drawdown 0.0%, 30m change 26.336%, first touch TP, hypothetical exit TP 21.854% → WIN
