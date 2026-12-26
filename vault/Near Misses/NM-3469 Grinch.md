---
near_miss: "NM-3469"
symbol: "Grinch"
contract: "0xa300a757cc75AF762FfBf6406E458C6BD479fF92"
detected_at: "2026-12-22T07:53:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/62=1.24 (need >=2)"
margin_diff: -0.758
margin_diff_pct: -37.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 57.568
max_drawdown_pct: 0.0
chg_30m_pct: 57.568
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 44.049
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3469 Grinch

Coin: [[Grinch-a300ff92]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/62=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +169% (need +50..+300), 1h +169% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $36,147 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/62=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 57.568%, max drawdown 0.0%, 30m change 57.568%, first touch TP, hypothetical exit TP 44.049% → WIN
