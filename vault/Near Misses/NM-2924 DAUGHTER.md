---
near_miss: "NM-2924"
symbol: "DAUGHTER"
contract: "0xD9933099825cff1c5a579F0B769B09494653d71f"
detected_at: "2026-12-20T20:06:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/53=1.38 (need >=2)"
margin_diff: -0.623
margin_diff_pct: -31.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.215
max_drawdown_pct: 0.0
chg_30m_pct: 15.215
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.933
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2924 DAUGHTER

Coin: [[DAUGHTER-d993d71f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/53=1.38 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +211% (need +50..+300), 1h +211% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $40,164 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/53=1.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.215%, max drawdown 0.0%, 30m change 15.215%, first touch neither, hypothetical exit TIME_30M 12.933% → WIN
