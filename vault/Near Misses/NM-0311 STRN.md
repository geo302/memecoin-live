---
near_miss: "NM-0311"
symbol: "STRN"
contract: "0x7b6Bd49f9c4D950247C112a5E92ffcEF510EfB07"
detected_at: "2026-12-09T06:03:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 733/505=1.45 (need >=2)"
margin_diff: -0.549
margin_diff_pct: -27.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.399
max_drawdown_pct: -38.173
chg_30m_pct: -26.356
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -18.8
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0311 STRN

Coin: [[STRN-7b6bfb07]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 733/505=1.45 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +64.16% (need +50..+300), 1h +535% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 5.48 (need >=0.82)
- [[Rule F3]] PASS: liq $62,082 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 733/505=1.45 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.9 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 14.399%, max drawdown -38.173%, 30m change -26.356%, first touch SL, hypothetical exit STOP -18.8% → LOSS
