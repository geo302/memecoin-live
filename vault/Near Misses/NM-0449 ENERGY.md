---
near_miss: "NM-0449"
symbol: "ENERGY"
contract: "0x84453F1408de6930338Cb6B4DF104428a20e8D62"
detected_at: "2026-12-12T00:22:55-05:00"
failed_check: "F1"
failed_detail: "5m +606% (need +50..+300), 1h +751% (need <= +3500)"
margin_diff: 306.0
margin_diff_pct: 102.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 53.027
max_drawdown_pct: 0.0
chg_30m_pct: 10.654
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.279
hypothetical_outcome: "WIN"
smart_wallet_count: 41
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0449 ENERGY

Coin: [[ENERGY-84458d62]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +606% (need +50..+300), 1h +751% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +606% (need +50..+300), 1h +751% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $70,440 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 159/51=3.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 53.027%, max drawdown 0.0%, 30m change 10.654%, first touch TP, hypothetical exit TP 21.279% → WIN
