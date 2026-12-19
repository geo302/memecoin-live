---
near_miss: "NM-0319"
symbol: "你好"
contract: "0xcc085B4a14c2A861c20b8E35b6e26dBE6593BEd2"
detected_at: "2026-12-09T08:10:22-05:00"
failed_check: "F1"
failed_detail: "5m +25.52% (need +50..+300), 1h +460% (need <= +3500)"
margin_diff: -24.48
margin_diff_pct: -48.96
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.446
max_drawdown_pct: -3.713
chg_30m_pct: -3.713
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.021
hypothetical_outcome: "WIN"
smart_wallet_count: 39
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0319 coin

Coin: [[coin-cc08bed2]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +25.52% (need +50..+300), 1h +460% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +25.52% (need +50..+300), 1h +460% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.24 (need >=0.82)
- [[Rule F3]] PASS: liq $27,527 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 82/41=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 22.446%, max drawdown -3.713%, 30m change -3.713%, first touch TP, hypothetical exit TP 20.021% → WIN
