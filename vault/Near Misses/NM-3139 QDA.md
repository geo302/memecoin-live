---
near_miss: "NM-3139"
symbol: "QDA"
contract: "0xb20000000000000000000007A85797fB4D729D61"
detected_at: "2026-12-21T11:55:58-05:00"
failed_check: "F1"
failed_detail: "5m +24.07% (need +50..+300), 1h +887% (need <= +3500)"
margin_diff: -25.93
margin_diff_pct: -51.86
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 41.525
max_drawdown_pct: -45.708
chg_30m_pct: -23.053
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.076
hypothetical_outcome: "WIN"
smart_wallet_count: 36
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-3139 QDA

Coin: [[QDA-b2009d61]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +24.07% (need +50..+300), 1h +887% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +24.07% (need +50..+300), 1h +887% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.26 (need >=0.82)
- [[Rule F3]] PASS: liq $38,963 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 668/287=2.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.92 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 41.525%, max drawdown -45.708%, 30m change -23.053%, first touch TP, hypothetical exit TP 28.076% → WIN
