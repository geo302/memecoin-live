---
near_miss: "NM-1557"
symbol: "Ollie"
contract: "0xC1eed66631CC477072f187d0411d34b292b0A20D"
detected_at: "2026-12-17T18:40:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/70=1.11 (need >=2)"
margin_diff: -0.886
margin_diff_pct: -44.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.854
max_drawdown_pct: -4.375
chg_30m_pct: 2.854
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.817
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1557 Ollie

Coin: [[Ollie-c1eea20d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/70=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +191% (need +50..+300), 1h +191% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $36,898 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/70=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.854%, max drawdown -4.375%, 30m change 2.854%, first touch neither, hypothetical exit F6_TIME 0.817% → WIN
