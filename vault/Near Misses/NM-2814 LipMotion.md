---
near_miss: "NM-2814"
symbol: "Lip Motion"
contract: "0x3F17c70c63DcE1C6C65E48F3aeDA0346303487FC"
detected_at: "2026-12-20T14:26:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 142/100=1.42 (need >=2)"
margin_diff: -0.58
margin_diff_pct: -29.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.261
max_drawdown_pct: 0.0
chg_30m_pct: 7.42
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.293
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2814 LipMotion

Coin: [[LipMotion-3f1787fc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 142/100=1.42 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +260% (need +50..+300), 1h +952% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.75 (need >=0.82)
- [[Rule F3]] PASS: liq $32,742 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 142/100=1.42 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.261%, max drawdown 0.0%, 30m change 7.42%, first touch neither, hypothetical exit F6_TIME 5.293% → WIN
