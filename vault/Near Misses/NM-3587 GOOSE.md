---
near_miss: "NM-3587"
symbol: "GOOSE"
contract: "0xb20000000000000000000095f8979C555920049F"
detected_at: "2026-12-22T16:07:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 125/96=1.30 (need >=2)"
margin_diff: -0.698
margin_diff_pct: -34.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 148.183
max_drawdown_pct: -32.355
chg_30m_pct: 94.477
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.573
hypothetical_outcome: "WIN"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3587 GOOSE

Coin: [[GOOSE-b200049f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 125/96=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +71.24% (need +50..+300), 1h +178% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $68,029 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 125/96=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 148.183%, max drawdown -32.355%, 30m change 94.477%, first touch SL, hypothetical exit F6_TIME 4.573% → WIN
