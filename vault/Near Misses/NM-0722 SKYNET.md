---
near_miss: "NM-0722"
symbol: "SKYNET"
contract: "0x4876B6604C071E5A57C3f3E40193aAA3781b3ba3"
detected_at: "2026-12-14T20:29:00-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.32 (need >=0.82)"
margin_diff: -0.505
margin_diff_pct: -61.59
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 336.399
max_drawdown_pct: -19.108
chg_30m_pct: 186.894
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -20.71
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0722 SKYNET

Coin: [[SKYNET-48763ba3]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.32 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +161% (need +50..+300), 1h +161% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.32 (need >=0.82)
- [[Rule F3]] PASS: liq $31,051 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 36/8=4.50 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 18.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 336.399%, max drawdown -19.108%, 30m change 186.894%, first touch SL, hypothetical exit STOP -20.71% → LOSS
