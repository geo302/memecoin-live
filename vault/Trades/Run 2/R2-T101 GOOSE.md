---
trade: 101
run: 2
symbol: "GOOSE"
name: "Goose in a raincoat"
contract: "0xea7274E422e868701430954909b0a0bB98182335"
pair: "0xc85f89f9db15a41aab68399e339f861f0554b585607d71584bff595c3e812e96"
result: "win"
pnl_usd: 19.886227
pnl_pct: 15.104228
exit_type: "TRAIL"
exit_reason: "Trailing stop hit (runner 15% below peak 1.825e-04; price 1.548e-04) | TP1 leg: sold 50% at 1.649e-04 for $78.15 (P&L $+12.32); total trade P&L $+19.89"
entry_time: "2026-12-21T23:21:56-05:00"
exit_time: "2026-12-21T23:33:19.081849-05:00"
entry_price: 0.000139
exit_price: 0.000155
usd_in: 131.66
hold_time: "11m 23s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 78342.93
peak_price: 0.000182
max_drawdown_pct: -15.140852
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
smart_wallet_count: 24
smart_wallets: ["0x4d4736f8e1d6156cce4d3b0f79975b61985c69dd", "0x50b73fd5c1ac8aa7a01ee84f0a8140bbfe703e69", "0xd5823fc464e78815722ab53d3743eb6cc87e1b46", "0x15aca3c1738e5edeaa4d04302c59b9a80d7dd045", "0x55dea94418e2aa179908ccfe7440c1a2ac742a04", "0x3f6226f6d582e4750d0b6bed7eba24df4489bfb9", "0x6e115727704a986c4b77c2f5b5140acfca0e6bc0", "0x6e523855dc2a01267620317c14b637a576c2e81e", "0x792c83f4ac0a16c2f8934b509eaf7406a6cd7727", "0x97bf6c44e0e213323b206d520c47568606970c8a", "0xca331e8ae94d1788bfc707843ba3c7c9802b3210", "0x3e93ebb40bd367adf3fd95b38cf2f749dae0d752", "0x4096793d4e0c325d216814700f320e310b8520bb", "0x4dead6a05c27c9eba178c748fa83d1fbb2e83c3d", "0x690f09094bf880ffe1e8a6e94a2c0292ba01adc5", "0xbfe2d6173f9a2c19b0336a8c9808db6ce7fda17b", "0xc76dabc4f8adbdfe533b2c9b3621cdcb53764edc", "0xc82d47c3b594c44f8d8bfc4d128730ef9b986099", "0x16a6056c9b9941a5bb17dbc731c31d2ee0537a5c", "0xfeedbf9b9c6fa0b17de080975e46c305b330db1c", "0x0d0a9d49bd7ac504383acd88e5f712b259ea9c21", "0x60fde6ea85baacf1bc33328ac0eb53523a60b487", "0xe9adbd7873be1d321f1e639289a0f4de4540a202", "0xcf4929291bc34611bff454046a06bc9bbaac94fa"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: false
tags: ["trade", "run2", "win", "exit/trail"]
---
# R2-T101 GOOSE

Coin: [[GOOSE-ea722335]]  ·  Exit: [[Exit TRAIL]]  ·  Run: [[Trades Run 2]]

**Result:** WIN +15.10% ($+19.8862)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +131% (need +50..+300), 1h +859% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] **PASS**: liq $78,343 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 138/17=8.12 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001448->0.0001398 (-3.5%, need -5%..+10%), liq $78,343->$76,702 (-2.1%, need >=-5%), 5m +123% (need +50..+300), buys/sells 140/19=7.37 (need >=2)
- [[Rule b]] **PASS**: score 19.84 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 24 → [[Smart Wallets]]

**F7 detail:** F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## Why I entered
winner_pattern: 1h +859% 5m +131%, 1h buys/sells 138/17, vol1h/liq 0.84, score 19.84; smart wallets 24 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $263.33 (1% of $78,343 liq = $783.43, cap 5% eq $526.66, 95% cash $10,006.52; binding: cap 5% eq; x0.5 young pool <1h (age 5m) from $526.66); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +131% (need +50..+300), 1h +859% (need <= +3500); F2 PASS vol1h/liq 0.84 (need >=0.82); F3 PASS liq $78,343 (need >=$20k); F4 PASS buys/sells 138/17=8.12 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001448->0.0001398 (-3.5%, need -5%..+10%), liq $78,343->$76,702 (-2.1%, need >=-5%), 5m +123% (need +50..+300), buys/sells 140/19=7.37 (need >=2)

## Exit
Trailing stop hit (runner 15% below peak 1.825e-04; price 1.548e-04) | TP1 leg: sold 50% at 1.649e-04 for $78.15 (P&L $+12.32); total trade P&L $+19.89

## Mistake
None (win +15.1%, $+19.89): Trailing stop hit (runner 15% below peak 1.825e-04; price 1.548e-04) | TP1 leg: sold 50% at 1.649e-04 for $78.15 (P&L $+12.32); total trade P&L $+19.89. trail exit -15.1% from peak 0.0001825 (peak +31.6% vs entry); re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #99 closed 218 min earlier (win)

## Lesson
What worked: entry score 19.84, liq $78,343; 5m +131% / 1h +859%; vol1h/liq 0.84; 1h buys/sells 138/17; held 11m 23s; trail exit -15.1% from peak 0.0001825 (peak +31.6% vs entry); re-entry: same ticker, DIFFERENT contract (copycat/relaunch) as #99 closed 218 min earlier (win). Count this profile as a pattern win; do not treat an upside gap above +25% as the expected payoff.

Lesson topics: [[Lesson - What worked (wins)]], [[Lesson - Stop gaps]], [[Lesson - Re-entry and copycat tickers]], [[Lesson - Trailing stops]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xc85f89f9db15a41aab68399e339f861f0554b585607d71584bff595c3e812e96
