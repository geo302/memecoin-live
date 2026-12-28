---
near_miss: "NM-5209"
symbol: "Happyfeet"
contract: "0x3C57f99D8a25e89da49329d04BA957311A85c9A1"
detected_at: "2026-12-26T15:48:53-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.53 (need >=0.82)"
margin_diff: -0.291
margin_diff_pct: -35.49
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 85.258
max_drawdown_pct: 0.0
chg_30m_pct: 49.696
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 35.634
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5209 Happyfeet

Coin: [[Happyfeet-3c57c9a1]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.53 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +122% (need +50..+300), 1h +122% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.53 (need >=0.82)
- [[Rule F3]] PASS: liq $35,382 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 56/26=2.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.84 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 85.258%, max drawdown 0.0%, 30m change 49.696%, first touch TP, hypothetical exit TP 35.634% → WIN
