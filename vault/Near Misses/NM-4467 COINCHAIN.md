---
near_miss: "NM-4467"
symbol: "COINCHAIN"
contract: "0x0308892DD3F3bbaD8959485e921F7B2B64578D15"
detected_at: "2026-12-24T20:40:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/70=1.26 (need >=2)"
margin_diff: -0.743
margin_diff_pct: -37.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.771
max_drawdown_pct: -2.602
chg_30m_pct: 16.771
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.459
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4467 COINCHAIN

Coin: [[COINCHAIN-03088d15]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/70=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +253% (need +50..+300), 1h +253% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $44,271 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/70=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.771%, max drawdown -2.602%, 30m change 16.771%, first touch neither, hypothetical exit TIME_30M 14.459% → WIN
