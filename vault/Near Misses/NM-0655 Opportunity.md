---
near_miss: "NM-0655"
symbol: "Opportunity"
contract: "0xd544353760Bdd42B38012359f4f5bfA9a1589d94"
detected_at: "2026-12-13T18:25:15-05:00"
failed_check: "F1"
failed_detail: "5m +536% (need +50..+300), 1h +536% (need <= +3500)"
margin_diff: 236.0
margin_diff_pct: 78.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 731.759
max_drawdown_pct: -50.32
chg_30m_pct: 729.32
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -51.304
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0655 Opportunity

Coin: [[Opportunity-d5449d94]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +536% (need +50..+300), 1h +536% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +536% (need +50..+300), 1h +536% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $20,861 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 54/19=2.84 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.68 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 731.759%, max drawdown -50.32%, 30m change 729.32%, first touch SL, hypothetical exit STOP -51.304% → LOSS
