---
near_miss: "NM-0256"
symbol: "UBF"
contract: "0xB200000000000000000000d13bB199a98a9eA663"
detected_at: "2026-12-08T02:33:50-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.29 (need >=0.82)"
margin_diff: -0.535
margin_diff_pct: -65.24
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 81.73
max_drawdown_pct: -0.683
chg_30m_pct: 67.416
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.233
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0256 UBF

Coin: [[UBF-b200a663]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.29 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +144% (need +50..+300), 1h +144% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.29 (need >=0.82)
- [[Rule F3]] PASS: liq $30,578 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 25/3=8.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 81.73%, max drawdown -0.683%, 30m change 67.416%, first touch TP, hypothetical exit TP 29.233% → WIN
