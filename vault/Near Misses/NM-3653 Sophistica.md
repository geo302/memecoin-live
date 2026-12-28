---
near_miss: "NM-3653"
symbol: "Sophistica"
contract: "0x3814727741Db0efDCdcfE40128d37164B85FfdF0"
detected_at: "2026-12-22T20:13:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/51=1.31 (need >=2)"
margin_diff: -0.686
margin_diff_pct: -34.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.894
max_drawdown_pct: 0.0
chg_30m_pct: 22.894
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.46
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3653 Sophistica

Coin: [[Sophistica-3814fdf0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/51=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +201% (need +50..+300), 1h +201% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $39,717 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/51=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 22.894%, max drawdown 0.0%, 30m change 22.894%, first touch TP, hypothetical exit TP 20.46% → WIN
