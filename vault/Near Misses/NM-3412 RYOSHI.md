---
near_miss: "NM-3412"
symbol: "RYOSHI"
contract: "0x58FFf8a0754a1A07A8901A2fc807B6B50c533985"
detected_at: "2026-12-22T04:53:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/64=1.30 (need >=2)"
margin_diff: -0.703
margin_diff_pct: -35.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 38.019
max_drawdown_pct: 0.0
chg_30m_pct: 38.019
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.936
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3412 RYOSHI

Coin: [[RYOSHI-58ff3985]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/64=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +193% (need +50..+300), 1h +193% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $37,752 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/64=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 38.019%, max drawdown 0.0%, 30m change 38.019%, first touch TP, hypothetical exit TP 23.936% → WIN
