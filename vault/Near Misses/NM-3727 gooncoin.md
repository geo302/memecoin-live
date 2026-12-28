---
near_miss: "NM-3727"
symbol: "gooncoin"
contract: "0xFdcf9D2eFc770AeE705421d2E8254A5348b62001"
detected_at: "2026-12-23T00:44:42-05:00"
failed_check: "F3"
failed_detail: "liq $18,898 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -1102
margin_diff_pct: -5.51
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 43.382
max_drawdown_pct: -77.319
chg_30m_pct: -76.688
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.658
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-3727 gooncoin

Coin: [[gooncoin-fdcf2001]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $18,898 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +130% (need +50..+300), 1h +664% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] FAIL: liq $18,898 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 172/64=2.69 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 43.382%, max drawdown -77.319%, 30m change -76.688%, first touch TP, hypothetical exit TP 27.658% → WIN
