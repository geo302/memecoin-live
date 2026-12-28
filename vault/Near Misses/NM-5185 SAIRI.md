---
near_miss: "NM-5185"
symbol: "SAIRI"
contract: "0x630F3af49267159c235164fEed7CFFf11A6583a3"
detected_at: "2026-12-26T14:57:00-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.69 (need >=0.82)"
margin_diff: -0.129
margin_diff_pct: -15.73
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 448.341
max_drawdown_pct: -24.437
chg_30m_pct: 448.341
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -25.933
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-5185 SAIRI

Coin: [[SAIRI-630f83a3]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.69 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +209% (need +50..+300), 1h +209% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.69 (need >=0.82)
- [[Rule F3]] PASS: liq $39,767 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 59/26=2.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 448.341%, max drawdown -24.437%, 30m change 448.341%, first touch SL, hypothetical exit STOP -25.933% → LOSS
