---
near_miss: "NM-2461"
symbol: "Sable"
contract: "0xca89a37b69F4387E0502488b0EA2d291a14eEFc7"
detected_at: "2026-12-19T20:17:53-05:00"
failed_check: "F1"
failed_detail: "5m +219% (need +50..+300), 1h +4820% (need <= +3500)"
margin_diff: 0
margin_diff_pct: 0.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.184
max_drawdown_pct: -98.159
chg_30m_pct: -98.159
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.793
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-2461 Sable

Coin: [[Sable-ca89efc7]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +219% (need +50..+300), 1h +4820% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +219% (need +50..+300), 1h +4820% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.99 (need >=0.82)
- [[Rule F3]] PASS: liq $21,490 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 304/147=2.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 100% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 30.184%, max drawdown -98.159%, 30m change -98.159%, first touch TP, hypothetical exit TP 20.793% → WIN
