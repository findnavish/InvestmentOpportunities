---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-28 17:51 UTC (Mon Dec 28, 12:51 PM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🟢 open (Mon 12:51) · Tokyo 🔴 closed (Tue 02:51) · Korea 🔴 closed (Tue 02:51) · Hong Kong 🔴 closed (Tue 01:51) · Xetra 🔴 closed (Mon 18:51) · Euronext Amsterdam 🔴 closed (Mon 18:51)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$811,414** | $329,691 (41%) | $481,723 (59%) | -18.86% | -75.24% | 🔴 Risk-off (-14.2%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $811,414), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| – | No trades this hour | | | | | All positions are within their rebalance bands. |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +2.91 | **MU**<br><small>Micron Technology</small> | 739.15 USD | +106% | +8.1% | +110% | -9% | 48 | +0.12 | 8.4% → 10.0% | – | momentum +0.53 · analyst α +0.41 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.57 | **SK hynix**<br><small>000660.KS</small> | 1,133,000 KRW | – | +0.0% | +90% | -26% | 43 | +0.62 | 5.0% → 5.3% | – | momentum +0.35 · quality +0.33 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +1.18 | **AMAT**<br><small>Applied Materials</small> | 298.77 USD | +114% | +10.9% | +20% | -32% | 42 | +0.03 | 5.2% → 5.7% | – | analyst α +0.55 · trend -0.14 |
| 🟢🟢 Strong Buy | +1.04 | **NVDA**<br><small>NVIDIA</small> | 139.96 USD | +134% | +15.3% | -21% | -29% | 46 | +0.47 | 6.7% → 5.9% | – | analyst α +0.66 · momentum -0.35 |
| 🟢🟢 Strong Buy | +0.82 | **MRVL**<br><small>Marvell Technology</small> | 158.36 USD | +86% | +3.1% | +52% | -20% | 48 | -0.12 | 2.8% → 3.0% | – | momentum +0.20 · analyst α +0.19 · ⚠️ rich valuation |
| 🟢 Buy | +0.50 | **TSM**<br><small>TSMC</small> | 343.51 USD | +61% | -2.1% | +15% | -14% | 46 | +0.58 | 3.8% → 3.4% | – | quality +0.28 · analyst α -0.12 |
| 🟢 Buy | +0.46 | **Advantest**<br><small>6857.T</small> | 26,390 JPY | +62% | -2.7% | +28% | -11% | 44 | +0.33 | 2.0% → 1.7% | – | quality +0.16 · analyst α -0.15 · ⚠️ rich valuation |
| 🟢 Buy | +0.37 | **LRCX**<br><small>Lam Research</small> | 180.63 USD | +108% | +9.1% | +5% | -35% | 43 | +0.02 | 2.1% → 1.9% | – | analyst α +0.48 · trend -0.21 |
| 🟢 Buy | +0.33 | **ASML**<br><small>ASML Holding</small> | 1,378.52 USD | +52% | -4.7% | +23% | -13% | 51 | +0.42 | 2.5% → 2.1% | – | analyst α -0.19 · quality +0.18 |
| 🟢 Buy | +0.33 | **Tokyo Electron**<br><small>8035.T</small> | 8,012 JPY | +91% | +5.0% | +33% | -23% | 43 | -0.28 | 1.8% → 1.6% | – | analyst α +0.23 · quality -0.18 |
| 🟢 Buy | +0.28 | **ASX**<br><small>ASE Technology</small> | 30.49 USD | +67% | -0.4% | +92% | -14% | 44 | -0.68 | 1.2% → 1.5% | – | momentum +0.41 · quality -0.28 · ⚠️ rich valuation |
| ⚪ Hold | +0.16 | **Samsung**<br><small>005930.KS</small> | 179,400 KRW | – | +0.0% | +68% | -25% | 45 | -0.26 | 7.6% → 7.6% | – | momentum +0.26 · quality -0.16 · ⚠️ cycle-peak P/E |
| ⚪ Hold | +0.16 | **KLAC**<br><small>KLA Corp</small> | 138.23 USD | +69% | -0.2% | +6% | -24% | 46 | +0.51 | 1.6% → 1.6% | – | quality +0.24 · momentum -0.10 |
| ⚪ Hold | +0.12 | **INTC**<br><small>Intel</small> | 56.92 USD | +104% | +7.8% | +51% | -36% | 46 | -0.62 | 2.0% → 2.0% | – | analyst α +0.36 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| ⚪ Hold | +0.06 | **ASMI**<br><small>ASM.AS</small> | 629.00 EUR | +79% | +1.8% | +10% | -22% | 47 | -0.10 | 0.0% → 0.0% | – | analyst α +0.12 · quality -0.06 |
| ⚪ Hold | +0.05 | **Infineon**<br><small>IFX.DE</small> | 49.26 EUR | +76% | +0.9% | +9% | -15% | 56 | -0.04 | 4.6% → 4.6% | – | analyst α +0.08 · momentum -0.05 |
| ⚪ Hold | -0.17 | **AMD**<br><small>Advanced Micro Devices</small> | 470.10 USD | +32% | -10.5% | +89% | +2% | 50 | -0.15 | 2.1% → 2.1% | – | analyst α -0.48 · momentum +0.30 |
| 🔴 Sell | -0.26 | **Disco**<br><small>6146.T</small> | 45,740 JPY | +79% | +2.2% | -8% | -25% | 49 | +0.06 | 0.0% → 0.0% | – | momentum -0.23 · analyst α +0.15 |
| 🔴 Sell | -0.28 | **GFS**<br><small>GlobalFoundries</small> | 38.19 USD | +99% | +6.9% | +2% | -29% | 48 | -0.21 | 0.0% → 0.0% | – | analyst α +0.27 · momentum -0.14 |
| 🔴 Sell | -0.33 | **ARM**<br><small>Arm Holdings</small> | 183.29 USD | +58% | -5.3% | +45% | -24% | 52 | +0.04 | 0.0% → 0.0% | – | analyst α -0.23 · momentum +0.12 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.38 | **TER**<br><small>Teradyne</small> | 221.08 USD | +102% | +7.7% | +7% | -35% | 44 | -0.31 | 0.0% → 0.0% | – | analyst α +0.31 · quality -0.21 |
| 🔴 Sell | -0.42 | **QCOM**<br><small>Qualcomm</small> | 162.05 USD | +20% | -12.3% | -2% | -6% | 49 | +0.70 | 0.0% → 0.0% | – | analyst α -0.55 · quality +0.43 |
| 🔴 Sell | -0.43 | **SMIC**<br><small>0981.HK</small> | 41.58 HKD | +131% | +16.1% | -29% | -34% | 28 | -0.99 | 0.0% → 0.0% | – | analyst α +0.85 · momentum -0.53 · ⚠️ oversold |
| 🔴 Sell | -0.62 | **AVGO**<br><small>Broadcom</small> | 397.79 USD | +34% | -9.0% | -14% | +8% | 66 | +0.26 | 0.0% → 0.0% | – | analyst α -0.41 · trend +0.32 |
| 🔴 Sell | -0.73 | **TXN**<br><small>Texas Instruments</small> | 292.13 USD | +11% | -14.2% | +56% | +7% | 53 | +0.24 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.25 |
| 🔴🔴 Strong Sell | -0.81 | **CDNS**<br><small>Cadence Design Systems</small> | 276.65 USD | +47% | -5.6% | -7% | -16% | 38 | +0.31 | 0.0% → 0.0% | – | analyst α -0.27 · momentum -0.20 |
| 🔴🔴 Strong Sell | -0.90 | **Shin-Etsu**<br><small>4063.T</small> | 5,503 JPY | +41% | -6.8% | +18% | -13% | 44 | -0.20 | 0.0% → 0.0% | – | analyst α -0.31 · quality -0.11 |
| 🔴🔴 Strong Sell | -0.93 | **ENTG**<br><small>Entegris</small> | 144.06 USD | +20% | -12.4% | +51% | +1% | 48 | -0.02 | 0.0% → 0.0% | – | analyst α -0.66 · trend +0.18 |
| 🔴🔴 Strong Sell | -1.10 | **SNPS**<br><small>Synopsys</small> | 419.37 USD | +36% | -8.4% | -15% | -5% | 44 | +0.14 | 0.0% → 0.0% | – | analyst α -0.36 · momentum -0.30 |
| 🔴🔴 Strong Sell | -2.95 | **AMKR**<br><small>Amkor Technology</small> | 30.41 USD | – | +0.0% | -21% | -44% | 43 | -1.00 | 0.0% → 0.0% | – | quality -0.43 · momentum -0.41 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +2.91"
    Within rebalance band of target 10.0%: no trade. Analyst target 1,520.02 USD vs 739.15 USD (+106%, 46 analysts); de-biased α +8.1% vs CAPM hurdle 14.0%. Downtrend -9% vs 200-day avg; 12-1 mom +110%; RSI 48. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +1.57"
    Within rebalance band of target 5.3%: no trade. No reliable analyst target: α set to 0. Downtrend -26% vs 200-day avg; 12-1 mom +90%; RSI 43. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +1.18"
    Within rebalance band of target 5.7%: no trade. Analyst target 638.94 USD vs 298.77 USD (+114%, 36 analysts); de-biased α +10.9% vs CAPM hurdle 11.6%. Downtrend -32% vs 200-day avg; 12-1 mom +20%; RSI 42. Quality z +0.03 (ROE 36%).

??? success "NVDA (NVDA) — 🟢🟢 Strong Buy, score +1.04"
    Within rebalance band of target 5.9%: no trade. Analyst target 327.70 USD vs 139.96 USD (+134%, 59 analysts); de-biased α +15.3% vs CAPM hurdle 13.9%. Downtrend -29% vs 200-day avg; 12-1 mom -21%; RSI 46. Quality z +0.47 (ROE 101%).

??? success "MRVL (MRVL) — 🟢🟢 Strong Buy, score +0.82"
    Within rebalance band of target 3.0%: no trade. Analyst target 293.88 USD vs 158.36 USD (+86%, 43 analysts); de-biased α +3.1% vs CAPM hurdle 14.1%. Downtrend -20% vs 200-day avg; 12-1 mom +52%; RSI 48. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "TSM (TSM) — 🟢 Buy, score +0.50"
    Within rebalance band of target 3.4%: no trade. Analyst target 552.26 USD vs 343.51 USD (+61%, 20 analysts); de-biased α -2.1% vs CAPM hurdle 10.8%. Downtrend -14% vs 200-day avg; 12-1 mom +15%; RSI 46. Quality z +0.58 (ROE 35%).

??? success "Advantest (6857.T) — 🟢 Buy, score +0.46"
    Within rebalance band of target 1.7%: no trade. Analyst target 42,686 JPY vs 26,390 JPY (+62%, 21 analysts); de-biased α -2.7% vs CAPM hurdle 13.4%. Downtrend -11% vs 200-day avg; 12-1 mom +28%; RSI 44. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? success "LRCX (LRCX) — 🟢 Buy, score +0.37"
    Within rebalance band of target 1.9%: no trade. Analyst target 375.06 USD vs 180.63 USD (+108%, 31 analysts); de-biased α +9.1% vs CAPM hurdle 12.6%. Downtrend -35% vs 200-day avg; 12-1 mom +5%; RSI 43. Quality z +0.02 (ROE 65%).

??? success "ASML (ASML) — 🟢 Buy, score +0.33"
    Within rebalance band of target 2.1%: no trade. Analyst target 2,096.77 USD vs 1,378.52 USD (+52%, 16 analysts); de-biased α -4.7% vs CAPM hurdle 12.3%. Downtrend -13% vs 200-day avg; 12-1 mom +23%; RSI 51. Quality z +0.42 (ROE 50%).

??? success "Tokyo Electron (8035.T) — 🟢 Buy, score +0.33"
    Within rebalance band of target 1.6%: no trade. Analyst target 15,275 JPY vs 8,012 JPY (+91%, 23 analysts); de-biased α +5.0% vs CAPM hurdle 12.8%. Downtrend -23% vs 200-day avg; 12-1 mom +33%; RSI 43. Quality z -0.28 (ROE 29%).

??? success "ASX (ASX) — 🟢 Buy, score +0.28"
    Within rebalance band of target 1.5%: no trade. Analyst target 51.00 USD vs 30.49 USD (+67%, 1 analysts); de-biased α -0.4% vs CAPM hurdle 11.9%. Downtrend -14% vs 200-day avg; 12-1 mom +92%; RSI 44. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? note "Samsung (005930.KS) — ⚪ Hold, score +0.16"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -25% vs 200-day avg; 12-1 mom +68%; RSI 45. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? note "KLAC (KLAC) — ⚪ Hold, score +0.16"
    Hold zone: keep any existing position, no new money. Analyst target 233.77 USD vs 138.23 USD (+69%, 26 analysts); de-biased α -0.2% vs CAPM hurdle 11.1%. Downtrend -24% vs 200-day avg; 12-1 mom +6%; RSI 46. Quality z +0.51 (ROE 87%).

??? note "INTC (INTC) — ⚪ Hold, score +0.12"
    Hold zone: keep any existing position, no new money. Analyst target 116.37 USD vs 56.92 USD (+104%, 43 analysts); de-biased α +7.8% vs CAPM hurdle 14.0%. Downtrend -36% vs 200-day avg; 12-1 mom +51%; RSI 46. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? note "ASMI (ASM.AS) — ⚪ Hold, score +0.06"
    Hold zone: not owned, no entry. Analyst target 1,128.53 EUR vs 629.00 EUR (+79%, 19 analysts); de-biased α +1.8% vs CAPM hurdle 13.2%. Downtrend -22% vs 200-day avg; 12-1 mom +10%; RSI 47. Quality z -0.10 (ROE 19%).

??? note "Infineon (IFX.DE) — ⚪ Hold, score +0.05"
    Hold zone: keep any existing position, no new money. Analyst target 86.74 EUR vs 49.26 EUR (+76%, 23 analysts); de-biased α +0.9% vs CAPM hurdle 14.1%. Downtrend -15% vs 200-day avg; 12-1 mom +9%; RSI 56. Quality z -0.04 (ROE 6%).

??? note "AMD (AMD) — ⚪ Hold, score -0.17"
    Hold zone: keep any existing position, no new money. Analyst target 619.51 USD vs 470.10 USD (+32%, 50 analysts); de-biased α -10.5% vs CAPM hurdle 14.9%. Uptrend +2% vs 200-day avg; 12-1 mom +89%; RSI 50. Quality z -0.15 (ROE 7%).

??? failure "Disco (6146.T) — 🔴 Sell, score -0.26"
    Avoid: not owned. Analyst target 81,730 JPY vs 45,740 JPY (+79%, 20 analysts); de-biased α +2.2% vs CAPM hurdle 11.5%. Downtrend -25% vs 200-day avg; 12-1 mom -8%; RSI 49. Quality z +0.06 (ROE 25%).

??? failure "GFS (GFS) — 🔴 Sell, score -0.28"
    Avoid: not owned. Analyst target 76.00 USD vs 38.19 USD (+99%, 22 analysts); de-biased α +6.9% vs CAPM hurdle 12.4%. Downtrend -29% vs 200-day avg; 12-1 mom +2%; RSI 48. Quality z -0.21 (ROE 8%).

??? failure "ARM (ARM) — 🔴 Sell, score -0.33"
    Avoid: not owned. Analyst target 288.70 USD vs 183.29 USD (+58%, 40 analysts); de-biased α -5.3% vs CAPM hurdle 19.6%. Downtrend -24% vs 200-day avg; 12-1 mom +45%; RSI 52. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "TER (TER) — 🔴 Sell, score -0.38"
    Avoid: not owned. Analyst target 446.47 USD vs 221.08 USD (+102%, 15 analysts); de-biased α +7.7% vs CAPM hurdle 12.3%. Downtrend -35% vs 200-day avg; 12-1 mom +7%; RSI 44. Quality z -0.31 (ROE 20%).

??? failure "QCOM (QCOM) — 🔴 Sell, score -0.42"
    Avoid: not owned. Analyst target 194.13 USD vs 162.05 USD (+20%, 30 analysts); de-biased α -12.3% vs CAPM hurdle 11.9%. Downtrend -6% vs 200-day avg; 12-1 mom -2%; RSI 49. Quality z +0.70 (ROE 23%).

??? failure "SMIC (0981.HK) — 🔴 Sell, score -0.43"
    Avoid: not owned. Analyst target 95.99 HKD vs 41.58 HKD (+131%, 21 analysts); de-biased α +16.1% vs CAPM hurdle 7.3%. Downtrend -34% vs 200-day avg; 12-1 mom -29%; RSI 28. Quality z -0.99 (ROE 3%). ⚠️ oversold.

??? failure "AVGO (AVGO) — 🔴 Sell, score -0.62"
    Avoid: not owned. Analyst target 531.31 USD vs 397.79 USD (+34%, 47 analysts); de-biased α -9.0% vs CAPM hurdle 11.2%. Uptrend +8% vs 200-day avg; 12-1 mom -14%; RSI 66. Quality z +0.26 (ROE 31%).

??? failure "TXN (TXN) — 🔴 Sell, score -0.73"
    Avoid: not owned. Analyst target 324.71 USD vs 292.13 USD (+11%, 31 analysts); de-biased α -14.2% vs CAPM hurdle 10.8%. Uptrend +7% vs 200-day avg; 12-1 mom +56%; RSI 53. Quality z +0.24 (ROE 30%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -0.81"
    Avoid: not owned. Analyst target 405.47 USD vs 276.65 USD (+47%, 26 analysts); de-biased α -5.6% vs CAPM hurdle 10.0%. Downtrend -16% vs 200-day avg; 12-1 mom -7%; RSI 38. Quality z +0.31 (ROE 22%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -0.90"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,503 JPY (+41%, 17 analysts); de-biased α -6.8% vs CAPM hurdle 10.8%. Downtrend -13% vs 200-day avg; 12-1 mom +18%; RSI 44. Quality z -0.20 (ROE 10%).

??? failure "ENTG (ENTG) — 🔴🔴 Strong Sell, score -0.93"
    Avoid: not owned. Analyst target 173.36 USD vs 144.06 USD (+20%, 11 analysts); de-biased α -12.4% vs CAPM hurdle 11.0%. Uptrend +1% vs 200-day avg; 12-1 mom +51%; RSI 48. Quality z -0.02 (ROE 6%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -1.10"
    Avoid: not owned. Analyst target 569.78 USD vs 419.37 USD (+36%, 26 analysts); de-biased α -8.4% vs CAPM hurdle 10.3%. Downtrend -5% vs 200-day avg; 12-1 mom -15%; RSI 44. Quality z +0.14 (ROE 7%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -2.95"
    Avoid: not owned. No reliable analyst target: α set to 0. Downtrend -44% vs 200-day avg; 12-1 mom -21%; RSI 43. Quality z -1.00 (ROE 9%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 92 | 739.15 USD | $68,002 | 8.4% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 179,400 KRW | $61,415 | 7.6% | Hold |
| NVDA | NVIDIA | 387 | 139.96 USD | $54,165 | 6.7% | Strong Buy |
| AMAT | Applied Materials | 142 | 298.77 USD | $42,425 | 5.2% | Strong Buy |
| 000660.KS | SK hynix | 48 | 1,133,000 KRW | $40,650 | 5.0% | Strong Buy |
| IFX.DE | Infineon Technologies | 706 | 49.26 EUR | $37,104 | 4.6% | Hold |
| TSM | TSMC | 89 | 343.51 USD | $30,572 | 3.8% | Buy |
| MRVL | Marvell Technology | 143 | 158.36 USD | $22,645 | 2.8% | Strong Buy |
| ASML | ASML Holding | 15 | 1,378.52 USD | $20,678 | 2.5% | Buy |
| AMD | Advanced Micro Devices | 37 | 470.10 USD | $17,394 | 2.1% | Hold |
| LRCX | Lam Research | 93 | 180.63 USD | $16,799 | 2.1% | Buy |
| 6857.T | Advantest | 100 | 26,390 JPY | $16,223 | 2.0% | Buy |
| INTC | Intel | 285 | 56.92 USD | $16,221 | 2.0% | Hold |
| 8035.T | Tokyo Electron | 300 | 8,012 JPY | $14,776 | 1.8% | Buy |
| KLAC | KLA Corp | 92 | 138.23 USD | $12,717 | 1.6% | Hold |
| ASX | ASE Technology | 326 | 30.49 USD | $9,938 | 1.2% | Buy |

## Recent paper trades

| Time | Action | Ticker | Qty | Price (local) | Value (USD) |
|---|---|---|---|---|---|
| 2026-12-24 17:45 UTC | ADD | ASML | 3 | 1,347.51 | $4,043 |
| 2026-12-24 17:45 UTC | TRIM | AMAT | -34 | 297.04 | $10,099 |
| 2026-12-24 17:45 UTC | TRIM | LRCX | -39 | 179.11 | $6,985 |
| 2026-12-23 17:18 UTC | ADD | NVDA | 83 | 135.88 | $11,278 |
| 2026-12-23 17:18 UTC | ADD | LRCX | 34 | 176.52 | $6,002 |
| 2026-12-22 16:47 UTC | ADD | MRVL | 32 | 158.75 | $5,080 |
| 2026-12-22 16:47 UTC | TRIM | KLAC | -58 | 137.37 | $7,967 |
| 2026-12-21 18:58 UTC | ADD | AMAT | 37 | 312.02 | $11,545 |
| 2026-12-21 18:58 UTC | ADD | AMD | 15 | 499.32 | $7,490 |
| 2026-12-21 18:58 UTC | TRIM | LRCX | -27 | 187.74 | $5,069 |
| 2026-12-21 18:58 UTC | TRIM | NVDA | -149 | 141.52 | $21,086 |
| 2026-12-18 18:55 UTC | ADD | LRCX | 46 | 196.82 | $9,054 |
| 2026-12-18 18:55 UTC | TRIM | ASX | -144 | 33.58 | $4,835 |
| 2026-12-18 13:54 UTC | ADD | IFX.DE | 323 | 48.38 | $16,709 |
| 2026-12-17 16:36 UTC | BUY (new) | NVDA | 453 | 135.16 | $61,228 |
| 2026-12-17 16:36 UTC | BUY (new) | AMD | 22 | 493.49 | $10,857 |
| 2026-12-17 16:36 UTC | TRIM | MU | -19 | 834.88 | $15,863 |
| 2026-12-17 16:36 UTC | TRIM | LRCX | -33 | 196.88 | $6,497 |
| 2026-12-17 16:36 UTC | TRIM | MRVL | -114 | 172.00 | $19,609 |
| 2026-12-15 05:10 UTC | BUY (new) | 8035.T | 300 | 7,723.00 | $14,317 |
| 2026-12-15 05:10 UTC | TRIM | 000660.KS | -16 | 1,118,000.00 | $13,352 |
| 2026-12-11 03:30 UTC | ADD | 000660.KS | 23 | 1,174,000.00 | $20,275 |
| 2026-12-08 20:28 UTC | BUY (new) | INTC | 285 | 55.12 | $15,708 |
| 2026-12-08 20:28 UTC | ADD | MRVL | 125 | 147.33 | $18,416 |
| 2026-12-08 20:28 UTC | ADD | AMAT | 62 | 316.96 | $19,652 |

## How the signals are built

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 59.1%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
