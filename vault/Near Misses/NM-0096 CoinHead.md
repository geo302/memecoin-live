---
near_miss: "NM-0096"
symbol: "CoinHead"
contract: "0xDe5EF4B90ba09aa52e28F78cf7125cfEF4342601"
detected_at: "2026-12-02T09:28:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 1674/1393=1.20 (need >=2)"
margin_diff: -0.798
margin_diff_pct: -39.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 75.098
max_drawdown_pct: -37.746
chg_30m_pct: -25.551
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 48.091
hypothetical_outcome: "WIN"
smart_wallet_count: 28
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0096 CoinHead

Coin: [[CoinHead-de5e2601]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 1674/1393=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +144% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 8.40 (need >=0.82)
- [[Rule F3]] PASS: liq $36,622 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 1674/1393=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [top10 19.5%, hp no; not reported (non-blocking): GoPlus taxes]

## 30-minute tracking
status done, max gain 75.098%, max drawdown -37.746%, 30m change -25.551%, first touch TP, hypothetical exit TP 48.091% → WIN
