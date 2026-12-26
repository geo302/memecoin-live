---
near_miss: "NM-0298"
symbol: "KELD"
contract: "0x60f0eaD24e52Ee62f41D280b3f01bD341E3E6777"
detected_at: "2026-12-08T14:04:21-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.62 (need >=0.82)"
margin_diff: -0.198
margin_diff_pct: -24.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.783
max_drawdown_pct: 0.0
chg_30m_pct: 4.783
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.708
hypothetical_outcome: "WIN"
smart_wallet_count: 57
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0298 KELD

Coin: [[KELD-60f06777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.62 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +69.28% (need +50..+300), 1h +257% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.62 (need >=0.82)
- [[Rule F3]] PASS: liq $21,765 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 98/45=2.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.98 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.783%, max drawdown 0.0%, 30m change 4.783%, first touch neither, hypothetical exit F6_TIME 2.708% → WIN
