---
near_miss: "NM-4918"
symbol: "NEWEDEN"
contract: "0xB20000000000000000000036047fe13BC6c1ABa3"
detected_at: "2026-12-25T23:45:27-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.25 (need >=0.82)"
margin_diff: -0.568
margin_diff_pct: -69.27
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 155.64
max_drawdown_pct: 0.0
chg_30m_pct: 155.065
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.528
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4918 NEWEDEN

Coin: [[NEWEDEN-b200aba3]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.25 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +123% (need +50..+300), 1h +123% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.25 (need >=0.82)
- [[Rule F3]] PASS: liq $62,097 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 37/9=4.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 17.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 155.64%, max drawdown 0.0%, 30m change 155.065%, first touch TP, hypothetical exit TP 20.528% → WIN
