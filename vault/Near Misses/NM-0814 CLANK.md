---
near_miss: "NM-0814"
symbol: "CLANK"
contract: "0xb200000000000000000000725415ec922Aa8Cb45"
detected_at: "2026-12-15T12:28:55-05:00"
failed_check: "F1"
failed_detail: "5m +12.43% (need +50..+300), 1h +2191% (need <= +3500)"
margin_diff: -37.57
margin_diff_pct: -75.14
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.634
max_drawdown_pct: -22.567
chg_30m_pct: -7.047
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.384
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0814 CLANK

Coin: [[CLANK-b200cb45]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +12.43% (need +50..+300), 1h +2191% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +12.43% (need +50..+300), 1h +2191% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.84 (need >=0.82)
- [[Rule F3]] PASS: liq $89,205 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 466/217=2.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 7.634%, max drawdown -22.567%, 30m change -7.047%, first touch SL, hypothetical exit STOP -15.384% → LOSS
