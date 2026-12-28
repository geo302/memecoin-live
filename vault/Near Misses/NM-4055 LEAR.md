---
near_miss: "NM-4055"
symbol: "LEAR"
contract: "0x8c860DB9D10fDA76068EcB02E429CAb04F0C3Da5"
detected_at: "2026-12-23T21:43:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/50=1.32 (need >=2)"
margin_diff: -0.68
margin_diff_pct: -34.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.427
max_drawdown_pct: 0.0
chg_30m_pct: 24.427
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.963
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4055 LEAR

Coin: [[LEAR-8c863da5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/50=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +181% (need +50..+300), 1h +181% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $38,554 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/50=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.427%, max drawdown 0.0%, 30m change 24.427%, first touch TP, hypothetical exit TP 21.963% → WIN
