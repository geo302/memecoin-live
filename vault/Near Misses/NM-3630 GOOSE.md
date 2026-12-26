---
near_miss: "NM-3630"
symbol: "GOOSE"
contract: "0xB20000000000000000000093C1bB57E80542d1D8"
detected_at: "2026-12-22T18:40:42-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.72 (need >=0.82)"
margin_diff: -0.097
margin_diff_pct: -11.83
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.423
max_drawdown_pct: 0.0
chg_30m_pct: 35.423
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.741
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3630 GOOSE

Coin: [[GOOSE-b200d1d8]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.72 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +186% (need +50..+300), 1h +186% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.72 (need >=0.82)
- [[Rule F3]] PASS: liq $36,912 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 30/7=4.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 18.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 35.423%, max drawdown 0.0%, 30m change 35.423%, first touch TP, hypothetical exit TP 32.741% → WIN
