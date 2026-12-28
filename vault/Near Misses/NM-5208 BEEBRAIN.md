---
near_miss: "NM-5208"
symbol: "BEEBRAIN"
contract: "0xb6e15a753Dd74DCf1d6B429f9AD53CDD56D9F49D"
detected_at: "2026-12-26T15:47:19-05:00"
failed_check: "F1"
failed_detail: "5m +321% (need +50..+300), 1h +321% (need <= +3500)"
margin_diff: 21.0
margin_diff_pct: 7.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.558
max_drawdown_pct: 0.0
chg_30m_pct: 29.558
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.992
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-5208 BEEBRAIN

Coin: [[BEEBRAIN-b6e1f49d]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +321% (need +50..+300), 1h +321% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +321% (need +50..+300), 1h +321% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.84 (need >=0.82)
- [[Rule F3]] PASS: liq $21,058 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 128/61=2.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.558%, max drawdown 0.0%, 30m change 29.558%, first touch TP, hypothetical exit TP 26.992% → WIN
