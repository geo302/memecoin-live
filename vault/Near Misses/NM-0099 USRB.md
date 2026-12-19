---
near_miss: "NM-0099"
symbol: "USRB🔥"
contract: "0xBB1534E0C93Fa29b9ce31abdD927A1123f31F400"
detected_at: "2026-12-02T10:19:26-05:00"
failed_check: "F3"
failed_detail: "liq $17,220 (need >=$30,000; filter (c) >=$20,000 FAIL)"
margin_diff: -12780
margin_diff_pct: -42.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 343.919
max_drawdown_pct: -6.742
chg_30m_pct: 309.893
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 68.462
hypothetical_outcome: "WIN"
smart_wallet_count: 5
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-0099 USRB

Coin: [[USRB-bb15f400]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $17,220 (need >=$30,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +129% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] FAIL: liq $17,220 (need >=$30,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 46/16=2.88 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.69 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 343.919%, max drawdown -6.742%, 30m change 309.893%, first touch TP, hypothetical exit TP 68.462% → WIN
