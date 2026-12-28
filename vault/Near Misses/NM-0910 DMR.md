---
near_miss: "NM-0910"
symbol: "DMR"
contract: "0x0573Ffe35cf004728415B37E8D84B8290a4e466f"
detected_at: "2026-12-15T20:40:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/65=1.12 (need >=2)"
margin_diff: -0.877
margin_diff_pct: -43.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.741
max_drawdown_pct: -2.041
chg_30m_pct: 22.741
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.31
hypothetical_outcome: "WIN"
smart_wallet_count: 6
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0910 DMR

Coin: [[DMR-0573466f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/65=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +163% (need +50..+300), 1h +163% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $33,858 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/65=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.741%, max drawdown -2.041%, 30m change 22.741%, first touch TP, hypothetical exit TP 20.31% → WIN
