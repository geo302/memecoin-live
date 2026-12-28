---
near_miss: "NM-0879"
symbol: "DMR"
contract: "0xCcE1AA830376C13C6bc8eFc072d3b28AE6000709"
detected_at: "2026-12-15T18:00:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/65=1.20 (need >=2)"
margin_diff: -0.8
margin_diff_pct: -40.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.26
max_drawdown_pct: 0.0
chg_30m_pct: 5.767
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 3.672
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0879 DMR

Coin: [[DMR-cce10709]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/65=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +170% (need +50..+300), 1h +170% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $34,642 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/65=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.26%, max drawdown 0.0%, 30m change 5.767%, first touch neither, hypothetical exit TIME_30M 3.672% → WIN
