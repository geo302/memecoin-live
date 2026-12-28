---
near_miss: "NM-0422"
symbol: "PAM"
contract: "0xB20000000000000000000017f65F42a452605278"
detected_at: "2026-12-11T13:00:37-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.27 (need >=0.82)"
margin_diff: -0.548
margin_diff_pct: -66.83
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.991
max_drawdown_pct: -0.19
chg_30m_pct: 6.991
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.873
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0422 PAM

Coin: [[PAM-b2005278]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.27 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +154% (need +50..+300), 1h +154% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.27 (need >=0.82)
- [[Rule F3]] PASS: liq $31,651 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 25/3=8.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 6.991%, max drawdown -0.19%, 30m change 6.991%, first touch neither, hypothetical exit F6_TIME 4.873% → WIN
