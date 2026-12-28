---
near_miss: "NM-0795"
symbol: "CLANK"
contract: "0x9F20e39aA2ADCD30711FEeBF6C956E85ad4fAe29"
detected_at: "2026-12-15T11:08:08-05:00"
failed_check: "F3"
failed_detail: "liq $15,144 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -4856
margin_diff_pct: -24.28
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1305.318
max_drawdown_pct: -100.0
chg_30m_pct: -97.165
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.883
hypothetical_outcome: "WIN"
smart_wallet_count: 5
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-0795 CLANK

Coin: [[CLANK-9f20ae29]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $15,144 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +76.07% (need +50..+300), 1h +1484% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 4.50 (need >=0.82)
- [[Rule F3]] FAIL: liq $15,144 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 201/77=2.61 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 1305.318%, max drawdown -100.0%, 30m change -97.165%, first touch TP, hypothetical exit TP 23.883% → WIN
