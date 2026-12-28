---
near_miss: "NM-3958"
symbol: "AGI"
contract: "0xf87D715b68e086C79e0eb822A3c4816Fdfef3032"
detected_at: "2026-12-23T15:26:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 61/46=1.33 (need >=2)"
margin_diff: -0.674
margin_diff_pct: -33.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.662
max_drawdown_pct: 0.0
chg_30m_pct: 30.229
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.035
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3958 AGI

Coin: [[AGI-f87d3032]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 61/46=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +152% (need +50..+300), 1h +152% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $36,235 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 61/46=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 32.662%, max drawdown 0.0%, 30m change 30.229%, first touch TP, hypothetical exit TP 30.035% → WIN
