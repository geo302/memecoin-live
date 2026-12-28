---
near_miss: "NM-5375"
symbol: "TrumpIRA"
contract: "0x804Ba3393f61377cB0e0A7e4bcf15834412CADC3"
detected_at: "2026-12-27T01:52:22-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.51 (need >=0.82)"
margin_diff: -0.313
margin_diff_pct: -38.17
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 87.364
max_drawdown_pct: 0.0
chg_30m_pct: 87.364
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.528
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5375 TrumpIRA

Coin: [[TrumpIRA-804badc3]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.51 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +148% (need +50..+300), 1h +148% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.51 (need >=0.82)
- [[Rule F3]] PASS: liq $37,449 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 58/29=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 87.364%, max drawdown 0.0%, 30m change 87.364%, first touch TP, hypothetical exit TP 19.528% → WIN
