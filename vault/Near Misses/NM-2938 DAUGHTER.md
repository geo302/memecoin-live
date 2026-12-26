---
near_miss: "NM-2938"
symbol: "DAUGHTER"
contract: "0xf89DF5106D6C1E5d71136c0AbE648D3C7D3a7BbD"
detected_at: "2026-12-20T21:04:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/72=1.03 (need >=2)"
margin_diff: -0.972
margin_diff_pct: -48.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.624
max_drawdown_pct: 0.0
chg_30m_pct: 23.624
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.176
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2938 DAUGHTER

Coin: [[DAUGHTER-f89d7bbd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/72=1.03 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +174% (need +50..+300), 1h +174% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $37,766 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/72=1.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.624%, max drawdown 0.0%, 30m change 23.624%, first touch TP, hypothetical exit TP 21.176% → WIN
