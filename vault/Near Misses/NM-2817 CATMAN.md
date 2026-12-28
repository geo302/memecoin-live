---
near_miss: "NM-2817"
symbol: "CATMAN"
contract: "0x945985c7D49bfFd8950B133B1f7215129F052605"
detected_at: "2026-12-20T14:34:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/74=1.07 (need >=2)"
margin_diff: -0.932
margin_diff_pct: -46.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.328
max_drawdown_pct: 0.0
chg_30m_pct: 21.328
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 18.926
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2817 CATMAN

Coin: [[CATMAN-94592605]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/74=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +169% (need +50..+300), 1h +169% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $38,237 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/74=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.328%, max drawdown 0.0%, 30m change 21.328%, first touch TP, hypothetical exit TP 18.926% → WIN
