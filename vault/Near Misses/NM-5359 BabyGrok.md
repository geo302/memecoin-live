---
near_miss: "NM-5359"
symbol: "BabyGrok"
contract: "0x80FAf2766aB73Ed9B9DbC94C9EAB178Df49938C0"
detected_at: "2026-12-27T00:33:01-05:00"
failed_check: "F3"
failed_detail: "liq $18,385 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -1615
margin_diff_pct: -8.08
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.824
max_drawdown_pct: -1.908
chg_30m_pct: 39.824
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.303
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-5359 BabyGrok

Coin: [[BabyGrok-80fa38c0]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $18,385 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +221% (need +50..+300), 1h +221% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] FAIL: liq $18,385 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 43/14=3.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.98 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 39.824%, max drawdown -1.908%, 30m change 39.824%, first touch TP, hypothetical exit TP 25.303% → WIN
