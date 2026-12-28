---
near_miss: "NM-0102"
symbol: "CoinHead"
contract: "0x52D10d16FdC43572193Af83FA2d4a19154fbB49F"
detected_at: "2026-12-02T11:00:28-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.65 (need >=0.82)"
margin_diff: -0.172
margin_diff_pct: -20.98
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 184.578
max_drawdown_pct: -22.611
chg_30m_pct: 182.756
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 61.537
hypothetical_outcome: "WIN"
smart_wallet_count: 20
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0102 CoinHead

Coin: [[CoinHead-52d1b49f]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.65 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +141% (need +50..+150)
- [[Rule F2]] FAIL: vol1h/liq 0.65 (need >=0.82)
- [[Rule F3]] PASS: liq $46,816 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 53/17=3.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.88 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 184.578%, max drawdown -22.611%, 30m change 182.756%, first touch TP, hypothetical exit TP 61.537% → WIN
