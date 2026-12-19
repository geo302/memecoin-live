---
near_miss: "NM-1461"
symbol: "INU"
contract: "0x33E179beef5b79F24EeE1334a59CDCB037E90E0B"
detected_at: "2026-12-17T13:10:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/72=1.04 (need >=2)"
margin_diff: -0.958
margin_diff_pct: -47.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 48.097
max_drawdown_pct: 0.0
chg_30m_pct: 48.097
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 45.164
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1461 INU

Coin: [[INU-33e10e0b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/72=1.04 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +144% (need +50..+300), 1h +144% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $35,001 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/72=1.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 48.097%, max drawdown 0.0%, 30m change 48.097%, first touch TP, hypothetical exit TP 45.164% → WIN
