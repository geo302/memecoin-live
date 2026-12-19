---
near_miss: "NM-0420"
symbol: "CLANKDO"
contract: "0xf10ed2173353329901fB09780cCFC8aAe487bD93"
detected_at: "2026-12-11T10:53:35-05:00"
failed_check: "F3"
failed_detail: "liq $15,260 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -4740
margin_diff_pct: -23.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 150.206
max_drawdown_pct: -97.029
chg_30m_pct: -97.025
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.153
hypothetical_outcome: "LOSS"
smart_wallet_count: 3
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-0420 CLANKDO

Coin: [[CLANKDO-f10ebd93]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $15,260 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +271% (need +50..+300), 1h +2971% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.44 (need >=0.82)
- [[Rule F3]] FAIL: liq $15,260 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 331/138=2.40 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 150.206%, max drawdown -97.029%, 30m change -97.025%, first touch SL, hypothetical exit STOP -15.153% → LOSS
