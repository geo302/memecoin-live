---
near_miss: "NM-5288"
symbol: "QPUMP"
contract: "0x629515f7016c127F5f6F39ADBee1164A2130CE2e"
detected_at: "2026-12-26T20:29:09-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.66 (need >=0.82)"
margin_diff: -0.161
margin_diff_pct: -19.63
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.411
max_drawdown_pct: 0.0
chg_30m_pct: 31.762
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.709
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5288 QPUMP

Coin: [[QPUMP-6295ce2e]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.66 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +161% (need +50..+300), 1h +161% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.66 (need >=0.82)
- [[Rule F3]] PASS: liq $38,350 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 74/31=2.39 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 36.411%, max drawdown 0.0%, 30m change 31.762%, first touch TP, hypothetical exit TP 33.709% → WIN
