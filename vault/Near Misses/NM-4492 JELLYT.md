---
near_miss: "NM-4492"
symbol: "JELLYT"
contract: "0x029271d0C11b2B0307D4b5a5fCeFb17f70E25cE5"
detected_at: "2026-12-24T22:15:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/61=1.30 (need >=2)"
margin_diff: -0.705
margin_diff_pct: -35.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.314
max_drawdown_pct: 0.0
chg_30m_pct: 16.314
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.011
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4492 JELLYT

Coin: [[JELLYT-02925ce5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/61=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +247% (need +50..+300), 1h +247% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $43,699 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/61=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.314%, max drawdown 0.0%, 30m change 16.314%, first touch neither, hypothetical exit TIME_30M 14.011% → WIN
