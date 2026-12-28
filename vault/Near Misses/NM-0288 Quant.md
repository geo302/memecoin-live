---
near_miss: "NM-0288"
symbol: "Quant"
contract: "0x7738ff76e5A878a7CDc66CFeaDB12839027472Df"
detected_at: "2026-12-08T11:33:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/38=1.87 (need >=2)"
margin_diff: -0.132
margin_diff_pct: -6.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 257.267
max_drawdown_pct: -60.753
chg_30m_pct: 143.323
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -61.53
hypothetical_outcome: "LOSS"
smart_wallet_count: 48
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0288 Quant

Coin: [[Quant-773872df]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/38=1.87 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +153% (need +50..+300), 1h +1065% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.19 (need >=0.82)
- [[Rule F3]] PASS: liq $28,959 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/38=1.87 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.93 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 257.267%, max drawdown -60.753%, 30m change 143.323%, first touch SL, hypothetical exit STOP -61.53% → LOSS
