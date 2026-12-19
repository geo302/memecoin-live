---
near_miss: "NM-2026"
symbol: "Santa"
contract: "0x7184Bc97fe112Ffa01408A4CFbe988c40A202B4B"
detected_at: "2026-12-18T23:15:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 118/72=1.64 (need >=2)"
margin_diff: -0.361
margin_diff_pct: -18.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.709
max_drawdown_pct: -0.427
chg_30m_pct: 1.709
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.305
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2026 Santa

Coin: [[Santa-71842b4b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 118/72=1.64 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +113% (need +50..+300), 1h +613% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.80 (need >=0.82)
- [[Rule F3]] PASS: liq $27,041 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 118/72=1.64 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.709%, max drawdown -0.427%, 30m change 1.709%, first touch neither, hypothetical exit F6_TIME -0.305% → LOSS
