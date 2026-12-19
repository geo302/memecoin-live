---
near_miss: "NM-0078"
symbol: "RIVER"
contract: "0x02F6D5De6D13aF966478379e127A04E32418E9DA"
detected_at: "2026-11-30T22:42:28-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.50 (need >=0.82)"
margin_diff: -0.321
margin_diff_pct: -39.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 92.599
max_drawdown_pct: -8.869
chg_30m_pct: 15.535
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.134
hypothetical_outcome: "WIN"
smart_wallet_count: 24
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0078 RIVER

Coin: [[RIVER-02f6e9da]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.50 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +111% (need +50..+150)
- [[Rule F2]] FAIL: vol1h/liq 0.50 (need >=0.82)
- [[Rule F3]] PASS: liq $64,917 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 74/29=2.55 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 92.599%, max drawdown -8.869%, 30m change 15.535%, first touch TP, hypothetical exit TP 29.134% → WIN
