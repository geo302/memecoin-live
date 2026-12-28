---
near_miss: "NM-5033"
symbol: "Freenet"
contract: "0x8E50F61e6848cb33279811fCD3675cb9e1aE41d6"
detected_at: "2026-12-26T06:13:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/66=1.32 (need >=2)"
margin_diff: -0.682
margin_diff_pct: -34.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.781
max_drawdown_pct: 0.0
chg_30m_pct: 35.781
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.213
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5033 Freenet

Coin: [[Freenet-8e5041d6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/66=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +187% (need +50..+300), 1h +187% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.17 (need >=0.82)
- [[Rule F3]] PASS: liq $40,200 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/66=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.8 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 35.781%, max drawdown 0.0%, 30m change 35.781%, first touch TP, hypothetical exit TP 19.213% → WIN
