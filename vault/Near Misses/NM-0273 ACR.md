---
near_miss: "NM-0273"
symbol: "ACR"
contract: "0x06e47b20dB0153d7b598f1B14450aDD1cf0d7502"
detected_at: "2026-12-08T08:00:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 159/126=1.26 (need >=2)"
margin_diff: -0.738
margin_diff_pct: -36.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.235
max_drawdown_pct: -49.88
chg_30m_pct: -49.828
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -11.692
hypothetical_outcome: "LOSS"
smart_wallet_count: 55
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0273 ACR

Coin: [[ACR-06e47502]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 159/126=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +58.85% (need +50..+300), 1h +116% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.46 (need >=0.82)
- [[Rule F3]] PASS: liq $61,006 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 159/126=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.99 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, top10 19.9%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 15.235%, max drawdown -49.88%, 30m change -49.828%, first touch SL, hypothetical exit BREAKEVEN -11.692% → LOSS
