---
trade: 45
run: 2
symbol: "CHIPS"
name: "ChipWorks"
contract: "0x9abE12f41a747c51013e2aAe048b1395aFfE4C39"
pair: "0x0d911be22fee250bf2528f485a68f6817771582d260f5f5f6f67f6b6dcbdc99b"
result: "loss"
pnl_usd: -154.8
pnl_pct: -100.0
exit_type: "OTHER"
exit_reason: "Write-off: rug-liquidity-pulled - all pool liquidity removed on-chain 2026-12-09 11:27:09 ET (block 68216267, tx 0xb7320a4686d6b51d.., by 0xa1fc1d9fe35b22d5e7c33a421049b04f03ce4ad7); no executable sell quote (KyberSwap: route not found; Uniswap V4Quoter: revert; active liquidity 0) -> remaining 476,875,595 tokens booked at $0 [rio25-writeoff]"
entry_time: "2026-12-09T11:26:41-05:00"
exit_time: "2026-12-09T11:27:09-05:00"
entry_price: 0.0
exit_price: 0.0
usd_in: 154.8
hold_time: "0h 00m 28s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 30960.1
peak_price: 0.0
max_drawdown_pct: -4.379336
checks_source: "live entry checks"
check_F1: "PASS"
check_F2: "PASS"
check_F3: "PASS"
check_F4: "PASS"
check_F5: "PASS"
check_F7: "PASS"
check_F8: "PASS"
check_b: "PASS"
check_WP: "PASS"
f7_status: "PASS"
f7_reasons: []
smart_wallet_count: 6
smart_wallets: ["0x5ebfb4019b0aadfae211ba2e804af487c8305aaf", "0xe5475b467e24f26dfef1a776345575b074bfa3b8", "0x757c2718ec8a0cccbe0c34e5b69ef25d9c00bf95", "0x4f6a5ac381e9eb867f3410f720894e3ef6b7f80a", "0x7bf7c27e7691ce082a75727aab246ad6aae62752", "0x6eb124a834eb3144bc74b76bc4976d7e6fe1ba88"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: false
tags: ["trade", "run2", "loss", "exit/other"]
---
# R2-T45 CHIPS

Coin: [[CHIPS-9abe4c39]]  ·  Exit: [[Exit OTHER]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -100.00% ($-154.8000)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +173% (need +50..+300), 1h +214% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] **PASS**: liq $30,960 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 48/20=2.40 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 3.824e-07->4.06e-07 (+6.2%, need -5%..+10%), liq $30,960->$32,279 (+4.3%, need >=-5%), 5m +190% (need +50..+300), buys/sells 50/21=2.38 (need >=2)
- [[Rule b]] **PASS**: score 14.64 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 6 → [[Smart Wallets]]

**F7 detail:** F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## Why I entered
winner_pattern: 1h +214% 5m +173%, 1h buys/sells 48/20, vol1h/liq 0.84, score 14.64; smart wallets 6 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $154.80 (1% of $30,960 liq = $309.60, cap 5% eq $531.62, 95% cash $10,100.69; binding: 1% liq; x0.5 young pool <1h (age 6m) from $309.60); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +173% (need +50..+300), 1h +214% (need <= +3500); F2 PASS vol1h/liq 0.84 (need >=0.82); F3 PASS liq $30,960 (need >=$20k); F4 PASS buys/sells 48/20=2.40 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 3.824e-07->4.06e-07 (+6.2%, need -5%..+10%), liq $30,960->$32,279 (+4.3%, need >=-5%), 5m +190% (need +50..+300), buys/sells 50/21=2.38 (need >=2)

## Exit
Write-off: rug-liquidity-pulled - all pool liquidity removed on-chain 2026-12-09 11:27:09 ET (block 68216267, tx 0xb7320a4686d6b51d.., by 0xa1fc1d9fe35b22d5e7c33a421049b04f03ce4ad7); no executable sell quote (KyberSwap: route not found; Uniswap V4Quoter: revert; active liquidity 0) -> remaining 476,875,595 tokens booked at $0 [rio25-writeoff]

## Mistake
Loss -100.0% ($-154.80): Write-off: rug-liquidity-pulled - all pool liquidity removed on-chain 2026-12-09 11:27:09 ET (block 68216267, tx 0xb7320a4686d6b51d.., by 0xa1fc1d9fe35b22d5e7c33a421049b04f03ce4ad7); no executable sell quote (KyberSwap: route not found; Uniswap V4Quoter: revert; active liquidity 0) -> remaining 476,875,595 tokens booked at $0 [rio25-writeoff]. no rule flag tripped. Entry facts: entry score 14.64, liq $30,960; 5m +173% / 1h +214%; vol1h/liq 0.84; 1h buys/sells 48/20; held 0h 00m 28s.

## Lesson
passed every filter; record as profile variance and re-check the profile after 10 more trades.

Lesson topics: [[Lesson - Rugs and liquidity pulls]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x0d911be22fee250bf2528f485a68f6817771582d260f5f5f6f67f6b6dcbdc99b
