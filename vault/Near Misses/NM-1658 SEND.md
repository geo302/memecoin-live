---
near_miss: "NM-1658"
symbol: "SEND"
contract: "0xC8f0eFf52054F0E40D6a7093394dE4790b5b80aC"
detected_at: "2026-12-18T02:20:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/69=1.10 (need >=2)"
margin_diff: -0.899
margin_diff_pct: -44.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.674
max_drawdown_pct: 0.0
chg_30m_pct: 14.674
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.403
hypothetical_outcome: "WIN"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1658 SEND

Coin: [[SEND-c8f080ac]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/69=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +174% (need +50..+300), 1h +174% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $35,616 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/69=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.674%, max drawdown 0.0%, 30m change 14.674%, first touch neither, hypothetical exit TIME_30M 12.403% → WIN
