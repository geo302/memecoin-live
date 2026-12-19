---
near_miss: "NM-0448"
symbol: "ENERGY"
contract: "0xB2000000000000000000004d66D02C2D5A9fB6BD"
detected_at: "2026-12-12T00:20:14-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.41 (need >=0.82)"
margin_diff: -0.414
margin_diff_pct: -50.49
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 172.772
max_drawdown_pct: -2.252
chg_30m_pct: 131.337
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.784
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0448 ENERGY

Coin: [[ENERGY-b200b6bd]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.41 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +177% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.41 (need >=0.82)
- [[Rule F3]] PASS: liq $33,963 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 36/11=3.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.95 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 172.772%, max drawdown -2.252%, 30m change 131.337%, first touch TP, hypothetical exit TP 28.784% → WIN
