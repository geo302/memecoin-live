---
near_miss: "NM-0069"
symbol: "ELSA"
contract: "0x6057F5222CBA590192A3a7A841280fCBC54F1a84"
detected_at: "2026-11-29T10:07:07-05:00"
failed_check: "F1"
failed_detail: "5m +801% (need +50..+150)"
margin_diff: 651.0
margin_diff_pct: 434.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -88.894
chg_30m_pct: -88.894
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -75.95
hypothetical_outcome: "LOSS"
smart_wallet_count: 34
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0069 ELSA

Coin: [[ELSA-60571a84]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +801% (need +50..+150)

## All checks
- [[Rule F1]] FAIL: 5m +801% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $33,169 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 71/30=2.37 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.72 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -88.894%, 30m change -88.894%, first touch SL, hypothetical exit STOP -75.95% → LOSS
