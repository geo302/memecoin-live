---
near_miss: "NM-2157"
symbol: "FINNBAGS"
contract: "0x132E4945cB84254FfBCACdfE8e96006E8DbF38D3"
detected_at: "2026-12-19T05:13:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 126/72=1.75 (need >=2)"
margin_diff: -0.25
margin_diff_pct: -12.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -8.087
chg_30m_pct: -8.087
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -9.907
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2157 FINNBAGS

Coin: [[FINNBAGS-132e38d3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 126/72=1.75 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +124% (need +50..+300), 1h +1068% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.77 (need >=0.82)
- [[Rule F3]] PASS: liq $34,795 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 126/72=1.75 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -8.087%, 30m change -8.087%, first touch neither, hypothetical exit F6_TIME -9.907% → LOSS
