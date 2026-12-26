---
near_miss: "NM-0888"
symbol: "DMR"
contract: "0xeaD5dB8B25172C30678616018aB8d93E4Ca6fE17"
detected_at: "2026-12-15T18:55:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/77=1.06 (need >=2)"
margin_diff: -0.935
margin_diff_pct: -46.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.37
max_drawdown_pct: 0.0
chg_30m_pct: 35.37
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.689
hypothetical_outcome: "WIN"
smart_wallet_count: 24
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0888 DMR

Coin: [[DMR-ead5fe17]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/77=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +139% (need +50..+300), 1h +139% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $32,148 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/77=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 35.37%, max drawdown 0.0%, 30m change 35.37%, first touch TP, hypothetical exit TP 32.689% → WIN
