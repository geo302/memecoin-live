---
near_miss: "NM-0076"
symbol: "BMT"
contract: "0x4a00FdDB83ac82FD654b6291997f4571d2875222"
detected_at: "2026-11-30T11:20:25-05:00"
failed_check: "F3"
failed_detail: "liq $16,384 (need >=$30,000; filter (c) >=$20,000 FAIL)"
margin_diff: -13616
margin_diff_pct: -45.39
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.421
max_drawdown_pct: -28.195
chg_30m_pct: -8.446
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.625
hypothetical_outcome: "WIN"
smart_wallet_count: 15
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-0076 BMT

Coin: [[BMT-4a005222]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $16,384 (need >=$30,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +82.55% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 3.30 (need >=0.82)
- [[Rule F3]] FAIL: liq $16,384 (need >=$30,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 670/318=2.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 36.421%, max drawdown -28.195%, 30m change -8.446%, first touch TP, hypothetical exit TP 25.625% → WIN
