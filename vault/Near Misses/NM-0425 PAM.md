---
near_miss: "NM-0425"
symbol: "PAM"
contract: "0xB200000000000000000000936E643AB86F85950a"
detected_at: "2026-12-11T13:28:50-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.37 (need >=0.82)"
margin_diff: -0.447
margin_diff_pct: -54.51
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 135.437
max_drawdown_pct: -5.597
chg_30m_pct: 135.437
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.017
hypothetical_outcome: "WIN"
smart_wallet_count: 1
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0425 PAM

Coin: [[PAM-b200950a]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.37 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +142% (need +50..+300), 1h +142% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.37 (need >=0.82)
- [[Rule F3]] PASS: liq $30,541 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 26/7=3.71 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.8 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 135.437%, max drawdown -5.597%, 30m change 135.437%, first touch TP, hypothetical exit TP 27.017% → WIN
