---
near_miss: "NM-0307"
symbol: "ACR"
contract: "0xb20000000000000000000043f2e44D0238429eF9"
detected_at: "2026-12-09T01:55:28-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.55 (need >=0.82)"
margin_diff: -0.266
margin_diff_pct: -32.44
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 50.34
max_drawdown_pct: 0.0
chg_30m_pct: 50.34
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.31
hypothetical_outcome: "WIN"
smart_wallet_count: 11
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0307 ACR

Coin: [[ACR-b2009ef9]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.55 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +61.22% (need +50..+300), 1h +118% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.55 (need >=0.82)
- [[Rule F3]] PASS: liq $27,684 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 49/22=2.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 50.34%, max drawdown 0.0%, 30m change 50.34%, first touch TP, hypothetical exit TP 23.31% → WIN
