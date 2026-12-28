---
near_miss: "NM-3732"
symbol: "Monkey"
contract: "0xC6673FE898F964EEb6D052B864C80E4A40aC4d26"
detected_at: "2026-12-23T01:02:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/53=1.36 (need >=2)"
margin_diff: -0.642
margin_diff_pct: -32.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.174
max_drawdown_pct: 0.0
chg_30m_pct: 36.174
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 18.998
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3732 Monkey

Coin: [[Monkey-c6674d26]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/53=1.36 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +177% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $38,073 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/53=1.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 36.174%, max drawdown 0.0%, 30m change 36.174%, first touch TP, hypothetical exit TP 18.998% → WIN
