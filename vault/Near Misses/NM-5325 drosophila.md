---
near_miss: "NM-5325"
symbol: "drosophila"
contract: "0x705F1dc0c3fdf40df8d15EBE0788eE6a2323dF85"
detected_at: "2026-12-26T22:55:29-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.65 (need >=0.82)"
margin_diff: -0.173
margin_diff_pct: -21.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.355
max_drawdown_pct: 0.0
chg_30m_pct: 42.355
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.457
hypothetical_outcome: "WIN"
smart_wallet_count: 14
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5325 drosophila

Coin: [[drosophila-705fdf85]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.65 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +145% (need +50..+300), 1h +145% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.65 (need >=0.82)
- [[Rule F3]] PASS: liq $37,128 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 78/38=2.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.75 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 42.355%, max drawdown 0.0%, 30m change 42.355%, first touch TP, hypothetical exit TP 22.457% → WIN
