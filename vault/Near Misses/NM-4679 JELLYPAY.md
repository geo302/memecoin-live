---
near_miss: "NM-4679"
symbol: "JELLYPAY"
contract: "0x3E3B56f1923DcEc71eDDDc0c661CE7B2Fb934A62"
detected_at: "2026-12-25T09:23:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/61=1.21 (need >=2)"
margin_diff: -0.787
margin_diff_pct: -39.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.976
max_drawdown_pct: 0.0
chg_30m_pct: 17.976
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 15.64
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4679 JELLYPAY

Coin: [[JELLYPAY-3e3b4a62]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/61=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +241% (need +50..+300), 1h +241% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $44,044 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/61=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.976%, max drawdown 0.0%, 30m change 17.976%, first touch neither, hypothetical exit TIME_30M 15.64% → WIN
