---
near_miss: "NM-4695"
symbol: "Fuku"
contract: "0xAcf76B804BaA7D723a8eb64C64f7F5E3F5832A91"
detected_at: "2026-12-25T10:29:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/50=1.82 (need >=2)"
margin_diff: -0.18
margin_diff_pct: -9.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 122.222
max_drawdown_pct: 0.0
chg_30m_pct: 117.762
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.942
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4695 Fuku

Coin: [[Fuku-acf72a91]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/50=1.82 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +110% (need +50..+300), 1h +110% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $44,625 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/50=1.82 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.66 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 122.222%, max drawdown 0.0%, 30m change 117.762%, first touch TP, hypothetical exit TP 22.942% → WIN
