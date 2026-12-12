---
near_miss: "NM-0432"
symbol: "柴犬"
contract: "0xDFD7cb8C7213932689ceD6dCc030260c75e083aA"
detected_at: "2026-12-11T18:01:38-05:00"
failed_check: "F3"
failed_detail: "liq $15,983 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -4017
margin_diff_pct: -20.09
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 181.28
max_drawdown_pct: -97.252
chg_30m_pct: -97.252
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.58
hypothetical_outcome: "LOSS"
smart_wallet_count: 2
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-0432 coin

Coin: [[coin-dfd783aa]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $15,983 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +193% (need +50..+300), 1h +2643% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 4.32 (need >=0.82)
- [[Rule F3]] FAIL: liq $15,983 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 626/258=2.43 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.85 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 181.28%, max drawdown -97.252%, 30m change -97.252%, first touch SL, hypothetical exit STOP -14.58% → LOSS
