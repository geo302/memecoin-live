---
near_miss: "NM-5248"
symbol: "Cabal"
contract: "0xAB9c7ffcE01B25fEbEEAeacd73C201997F71AeDd"
detected_at: "2026-12-26T18:19:20-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.66 (need >=0.82)"
margin_diff: -0.158
margin_diff_pct: -19.27
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 47.964
max_drawdown_pct: 0.0
chg_30m_pct: 47.964
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.829
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5248 Cabal

Coin: [[Cabal-ab9caedd]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.66 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +124% (need +50..+300), 1h +124% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.66 (need >=0.82)
- [[Rule F3]] PASS: liq $35,448 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 76/37=2.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.77 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 47.964%, max drawdown 0.0%, 30m change 47.964%, first touch TP, hypothetical exit TP 36.829% → WIN
