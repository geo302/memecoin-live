---
near_miss: "NM-2785"
symbol: "HIGHER"
contract: "0x1610f741d6d8b7b4c5Cc49F810bc21D8ad5301C5"
detected_at: "2026-12-20T13:04:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 92/83=1.11 (need >=2)"
margin_diff: -0.892
margin_diff_pct: -44.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1298172715829788.0
max_drawdown_pct: 0.0
chg_30m_pct: 1298172715829788.0
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 1272466325417314.8
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2785 HIGHER

Coin: [[HIGHER-161001c5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 92/83=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +191% (need +50..+300), 1h +191% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.15 (need >=0.82)
- [[Rule F3]] PASS: liq $39,693 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 92/83=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1298172715829788.0%, max drawdown 0.0%, 30m change 1298172715829788.0%, first touch TP, hypothetical exit TP 1272466325417314.8% → WIN
