---
near_miss: "NM-5158"
symbol: "DEET"
contract: "0x07694e6D41b5459681DEc7AEB55C6a36CdA56124"
detected_at: "2026-12-26T13:51:32-05:00"
failed_check: "F3"
failed_detail: "liq $18,270 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -1730
margin_diff_pct: -8.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.518
max_drawdown_pct: -25.047
chg_30m_pct: 11.518
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -26.532
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-5158 DEET

Coin: [[DEET-07696124]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $18,270 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +216% (need +50..+300), 1h +216% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.23 (need >=0.82)
- [[Rule F3]] FAIL: liq $18,270 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 80/30=2.67 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.56 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 11.518%, max drawdown -25.047%, 30m change 11.518%, first touch SL, hypothetical exit STOP -26.532% → LOSS
