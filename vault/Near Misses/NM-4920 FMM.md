---
near_miss: "NM-4920"
symbol: "FMM"
contract: "0x22339e4131DC192B8057C13463F98A55c3FBe20C"
detected_at: "2026-12-25T23:49:39-05:00"
failed_check: "F4"
failed_detail: "buys/sells 53/49=1.08 (need >=2)"
margin_diff: -0.918
margin_diff_pct: -45.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 59.817
max_drawdown_pct: 0.0
chg_30m_pct: 59.817
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.439
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4920 FMM

Coin: [[FMM-2233e20c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 53/49=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +124% (need +50..+300), 1h +124% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $35,010 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 53/49=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 59.817%, max drawdown 0.0%, 30m change 59.817%, first touch TP, hypothetical exit TP 33.439% → WIN
