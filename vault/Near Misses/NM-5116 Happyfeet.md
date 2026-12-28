---
near_miss: "NM-5116"
symbol: "Happyfeet"
contract: "0x9d7fd5fa3387d824eedc9ee34925acb09ed86807"
detected_at: "2026-12-26T11:34:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 53/31=1.71 (need >=2)"
margin_diff: -0.29
margin_diff_pct: -14.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.238
max_drawdown_pct: -35.634
chg_30m_pct: 25.557
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -36.909
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5116 Happyfeet

Coin: [[Happyfeet-9d7f6807]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 53/31=1.71 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +171.47% (need +50..+300), 1h +171.47% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $26,075 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 53/31=1.71 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 27.238%, max drawdown -35.634%, 30m change 25.557%, first touch SL, hypothetical exit STOP -36.909% → LOSS
