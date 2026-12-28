---
near_miss: "NM-0336"
symbol: "CHIPS"
contract: "0x29ae0b3b224C2A0DD99EBAFd98a0063cccA07777"
detected_at: "2026-12-09T11:52:50-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.60 (need >=0.82)"
margin_diff: -0.217
margin_diff_pct: -26.46
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.078
max_drawdown_pct: 0.0
chg_30m_pct: 15.078
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.799
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0336 CHIPS

Coin: [[CHIPS-29ae7777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.60 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +179% (need +50..+300), 1h +205% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.60 (need >=0.82)
- [[Rule F3]] PASS: liq $21,216 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 86/40=2.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.9 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.078%, max drawdown 0.0%, 30m change 15.078%, first touch neither, hypothetical exit TIME_30M 12.799% → WIN
