---
near_miss: "NM-1342"
symbol: "Binu"
contract: "0x708bdc16436468a51CFaACAb93e2DEE58500AcB9"
detected_at: "2026-12-17T06:03:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 107/89=1.20 (need >=2)"
margin_diff: -0.798
margin_diff_pct: -39.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -11.146
chg_30m_pct: -11.146
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.906
hypothetical_outcome: "LOSS"
smart_wallet_count: 22
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1342 Binu

Coin: [[Binu-708bacb9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 107/89=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +252% (need +50..+300), 1h +252% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.13 (need >=0.82)
- [[Rule F3]] PASS: liq $40,171 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 107/89=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -11.146%, 30m change -11.146%, first touch SL, hypothetical exit STOP -12.906% → LOSS
