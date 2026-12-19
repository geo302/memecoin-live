---
near_miss: "NM-0803"
symbol: "VIOR"
contract: "0xaAcC727Af0Bc8b4B8c86bbb2Cbe598870cBD5A57"
detected_at: "2026-12-15T11:34:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/45=1.38 (need >=2)"
margin_diff: -0.622
margin_diff_pct: -31.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 70.41
max_drawdown_pct: -28.393
chg_30m_pct: 70.41
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -22.532
hypothetical_outcome: "LOSS"
smart_wallet_count: 28
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0803 VIOR

Coin: [[VIOR-aacc5a57]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/45=1.38 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +89.69% (need +50..+300), 1h +170% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $51,194 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/45=1.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, top10 17.2%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 70.41%, max drawdown -28.393%, 30m change 70.41%, first touch SL, hypothetical exit STOP -22.532% → LOSS
