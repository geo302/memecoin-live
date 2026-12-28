---
near_miss: "NM-5372"
symbol: "TESTNET"
contract: "0x1e7A44926f05be3F13Fcd4Ef24af406184670C39"
detected_at: "2026-12-27T01:26:22-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.51 (need >=0.82)"
margin_diff: -0.308
margin_diff_pct: -37.56
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.648
max_drawdown_pct: 0.0
chg_30m_pct: 29.648
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.081
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5372 TESTNET

Coin: [[TESTNET-1e7a0c39]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.51 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +135% (need +50..+300), 1h +135% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.51 (need >=0.82)
- [[Rule F3]] PASS: liq $36,436 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 57/24=2.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 29.648%, max drawdown 0.0%, 30m change 29.648%, first touch TP, hypothetical exit TP 27.081% → WIN
