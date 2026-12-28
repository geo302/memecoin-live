---
near_miss: "NM-5294"
symbol: "QPUMP"
contract: "0x4e263f03A04845FD9a7C84B531Cc026d39FcEBb8"
detected_at: "2026-12-26T20:59:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 124/70=1.77 (need >=2)"
margin_diff: -0.229
margin_diff_pct: -11.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.638
max_drawdown_pct: -0.36
chg_30m_pct: 22.519
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.09
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5294 QPUMP

Coin: [[QPUMP-4e26ebb8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 124/70=1.77 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +228% (need +50..+300), 1h +228% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $42,992 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 124/70=1.77 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 28.638%, max drawdown -0.36%, 30m change 22.519%, first touch TP, hypothetical exit TP 26.09% → WIN
