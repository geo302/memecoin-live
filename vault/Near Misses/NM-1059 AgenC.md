---
near_miss: "NM-1059"
symbol: "AgenC"
contract: "0xAb04C6d89135dBC7b75d484a6d4196754a2F5F1B"
detected_at: "2026-12-16T08:43:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/70=1.11 (need >=2)"
margin_diff: -0.886
margin_diff_pct: -44.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.833
max_drawdown_pct: -2.286
chg_30m_pct: 26.833
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.321
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1059 AgenC

Coin: [[AgenC-ab045f1b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/70=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +189% (need +50..+300), 1h +189% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $34,983 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/70=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 26.833%, max drawdown -2.286%, 30m change 26.833%, first touch TP, hypothetical exit TP 24.321% → WIN
