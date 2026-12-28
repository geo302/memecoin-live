---
near_miss: "NM-4602"
symbol: "HELP"
contract: "0xC814b3436D3835461e64454902595C71d4dFcebe"
detected_at: "2026-12-25T04:32:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/67=1.19 (need >=2)"
margin_diff: -0.806
margin_diff_pct: -40.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 31.838
max_drawdown_pct: 0.0
chg_30m_pct: 31.838
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.227
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4602 HELP

Coin: [[HELP-c814cebe]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/67=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +209% (need +50..+300), 1h +209% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $42,138 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/67=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 31.838%, max drawdown 0.0%, 30m change 31.838%, first touch TP, hypothetical exit TP 29.227% → WIN
