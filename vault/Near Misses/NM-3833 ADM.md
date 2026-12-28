---
near_miss: "NM-3833"
symbol: "ADM"
contract: "0xF98E4997C06edC75721eeB57f58038a9b47BCB11"
detected_at: "2026-12-23T07:20:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/61=1.16 (need >=2)"
margin_diff: -0.836
margin_diff_pct: -41.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 49.415
max_drawdown_pct: 0.0
chg_30m_pct: 49.415
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.398
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3833 ADM

Coin: [[ADM-f98ecb11]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/61=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +124% (need +50..+300), 1h +124% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $34,290 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/61=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 49.415%, max drawdown 0.0%, 30m change 49.415%, first touch TP, hypothetical exit TP 21.398% → WIN
