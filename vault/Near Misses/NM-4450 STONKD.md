---
near_miss: "NM-4450"
symbol: "STONKD"
contract: "0x597Ebc54DA2146b548b79D9FbfF3CC1F243bfC66"
detected_at: "2026-12-24T19:39:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 61/42=1.45 (need >=2)"
margin_diff: -0.548
margin_diff_pct: -27.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.71
max_drawdown_pct: 0.0
chg_30m_pct: 32.418
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.735
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4450 STONKD

Coin: [[STONKD-597efc66]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 61/42=1.45 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +192% (need +50..+300), 1h +192% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $40,093 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 61/42=1.45 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.75 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 32.71%, max drawdown 0.0%, 30m change 32.418%, first touch TP, hypothetical exit TP 27.735% → WIN
