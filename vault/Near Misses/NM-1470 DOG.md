---
near_miss: "NM-1470"
symbol: "DOG"
contract: "0x44CeA829850715102fa2773BfCd39Bbc9cb56ed7"
detected_at: "2026-12-17T13:40:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/56=1.21 (need >=2)"
margin_diff: -0.786
margin_diff_pct: -39.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 31.082
max_drawdown_pct: -5.882
chg_30m_pct: 31.082
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.585
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1470 DOG

Coin: [[DOG-44ce6ed7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/56=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +135% (need +50..+300), 1h +135% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $35,094 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/56=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 31.082%, max drawdown -5.882%, 30m change 31.082%, first touch TP, hypothetical exit TP 20.585% → WIN
