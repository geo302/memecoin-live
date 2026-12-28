---
near_miss: "NM-0151"
symbol: "Blep"
contract: "0xED1228Ee35E197dB9EDEBd6f09966041656651aa"
detected_at: "2026-12-05T14:14:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 628/456=1.38 (need >=2)"
margin_diff: -0.623
margin_diff_pct: -31.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 46.933
max_drawdown_pct: -34.713
chg_30m_pct: 10.224
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -21.403
hypothetical_outcome: "LOSS"
smart_wallet_count: 5
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0151 Blep

Coin: [[Blep-ed1251aa]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 628/456=1.38 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +50.91% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 8.40 (need >=0.82)
- [[Rule F3]] PASS: liq $31,705 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 628/456=1.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.75 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 100% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 46.933%, max drawdown -34.713%, 30m change 10.224%, first touch SL, hypothetical exit STOP -21.403% → LOSS
