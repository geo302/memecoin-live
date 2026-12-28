---
near_miss: "NM-1660"
symbol: "e/opt"
contract: "0x80feA3f60645d30C329fCF64415CC34F8cc88B07"
detected_at: "2026-12-18T02:26:19-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.47 (need >=0.82)"
margin_diff: -0.346
margin_diff_pct: -42.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 123.524
max_drawdown_pct: 0.0
chg_30m_pct: 59.843
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 62.659
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-1660 eopt

Coin: [[eopt-80fe8b07]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.47 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +112% (need +50..+300), 1h +112% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.47 (need >=0.82)
- [[Rule F3]] PASS: liq $27,463 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 45/15=3.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 123.524%, max drawdown 0.0%, 30m change 59.843%, first touch TP, hypothetical exit TP 62.659% → WIN
