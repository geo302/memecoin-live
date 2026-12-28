---
near_miss: "NM-5114"
symbol: "Happyfeet"
contract: "0xF62f09c20e4198d7257AE331a3faa161C2d36991"
detected_at: "2026-12-26T11:23:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/50=1.68 (need >=2)"
margin_diff: -0.32
margin_diff_pct: -16.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.968
max_drawdown_pct: -0.644
chg_30m_pct: 11.775
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.553
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5114 Happyfeet

Coin: [[Happyfeet-f62f6991]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/50=1.68 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +188% (need +50..+300), 1h +188% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $40,238 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/50=1.68 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.968%, max drawdown -0.644%, 30m change 11.775%, first touch TP, hypothetical exit TP 19.553% → WIN
