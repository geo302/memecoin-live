---
near_miss: "NM-0187"
symbol: "USFF"
contract: "0xecA061338a34655a6663B3E027E67E8c71C988d0"
detected_at: "2026-12-06T20:18:18-05:00"
failed_check: "F1"
failed_detail: "5m +19.85% (need +50..+300), 1h +727% (need <= +3500)"
margin_diff: -30.15
margin_diff_pct: -60.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 31.738
max_drawdown_pct: 0.0
chg_30m_pct: 28.574
tp_before_sl: true
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.879
hypothetical_outcome: "WIN"
smart_wallet_count: 42
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0187 USFF

Coin: [[USFF-eca088d0]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +19.85% (need +50..+300), 1h +727% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +19.85% (need +50..+300), 1h +727% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $27,697 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 88/41=2.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 31.738%, max drawdown 0.0%, 30m change 28.574%, first touch TP, hypothetical exit F6_TIME 3.879% → WIN
