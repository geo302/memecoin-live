---
near_miss: "NM-4845"
symbol: "PEPE++"
contract: "0x8588Ba121F04C92c9361bcC9f8e4ECaEBB861e26"
detected_at: "2026-12-25T20:14:47-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.33 (need >=0.82)"
margin_diff: -0.49
margin_diff_pct: -59.76
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 84.972
max_drawdown_pct: -6.968
chg_30m_pct: 84.972
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 18.943
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4845 PEPE

Coin: [[PEPE-85881e26]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.33 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +78.11% (need +50..+300), 1h +113% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.33 (need >=0.82)
- [[Rule F3]] PASS: liq $30,499 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 49/7=7.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 84.972%, max drawdown -6.968%, 30m change 84.972%, first touch TP, hypothetical exit TP 18.943% → WIN
