---
near_miss: "NM-4699"
symbol: "KEKIUS"
contract: "0x8075C4F83DB628d28eb111977aD33c2437D7DE7B"
detected_at: "2026-12-25T10:44:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/67=1.28 (need >=2)"
margin_diff: -0.716
margin_diff_pct: -35.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 31.877
max_drawdown_pct: 0.0
chg_30m_pct: 31.877
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.266
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4699 KEKIUS

Coin: [[KEKIUS-8075de7b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/67=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +215% (need +50..+300), 1h +215% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $41,834 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/67=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.68 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 31.877%, max drawdown 0.0%, 30m change 31.877%, first touch TP, hypothetical exit TP 29.266% → WIN
