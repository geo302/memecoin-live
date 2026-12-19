---
near_miss: "NM-1193"
symbol: "meme"
contract: "0x72F8D4DbC2112187a64AeAe7cbF12e9EA242F391"
detected_at: "2026-12-16T19:22:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/66=1.23 (need >=2)"
margin_diff: -0.773
margin_diff_pct: -38.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.791
max_drawdown_pct: -3.3
chg_30m_pct: -3.3
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.215
hypothetical_outcome: "LOSS"
smart_wallet_count: 12
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1193 meme

Coin: [[meme-72f8f391]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/66=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +215% (need +50..+300), 1h +215% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $36,215 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/66=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.791%, max drawdown -3.3%, 30m change -3.3%, first touch neither, hypothetical exit F6_TIME -5.215% → LOSS
