---
near_miss: "NM-1927"
symbol: "tism"
contract: "0x2CC5579c2eBC6661C35133569010E3918B49ce28"
detected_at: "2026-12-18T17:54:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/79=1.01 (need >=2)"
margin_diff: -0.987
margin_diff_pct: -49.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.086
max_drawdown_pct: 0.0
chg_30m_pct: 2.086
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.064
hypothetical_outcome: "WIN"
smart_wallet_count: 17
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1927 tism

Coin: [[tism-2cc5ce28]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/79=1.01 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +177% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $38,087 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/79=1.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 2.086%, max drawdown 0.0%, 30m change 2.086%, first touch neither, hypothetical exit F6_TIME 0.064% → WIN
