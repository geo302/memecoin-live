---
near_miss: "NM-0945"
symbol: "Popcat"
contract: "0x964f1691ce13Dd867667986de3CB71472e086C61"
detected_at: "2026-12-15T23:27:54-05:00"
failed_check: "F1"
failed_detail: "5m +305% (need +50..+300), 1h +1942% (need <= +3500)"
margin_diff: 5.0
margin_diff_pct: 1.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 85.348
max_drawdown_pct: 0.0
chg_30m_pct: 39.446
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.709
hypothetical_outcome: "WIN"
smart_wallet_count: 48
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0945 Popcat

Coin: [[Popcat-964f6c61]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +305% (need +50..+300), 1h +1942% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +305% (need +50..+300), 1h +1942% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.30 (need >=0.82)
- [[Rule F3]] PASS: liq $33,956 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 104/49=2.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 85.348%, max drawdown 0.0%, 30m change 39.446%, first touch TP, hypothetical exit TP 22.709% → WIN
