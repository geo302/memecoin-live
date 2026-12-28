---
near_miss: "NM-0807"
symbol: "CLANK"
contract: "0x8000875992D7448f470581caC93b1E6f5669Ba68"
detected_at: "2026-12-15T11:58:38-05:00"
failed_check: "F1"
failed_detail: "5m +484% (need +50..+300), 1h +484% (need <= +3500)"
margin_diff: 184.0
margin_diff_pct: 61.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 240.937
max_drawdown_pct: 0.0
chg_30m_pct: 199.353
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.746
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0807 CLANK

Coin: [[CLANK-8000ba68]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +484% (need +50..+300), 1h +484% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +484% (need +50..+300), 1h +484% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $21,298 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 69/34=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 240.937%, max drawdown 0.0%, 30m change 199.353%, first touch TP, hypothetical exit TP 29.746% → WIN
