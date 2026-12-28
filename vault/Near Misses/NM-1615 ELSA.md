---
near_miss: "NM-1615"
symbol: "ELSA"
contract: "0xB200000000000000000000395AFc09CF68B8758E"
detected_at: "2026-12-17T22:57:57-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.53 (need >=0.82)"
margin_diff: -0.29
margin_diff_pct: -35.37
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.143
max_drawdown_pct: 0.0
chg_30m_pct: 13.143
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.903
hypothetical_outcome: "WIN"
smart_wallet_count: 14
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-1615 ELSA

Coin: [[ELSA-b200758e]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.53 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +63.17% (need +50..+300), 1h +465% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.53 (need >=0.82)
- [[Rule F3]] PASS: liq $53,602 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 49/20=2.45 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 13.143%, max drawdown 0.0%, 30m change 13.143%, first touch neither, hypothetical exit TIME_30M 10.903% → WIN
