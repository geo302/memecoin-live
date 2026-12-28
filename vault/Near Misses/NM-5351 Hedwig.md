---
near_miss: "NM-5351"
symbol: "Hedwig"
contract: "0x1b03D62e22756B00f326c4Dc47cD158A155a2DBF"
detected_at: "2026-12-27T00:12:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 172/107=1.61 (need >=2)"
margin_diff: -0.393
margin_diff_pct: -19.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -6.442
chg_30m_pct: -6.442
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -8.295
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5351 Hedwig

Coin: [[Hedwig-1b032dbf]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 172/107=1.61 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +295% (need +50..+300), 1h +295% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.68 (need >=0.82)
- [[Rule F3]] PASS: liq $47,172 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 172/107=1.61 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.89 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -6.442%, 30m change -6.442%, first touch neither, hypothetical exit F6_TIME -8.295% → LOSS
