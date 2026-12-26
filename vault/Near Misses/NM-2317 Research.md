---
near_miss: "NM-2317"
symbol: "Research"
contract: "0xB2000000000000000000000E6c05De9bcD4Fc774"
detected_at: "2026-12-19T12:41:06-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.66 (need >=0.82)"
margin_diff: -0.158
margin_diff_pct: -19.27
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 209.27
max_drawdown_pct: -26.616
chg_30m_pct: 209.27
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -28.07
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-2317 Research

Coin: [[Research-b200c774]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.66 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +150% (need +50..+300), 1h +150% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.66 (need >=0.82)
- [[Rule F3]] PASS: liq $33,312 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 48/21=2.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 209.27%, max drawdown -26.616%, 30m change 209.27%, first touch SL, hypothetical exit STOP -28.07% → LOSS
