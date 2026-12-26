---
near_miss: "NM-3160"
symbol: "MTRA"
contract: "0x9f0f1b70a1053EC9050e96937F7FC329ce14684f"
detected_at: "2026-12-21T13:10:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/64=1.27 (need >=2)"
margin_diff: -0.734
margin_diff_pct: -36.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.549
max_drawdown_pct: 0.0
chg_30m_pct: 12.549
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.321
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3160 MTRA

Coin: [[MTRA-9f0f684f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/64=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +193% (need +50..+300), 1h +193% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $39,693 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/64=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.549%, max drawdown 0.0%, 30m change 12.549%, first touch neither, hypothetical exit TIME_30M 10.321% → WIN
