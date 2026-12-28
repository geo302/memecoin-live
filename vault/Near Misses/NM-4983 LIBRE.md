---
near_miss: "NM-4983"
symbol: "LIBRE"
contract: "0x3B55bf2E1D277b9cf8b13Dbd07Dc5261EF9e15B0"
detected_at: "2026-12-26T03:24:11-05:00"
failed_check: "F1"
failed_detail: "5m +10.48% (need +50..+300), 1h +464% (need <= +3500)"
margin_diff: -39.52
margin_diff_pct: -79.04
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.216
max_drawdown_pct: 0.0
chg_30m_pct: 14.784
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.278
hypothetical_outcome: "WIN"
smart_wallet_count: 62
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-4983 LIBRE

Coin: [[LIBRE-3b5515b0]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +10.48% (need +50..+300), 1h +464% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +10.48% (need +50..+300), 1h +464% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $58,752 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 146/59=2.47 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.58 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 32.216%, max drawdown 0.0%, 30m change 14.784%, first touch TP, hypothetical exit TP 20.278% → WIN
