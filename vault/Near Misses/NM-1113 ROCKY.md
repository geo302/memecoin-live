---
near_miss: "NM-1113"
symbol: "ROCKY"
contract: "0xb2000000000000000000005404DFCf2141C349ED"
detected_at: "2026-12-16T13:30:15-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.65 (need >=0.82)"
margin_diff: -0.174
margin_diff_pct: -21.22
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 219.754
max_drawdown_pct: -3.125
chg_30m_pct: 137.919
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.666
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-1113 ROCKY

Coin: [[ROCKY-b20049ed]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.65 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +262% (need +50..+300), 1h +262% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.65 (need >=0.82)
- [[Rule F3]] PASS: liq $27,798 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 41/19=2.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.96 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 219.754%, max drawdown -3.125%, 30m change 137.919%, first touch TP, hypothetical exit TP 27.666% → WIN
