---
near_miss: "NM-0721"
symbol: "TWO"
contract: "0x13e10C9494e2905b1a03F3B426B868847bf05b07"
detected_at: "2026-12-14T20:01:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 379/221=1.71 (need >=2)"
margin_diff: -0.285
margin_diff_pct: -14.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.931
max_drawdown_pct: -27.516
chg_30m_pct: -6.823
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.516
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0721 TWO

Coin: [[TWO-13e15b07]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 379/221=1.71 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +53.74% (need +50..+300), 1h +663% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.11 (need >=0.82)
- [[Rule F3]] PASS: liq $63,132 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 379/221=1.71 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 21.931%, max drawdown -27.516%, 30m change -6.823%, first touch TP, hypothetical exit TP 19.516% → WIN
