---
near_miss: "NM-5157"
symbol: "DEET"
contract: "0x962d0d010e042D673A05e9C295895e64e954438c"
detected_at: "2026-12-26T13:49:45-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.72 (need >=0.82)"
margin_diff: -0.099
margin_diff_pct: -12.07
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 66.003
max_drawdown_pct: 0.0
chg_30m_pct: 60.107
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.289
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5157 DEET

Coin: [[DEET-962d438c]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.72 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +120% (need +50..+300), 1h +120% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.72 (need >=0.82)
- [[Rule F3]] PASS: liq $35,271 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 78/33=2.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 66.003%, max drawdown 0.0%, 30m change 60.107%, first touch TP, hypothetical exit TP 24.289% → WIN
