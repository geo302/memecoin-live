---
near_miss: "NM-0905"
symbol: "DMR"
contract: "0x286dEE6C0b0C70a2A9d208A6f103A710B8923470"
detected_at: "2026-12-15T20:17:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/74=1.15 (need >=2)"
margin_diff: -0.851
margin_diff_pct: -42.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.813
max_drawdown_pct: 0.0
chg_30m_pct: 7.813
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.679
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0905 DMR

Coin: [[DMR-286d3470]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/74=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +217% (need +50..+300), 1h +217% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $37,135 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/74=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.813%, max drawdown 0.0%, 30m change 7.813%, first touch neither, hypothetical exit F6_TIME 5.679% → WIN
