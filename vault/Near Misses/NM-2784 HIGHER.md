---
near_miss: "NM-2784"
symbol: "HIGHER"
contract: "0x48962a8145cE13415312623628Db518423E19639"
detected_at: "2026-12-20T13:00:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/71=1.21 (need >=2)"
margin_diff: -0.789
margin_diff_pct: -39.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.332
max_drawdown_pct: 0.0
chg_30m_pct: 30.332
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.751
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2784 HIGHER

Coin: [[HIGHER-48969639]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/71=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +190% (need +50..+300), 1h +190% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $39,634 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/71=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 30.332%, max drawdown 0.0%, 30m change 30.332%, first touch TP, hypothetical exit TP 27.751% → WIN
