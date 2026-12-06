---
near_miss: "NM-0154"
symbol: "Blep"
contract: "0xED1228Ee35E197dB9EDEBd6f09966041656651aa"
detected_at: "2026-12-05T15:22:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 568/550=1.03 (need >=2)"
margin_diff: -0.967
margin_diff_pct: -48.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 37.406
max_drawdown_pct: -99.831
chg_30m_pct: -99.831
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.806
hypothetical_outcome: "WIN"
smart_wallet_count: 5
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0154 Blep

Coin: [[Blep-ed1251aa]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 568/550=1.03 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +52.29% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 4.40 (need >=0.82)
- [[Rule F3]] PASS: liq $62,857 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 568/550=1.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/?%, top10 5.8%, LP locked 100% (info only, not a gate), hp no]

## 30-minute tracking
status done, max gain 37.406%, max drawdown -99.831%, 30m change -99.831%, first touch TP, hypothetical exit TP 33.806% → WIN
