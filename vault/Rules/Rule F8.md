---
rule: "Rule F8"
linked: 34
failed: 3
tags: ["rule"]
---
# Rule F8

Entry gate F8 (added 2026-11-24 after SVAG #5): after a candidate passes everything, wait ~25s from the scout quote and re-quote; skip if price is > 5% below the scout price, liquidity is > 5% below the scout liquidity, or the fresh 5m change (F1) / 1h buys/sells (F4) now fail. Since 2026-11-24 (SEAL #7) the re-quote is a cache-busted fetch of the exact pair; if it is byte-identical to the scout (price + liquidity + txns) after one retry, or the fetch fails, F8 fails as stale.

[[Rules]]

Linked notes: 34 (3 failed or near-miss)

- [[R2-T6 Circel]] PASS
- [[R2-T7 SEAL]] PASS
- [[R2-T8 ROSTRUM]] PASS
- [[R2-T9 JESSE]] PASS
- [[R2-T10 BANK]] PASS
- [[R2-T11 SAOFOIL]] PASS
- [[R2-T12 SVAG]] PASS
- [[R2-T13 ABR]] PASS
- [[R2-T14 BULL]] PASS
- [[R2-T15 ABR]] PASS
- [[R2-T17 CookingCat]] PASS
- [[R2-T16 Baldwiper]] PASS
- [[R2-T18 Baldwiper]] PASS
- [[R2-T19 Warren]] PASS
- [[R2-T20 Warren]] PASS
- [[R2-T21 CookingCat]] PASS
- [[R2-T22 ACR]] PASS
- [[R2-T23 DTCCT]] PASS
- [[R2-T24 ANTS]] PASS
- [[R2-T25 ANTS]] PASS
- [[R2-T26 CAR]] PASS
- [[R2-T27 ACR]] PASS
- [[R2-T29 ACR]] PASS
- [[R2-T30 FAI]] PASS
- [[R2-T31 QI]] PASS
- [[R2-T28 XTX]] PASS
- [[R2-T32 HOPE]] PASS
- [[R2-T33 Blep]] PASS
- [[R2-T34 Pinu]] PASS
- [[R2-T35 CRYPTORESERVEAMERICA]] PASS
- [[R2-T36 UBF]] PASS
- [[NM-0054 SAOFOIL]] NEAR-MISS FAIL
- [[NM-0083 CookingCat]] NEAR-MISS FAIL
- [[NM-0121 ACR]] NEAR-MISS FAIL
