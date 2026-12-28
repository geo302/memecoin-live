---
near_miss: "NM-1900"
symbol: "AGI"
contract: "0x5874B48370d9e6A5dB66951e92C92AbC7B86eEE3"
detected_at: "2026-12-18T16:34:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/62=1.16 (need >=2)"
margin_diff: -0.839
margin_diff_pct: -41.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.042
max_drawdown_pct: -0.289
chg_30m_pct: 17.042
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.725
hypothetical_outcome: "WIN"
smart_wallet_count: 5
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1900 AGI

Coin: [[AGI-5874eee3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/62=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +207% (need +50..+300), 1h +207% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $39,518 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/62=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.042%, max drawdown -0.289%, 30m change 17.042%, first touch neither, hypothetical exit TIME_30M 14.725% → WIN
