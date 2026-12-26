---
near_miss: "NM-3156"
symbol: "RHF"
contract: "0xb20000000000000000000094a6972e769e985266"
detected_at: "2026-12-21T12:57:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 442/264=1.67 (need >=2)"
margin_diff: -0.326
margin_diff_pct: -16.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.171
max_drawdown_pct: -29.393
chg_30m_pct: -21.355
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.489
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3156 RHF

Coin: [[RHF-b2005266]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 442/264=1.67 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +66.93% (need +50..+300), 1h +1615% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.34 (need >=0.82)
- [[Rule F3]] PASS: liq $107,778 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 442/264=1.67 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.69 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 7.171%, max drawdown -29.393%, 30m change -21.355%, first touch SL, hypothetical exit STOP -13.489% → LOSS
