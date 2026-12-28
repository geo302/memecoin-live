---
near_miss: "NM-3127"
symbol: "QUADRA"
contract: "0xB200000000000000000000C66702b36C909BE28d"
detected_at: "2026-12-21T11:22:01-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.29 (need >=0.82)"
margin_diff: -0.531
margin_diff_pct: -64.76
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 102.53
max_drawdown_pct: -11.275
chg_30m_pct: 78.187
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.032
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-3127 QUADRA

Coin: [[QUADRA-b200e28d]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.29 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +111% (need +50..+300), 1h +111% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.29 (need >=0.82)
- [[Rule F3]] PASS: liq $29,005 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 26/13=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 102.53%, max drawdown -11.275%, 30m change 78.187%, first touch SL, hypothetical exit STOP -13.032% → LOSS
