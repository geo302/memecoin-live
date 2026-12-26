---
trade: 87
run: 2
symbol: "RLHF"
name: "Rolf"
contract: "0xb2000000000000000000003a575361A3661a8923"
pair: "0xbf58c809c78832fe35ec15a2243f380a0be9ded4b8953c2ed8cbc3e0a6364c51"
result: "loss"
pnl_usd: -2.24282
pnl_pct: -1.693845
exit_type: "BREAKEVEN"
exit_reason: "Breakeven stop hit (price 7.756e-05 <= stop 8.014e-05 = entry +2%, armed 08:14:55)"
entry_time: "2026-12-20T08:14:47-05:00"
exit_time: "2026-12-20T08:14:59.438539-05:00"
entry_price: 7.9e-05
exit_price: 7.7e-05
usd_in: 132.41
hold_time: "0m 12s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 54955.5
peak_price: 8.8e-05
max_drawdown_pct: -12.002689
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
smart_wallet_count: 29
smart_wallets: ["0x3be898e54e76edc34b9d4eaf4775402432b4f29b", "0x7c4541193a4928d14eb37e645adee082bce84ab9", "0x9fbd0eaa6d023d74a065554641ee0fd2bd230f4f", "0xf8e5dd597ffdc9f82b10d816303a34b73d31f749", "0xf9d139d486a062e40e9571fe34d44837d5a7db58", "0x4d30fe2e58c9e227574b0fccc60b268c0eb94747", "0x4998c81cc878920a5580376e8761dd7892be57b3", "0x729279fc00ec750c819dfb6abc92151e0fff30c2", "0x48045c559bb671fa7f288566ea330f4d08ef7f86", "0x17983eb23c98d076d3c682ec531c8350c151b1b8", "0x619f77517ce3c9b12c419860a99059a1a34fb086", "0x82e8ab7363fb870e7269af88a8bd10ab5a8677cd", "0x69812597571d7c9a6e31299d65a867dee6ce7d07", "0x7a832d7eb39c062fc1c2f698e327b81415c4a5ee", "0x9b15ca116360750fa29b50e463fbb148974e5570", "0x50468be049e22e56a3ff48a5830b6a047332182f", "0xfceff75a34afaeef6a29110617a6e9b299d250bd", "0x3cbd6781a131cc61c5217193300c4fecc843fd45", "0x8da79c8c7488a59f193954ca9b26675fe6614e56", "0xba3ac3468a8dafcaafd321922adbc86237024756", "0xabb15ac775790cd6bcfd592ce9b3af1b787760fc", "0xa1f1846cda17c561c96151e01896e49ce7270eec", "0xe519220b2267f654631b011fde1992ff56feb237", "0x188e411e3c1a63e6041b9391d292156da0a1b60f", "0x898dd1139511b4ee749e30b4c93325eca27d5bdc", "0xec1716d403f5e332848cd6579a5a3888fc732f78", "0x6f96fbef876db3aa7b41b6e3a8c1cd259d0607a5", "0x28dc17740585d46876e338bc1d3b14b3587b9926", "0xbbb9469e7b1f047ed049f1609b18325084044111"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "loss", "exit/breakeven"]
---
# R2-T87 RLHF

Coin: [[RLHF-b2008923]]  ·  Exit: [[Exit BREAKEVEN]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -1.69% ($-2.2428)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +111% (need +50..+300), 1h +411% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.32 (need >=0.82)
- [[Rule F3]] **PASS**: liq $54,956 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 134/60=2.23 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 7.954e-05->8.368e-05 (+5.2%, need -5%..+10%), liq $54,956->$56,773 (+3.3%, need >=-5%), 5m +122% (need +50..+300), buys/sells 138/64=2.16 (need >=2)
- [[Rule b]] **PASS**: score 14.79 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 29 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +411% 5m +111%, 1h buys/sells 134/60, vol1h/liq 1.32, score 14.79; smart wallets 29 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $264.81 (1% of $54,956 liq = $549.56, cap 5% eq $529.62, 95% cash $10,062.75; binding: cap 5% eq; x0.5 young pool <1h (age 7m) from $529.62); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +111% (need +50..+300), 1h +411% (need <= +3500); F2 PASS vol1h/liq 1.32 (need >=0.82); F3 PASS liq $54,956 (need >=$20k); F4 PASS buys/sells 134/60=2.23 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 7.954e-05->8.368e-05 (+5.2%, need -5%..+10%), liq $54,956->$56,773 (+3.3%, need >=-5%), 5m +122% (need +50..+300), buys/sells 138/64=2.16 (need >=2)

## Exit
Breakeven stop hit (price 7.756e-05 <= stop 8.014e-05 = entry +2%, armed 08:14:55)

## Mistake
Loss -1.7% ($-2.24): Breakeven stop hit (price 7.756e-05 <= stop 8.014e-05 = entry +2%, armed 08:14:55). stop gap: market 7.756e-05 was 3.2% below the stop 8.014e-05; filled -1.7% vs planned -10%. Entry facts: entry score 14.79, liq $54,956; 5m +111% / 1h +411%; vol1h/liq 1.32; 1h buys/sells 134/60; held 0m 12s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Breakeven stop]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0xbf58c809c78832fe35ec15a2243f380a0be9ded4b8953c2ed8cbc3e0a6364c51
