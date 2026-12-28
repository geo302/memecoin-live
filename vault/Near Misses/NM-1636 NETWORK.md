---
near_miss: "NM-1636"
symbol: "NETWORK"
contract: "0x787e3d7AF4D38e4D5A89663244B7B02fb51Ec6F1"
detected_at: "2026-12-18T00:33:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/51=1.22 (need >=2)"
margin_diff: -0.784
margin_diff_pct: -39.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 71.507
max_drawdown_pct: 0.0
chg_30m_pct: 44.809
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 56.709
hypothetical_outcome: "WIN"
smart_wallet_count: 20
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1636 NETWORK

Coin: [[NETWORK-787ec6f1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/51=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +139% (need +50..+300), 1h +139% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $33,171 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/51=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 71.507%, max drawdown 0.0%, 30m change 44.809%, first touch TP, hypothetical exit TP 56.709% → WIN
