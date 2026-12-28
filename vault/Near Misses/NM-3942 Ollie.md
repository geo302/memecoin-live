---
near_miss: "NM-3942"
symbol: "Ollie"
contract: "0x0D80374D21df9a813Df6F1247Fd3Eb5434D784C4"
detected_at: "2026-12-23T14:30:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/72=1.03 (need >=2)"
margin_diff: -0.972
margin_diff_pct: -48.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.65
max_drawdown_pct: 0.0
chg_30m_pct: 24.65
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.181
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3942 Ollie

Coin: [[Ollie-0d8084c4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/72=1.03 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +164% (need +50..+300), 1h +164% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.13 (need >=0.82)
- [[Rule F3]] PASS: liq $37,810 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/72=1.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.65%, max drawdown 0.0%, 30m change 24.65%, first touch TP, hypothetical exit TP 22.181% → WIN
