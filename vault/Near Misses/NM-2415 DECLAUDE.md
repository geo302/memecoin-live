---
near_miss: "NM-2415"
symbol: "DECLAUDE"
contract: "0xc34761600733Ff593F4e96af452F36a1D573bE92"
detected_at: "2026-12-19T18:04:40-05:00"
failed_check: "F1"
failed_detail: "5m +635% (need +50..+300), 1h +635% (need <= +3500)"
margin_diff: 335.0
margin_diff_pct: 111.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 608.53
max_drawdown_pct: -4.029
chg_30m_pct: 608.53
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.516
hypothetical_outcome: "WIN"
smart_wallet_count: 36
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-2415 DECLAUDE

Coin: [[DECLAUDE-c347be92]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +635% (need +50..+300), 1h +635% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +635% (need +50..+300), 1h +635% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.14 (need >=0.82)
- [[Rule F3]] PASS: liq $24,274 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 54/22=2.45 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 608.53%, max drawdown -4.029%, 30m change 608.53%, first touch TP, hypothetical exit TP 26.516% → WIN
