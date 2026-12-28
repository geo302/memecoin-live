---
near_miss: "NM-3579"
symbol: "NOTE"
contract: "0x532D1d0D80d7a1F1Dc78E7C1b8c3E80EB77d7E82"
detected_at: "2026-12-22T15:33:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/55=1.20 (need >=2)"
margin_diff: -0.8
margin_diff_pct: -40.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 56.803
max_drawdown_pct: 0.0
chg_30m_pct: 56.803
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.644
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3579 NOTE

Coin: [[NOTE-532d7e82]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/55=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +169% (need +50..+300), 1h +169% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $36,999 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/55=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 56.803%, max drawdown 0.0%, 30m change 56.803%, first touch TP, hypothetical exit TP 19.644% → WIN
