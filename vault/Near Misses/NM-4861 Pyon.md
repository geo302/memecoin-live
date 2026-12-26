---
near_miss: "NM-4861"
symbol: "Pyon"
contract: "0x36a56ff9deC54658E68Ce0bDE4762b9E2F2604A0"
detected_at: "2026-12-25T21:02:30-05:00"
failed_check: "F1"
failed_detail: "5m +305% (need +50..+300), 1h +305% (need <= +3500)"
margin_diff: 5.0
margin_diff_pct: 1.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.131
max_drawdown_pct: -21.402
chg_30m_pct: 17.131
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -22.959
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-4861 Pyon

Coin: [[Pyon-36a504a0]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +305% (need +50..+300), 1h +305% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +305% (need +50..+300), 1h +305% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $20,850 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 39/17=2.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.131%, max drawdown -21.402%, 30m change 17.131%, first touch SL, hypothetical exit STOP -22.959% → LOSS
