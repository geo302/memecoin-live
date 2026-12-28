---
near_miss: "NM-1517"
symbol: "AssCoin"
contract: "0xe561bA8D83DcE45e81426aA7573f1c4816a3cb40"
detected_at: "2026-12-17T16:25:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/64=1.14 (need >=2)"
margin_diff: -0.859
margin_diff_pct: -42.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.076
max_drawdown_pct: 0.0
chg_30m_pct: 24.076
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.619
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1517 AssCoin

Coin: [[AssCoin-e561cb40]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/64=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +181% (need +50..+300), 1h +181% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $37,492 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/64=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.076%, max drawdown 0.0%, 30m change 24.076%, first touch TP, hypothetical exit TP 21.619% → WIN
