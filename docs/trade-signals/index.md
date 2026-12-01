---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-01 16:07 UTC (Tue Dec 01, 11:07 AM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🟢 open (Tue 11:07) · Tokyo 🔴 closed (Wed 01:07) · Korea 🔴 closed (Wed 01:07) · Hong Kong 🔴 closed (Wed 00:07) · Xetra 🟢 open (Tue 17:07) · Euronext Amsterdam 🟢 open (Tue 17:07)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$831,785** | $389,769 (47%) | $442,015 (53%) | -16.82% | -74.66% | 🔴 Risk-off (-11.2%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $831,785), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| TRIM | **MRVL**<br><small>Marvell Technology</small> | 430 | 152.38 USD | $65,523 | Executed (paper) | analyst α +0.27 · momentum +0.23 · ⚠️ rich valuation |
| ADD | **SK hynix**<br><small>000660.KS</small> | 45 | 1,270,000 KRW | $43,035 | Queued · Korea closed | analyst α +0.66 · momentum +0.35 · ⚠️ cycle-peak P/E, high σ(e) |
| BUY (new) | **NVDA**<br><small>NVIDIA</small> | 257 | 159.05 USD | $40,877 | Executed (paper) | analyst α +0.41 · quality +0.21 |
| SELL (exit) | **INTC**<br><small>Intel</small> | 595 | 61.46 USD | $36,566 | Executed (paper) | trend -0.25 · quality -0.24 · ⚠️ rich valuation, high σ(e) |
| ADD | **MU**<br><small>Micron Technology</small> | 47 | 711.21 USD | $33,427 | Executed (paper) | analyst α +0.55 · momentum +0.53 · ⚠️ cycle-peak P/E |
| SELL (exit) | **TER**<br><small>Teradyne</small> | 123 | 244.79 USD | $30,109 | Executed (paper) | quality -0.21 · trend -0.18 |
| TRIM | **AMAT**<br><small>Applied Materials</small> | 88 | 337.00 USD | $29,656 | Executed (paper) | analyst α +0.23 · trend -0.10 |
| BUY (new) | **ASML**<br><small>ASML Holding</small> | 12 | 1,314.89 USD | $15,779 | Executed (paper) | quality +0.18 · analyst α -0.05 |
| TRIM | **ASX**<br><small>ASE Technology</small> | 346 | 34.81 USD | $12,044 | Executed (paper) | momentum +0.41 · quality -0.28 · ⚠️ rich valuation |
| ADD | **Infineon**<br><small>IFX.DE</small> | 113 | 44.88 EUR | $5,513 | Executed (paper) | analyst α +0.31 · trend -0.09 |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +2.81 | **SK hynix**<br><small>000660.KS</small> | 1,270,000 KRW | +147% | +18.7% | +163% | -16% | 53 | +0.62 | 4.7% → 10.0% | ADD 45 | analyst α +0.66 · momentum +0.35 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +2.45 | **MU**<br><small>Micron Technology</small> | 711.21 USD | +114% | +10.4% | +275% | -9% | 46 | +0.12 | 9.5% → 9.5% | ADD 47 | analyst α +0.55 · momentum +0.53 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.98 | **Samsung**<br><small>005930.KS</small> | 194,100 KRW | +146% | +19.2% | +143% | -19% | 47 | -0.26 | 8.0% → 10.0% | – | analyst α +0.85 · momentum +0.30 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +0.79 | **NVDA**<br><small>NVIDIA</small> | 159.05 USD | +106% | +8.5% | +16% | -21% | 43 | +0.47 | 4.9% → 4.9% | BUY 257 | analyst α +0.41 · quality +0.21 |
| 🟢🟢 Strong Buy | +0.77 | **MRVL**<br><small>Marvell Technology</small> | 152.38 USD | +93% | +5.1% | +120% | -20% | 45 | -0.12 | 3.1% → 3.1% | TRIM 430 | analyst α +0.27 · momentum +0.23 · ⚠️ rich valuation |
| 🟢 Buy | +0.47 | **ASX**<br><small>ASE Technology</small> | 34.81 USD | +47% | -2.8% | +167% | +1% | 50 | -0.68 | 2.8% → 2.8% | TRIM 346 | momentum +0.41 · quality -0.28 · ⚠️ rich valuation |
| 🟢 Buy | +0.43 | **AMAT**<br><small>Applied Materials</small> | 337.00 USD | +90% | +5.0% | +55% | -24% | 44 | +0.03 | 2.3% → 2.3% | TRIM 88 | analyst α +0.23 · trend -0.10 |
| 🟢 Buy | +0.37 | **Advantest**<br><small>6857.T</small> | 28,005 JPY | +52% | -4.8% | +90% | -5% | 47 | +0.33 | 2.1% → 1.6% | – | analyst α -0.23 · momentum +0.17 · ⚠️ rich valuation |
| 🟢 Buy | +0.32 | **Infineon**<br><small>IFX.DE</small> | 44.88 EUR | +93% | +5.4% | +46% | -22% | 43 | -0.04 | 2.0% → 2.0% | ADD 113 | analyst α +0.31 · trend -0.09 |
| 🟢 Buy | +0.29 | **ASML**<br><small>ASML Holding</small> | 1,314.89 USD | +59% | -2.7% | +49% | -18% | 38 | +0.42 | 1.9% → 2.0% | BUY 12 | quality +0.18 · analyst α -0.05 |
| ⚪ Hold | +0.12 | **AMD**<br><small>Advanced Micro Devices</small> | 458.76 USD | +35% | -9.5% | +132% | +5% | 46 | -0.15 | 0.0% → 0.0% | – | analyst α -0.31 · momentum +0.26 |
| ⚪ Hold | +0.01 | **KLAC**<br><small>KLA Corp</small> | 148.74 USD | +57% | -3.0% | +35% | -18% | 49 | +0.51 | 2.7% → 2.7% | – | quality +0.24 · analyst α -0.12 |
| ⚪ Hold | -0.01 | **LRCX**<br><small>Lam Research</small> | 205.07 USD | +83% | +3.1% | +54% | -27% | 44 | +0.02 | 3.4% → 3.4% | – | trend -0.14 · analyst α +0.08 |
| ⚪ Hold | -0.02 | **TSM**<br><small>TSMC</small> | 374.29 USD | +48% | -5.2% | +41% | -7% | 48 | +0.58 | 5.7% → 5.7% | – | quality +0.28 · analyst α -0.27 |
| ⚪ Hold | -0.13 | **Tokyo Electron**<br><small>8035.T</small> | 8,559 JPY | +78% | +2.1% | +60% | -18% | 45 | -0.28 | 0.0% → 0.0% | – | quality -0.18 · momentum +0.10 |
| ⚪ Hold | -0.15 | **GFS**<br><small>GlobalFoundries</small> | 39.39 USD | +93% | +5.6% | +17% | -28% | 47 | -0.21 | 0.0% → 0.0% | – | analyst α +0.36 · trend -0.16 |
| 🔴 Sell | -0.36 | **INTC**<br><small>Intel</small> | 61.46 USD | +89% | +4.3% | +62% | -30% | 45 | -0.62 | 0.0% → 0.0% | SELL 595 | trend -0.25 · quality -0.24 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.38 | **ASMI**<br><small>ASM.AS</small> | 637.80 EUR | +77% | +1.4% | +42% | -21% | 43 | -0.10 | 0.0% → 0.0% | – | quality -0.06 · trend -0.06 |
| 🔴 Sell | -0.50 | **ENTG**<br><small>Entegris</small> | 151.14 USD | +15% | -13.6% | +101% | +8% | 55 | -0.02 | 0.0% → 0.0% | – | analyst α -0.66 · trend +0.25 |
| 🔴 Sell | -0.52 | **ARM**<br><small>Arm Holdings</small> | 177.48 USD | +63% | -3.8% | +52% | -25% | 45 | +0.04 | 0.0% → 0.0% | – | analyst α -0.19 · trend -0.12 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.56 | **Disco**<br><small>6146.T</small> | 45,030 JPY | +82% | +3.1% | +12% | -29% | 47 | +0.06 | 0.0% → 0.0% | – | momentum -0.23 · trend -0.21 |
| 🔴 Sell | -0.60 | **TXN**<br><small>Texas Instruments</small> | 292.95 USD | +11% | -14.1% | +83% | +10% | 52 | +0.24 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.32 |
| 🔴 Sell | -0.67 | **SNPS**<br><small>Synopsys</small> | 437.08 USD | +30% | -9.5% | +12% | -1% | 49 | +0.14 | 0.0% → 0.0% | – | analyst α -0.36 · momentum -0.20 |
| 🔴 Sell | -0.67 | **TER**<br><small>Teradyne</small> | 244.79 USD | +82% | +3.0% | +51% | -29% | 46 | -0.31 | 0.0% → 0.0% | SELL 123 | quality -0.21 · trend -0.18 |
| 🔴 Sell | -0.70 | **QCOM**<br><small>Qualcomm</small> | 168.61 USD | +15% | -13.3% | +0% | -1% | 49 | +0.70 | 0.0% → 0.0% | – | analyst α -0.55 · quality +0.43 |
| 🔴🔴 Strong Sell | -0.78 | **AVGO**<br><small>Broadcom</small> | 341.59 USD | +56% | -3.3% | -18% | -7% | 54 | +0.26 | 0.0% → 0.0% | – | momentum -0.41 · analyst α -0.15 |
| 🔴🔴 Strong Sell | -1.08 | **CDNS**<br><small>Cadence Design Systems</small> | 314.25 USD | +29% | -9.8% | +5% | -4% | 50 | +0.31 | 0.0% → 0.0% | – | analyst α -0.48 · momentum -0.30 |
| 🔴🔴 Strong Sell | -1.09 | **AMKR**<br><small>Amkor Technology</small> | 36.61 USD | +109% | +9.3% | +9% | -34% | 50 | -1.00 | 0.0% → 0.0% | – | analyst α +0.48 · quality -0.43 |
| 🔴🔴 Strong Sell | -1.13 | **Shin-Etsu**<br><small>4063.T</small> | 6,053 JPY | +28% | -9.8% | +31% | -5% | 62 | -0.20 | 0.0% → 0.0% | – | analyst α -0.41 · momentum -0.12 |
| 🔴🔴 Strong Sell | -1.47 | **SMIC**<br><small>0981.HK</small> | 53.30 HKD | +80% | +3.6% | -37% | -18% | 57 | -0.99 | 0.0% → 0.0% | – | momentum -0.53 · quality -0.33 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +2.81"
    **ADD 45 sh** → target 10.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 3,141,025 KRW vs 1,270,000 KRW (+147%, 38 analysts); de-biased α +18.7% vs CAPM hurdle 14.3%. Downtrend -16% vs 200-day avg; 12-1 mom +163%; RSI 53. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +2.45"
    **ADD 47 sh** → target 9.5% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 1,520.02 USD vs 711.21 USD (+114%, 46 analysts); de-biased α +10.4% vs CAPM hurdle 14.0%. Downtrend -9% vs 200-day avg; 12-1 mom +275%; RSI 46. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "Samsung (005930.KS) — 🟢🟢 Strong Buy, score +1.98"
    Within rebalance band of target 10.0%: no trade. Analyst target 477,517 KRW vs 194,100 KRW (+146%, 36 analysts); de-biased α +19.2% vs CAPM hurdle 11.3%. Downtrend -19% vs 200-day avg; 12-1 mom +143%; RSI 47. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? success "NVDA (NVDA) — 🟢🟢 Strong Buy, score +0.79"
    **BUY (new) 257 sh** → target 4.9% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 327.70 USD vs 159.05 USD (+106%, 59 analysts); de-biased α +8.5% vs CAPM hurdle 13.9%. Downtrend -21% vs 200-day avg; 12-1 mom +16%; RSI 43. Quality z +0.47 (ROE 101%).

??? success "MRVL (MRVL) — 🟢🟢 Strong Buy, score +0.77"
    **TRIM 430 sh** → target 3.1% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 293.88 USD vs 152.38 USD (+93%, 43 analysts); de-biased α +5.1% vs CAPM hurdle 14.1%. Downtrend -20% vs 200-day avg; 12-1 mom +120%; RSI 45. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "ASX (ASX) — 🟢 Buy, score +0.47"
    **TRIM 346 sh** → target 2.8% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 51.00 USD vs 34.81 USD (+47%, 1 analysts); de-biased α -2.8% vs CAPM hurdle 11.9%. Uptrend +1% vs 200-day avg; 12-1 mom +167%; RSI 50. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? success "AMAT (AMAT) — 🟢 Buy, score +0.43"
    **TRIM 88 sh** → target 2.3% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 638.94 USD vs 337.00 USD (+90%, 36 analysts); de-biased α +5.0% vs CAPM hurdle 11.6%. Downtrend -24% vs 200-day avg; 12-1 mom +55%; RSI 44. Quality z +0.03 (ROE 36%).

??? success "Advantest (6857.T) — 🟢 Buy, score +0.37"
    Within rebalance band of target 1.6%: no trade. Analyst target 42,686 JPY vs 28,005 JPY (+52%, 21 analysts); de-biased α -4.8% vs CAPM hurdle 13.4%. Downtrend -5% vs 200-day avg; 12-1 mom +90%; RSI 47. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? success "Infineon (IFX.DE) — 🟢 Buy, score +0.32"
    **ADD 113 sh** → target 2.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 86.74 EUR vs 44.88 EUR (+93%, 23 analysts); de-biased α +5.4% vs CAPM hurdle 14.1%. Downtrend -22% vs 200-day avg; 12-1 mom +46%; RSI 43. Quality z -0.04 (ROE 6%).

??? success "ASML (ASML) — 🟢 Buy, score +0.29"
    **BUY (new) 12 sh** → target 2.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 2,096.77 USD vs 1,314.89 USD (+59%, 16 analysts); de-biased α -2.7% vs CAPM hurdle 12.3%. Downtrend -18% vs 200-day avg; 12-1 mom +49%; RSI 38. Quality z +0.42 (ROE 50%).

??? note "AMD (AMD) — ⚪ Hold, score +0.12"
    Hold zone: not owned, no entry. Analyst target 619.51 USD vs 458.76 USD (+35%, 50 analysts); de-biased α -9.5% vs CAPM hurdle 14.9%. Uptrend +5% vs 200-day avg; 12-1 mom +132%; RSI 46. Quality z -0.15 (ROE 7%).

??? note "KLAC (KLAC) — ⚪ Hold, score +0.01"
    Hold zone: keep any existing position, no new money. Analyst target 233.77 USD vs 148.74 USD (+57%, 26 analysts); de-biased α -3.0% vs CAPM hurdle 11.1%. Downtrend -18% vs 200-day avg; 12-1 mom +35%; RSI 49. Quality z +0.51 (ROE 87%).

??? note "LRCX (LRCX) — ⚪ Hold, score -0.01"
    Hold zone: keep any existing position, no new money. Analyst target 375.06 USD vs 205.07 USD (+83%, 31 analysts); de-biased α +3.1% vs CAPM hurdle 12.6%. Downtrend -27% vs 200-day avg; 12-1 mom +54%; RSI 44. Quality z +0.02 (ROE 65%).

??? note "TSM (TSM) — ⚪ Hold, score -0.02"
    Hold zone: keep any existing position, no new money. Analyst target 552.26 USD vs 374.29 USD (+48%, 20 analysts); de-biased α -5.2% vs CAPM hurdle 10.8%. Downtrend -7% vs 200-day avg; 12-1 mom +41%; RSI 48. Quality z +0.58 (ROE 35%).

??? note "Tokyo Electron (8035.T) — ⚪ Hold, score -0.13"
    Hold zone: not owned, no entry. Analyst target 15,275 JPY vs 8,559 JPY (+78%, 23 analysts); de-biased α +2.1% vs CAPM hurdle 12.8%. Downtrend -18% vs 200-day avg; 12-1 mom +60%; RSI 45. Quality z -0.28 (ROE 29%).

??? note "GFS (GFS) — ⚪ Hold, score -0.15"
    Hold zone: not owned, no entry. Analyst target 76.00 USD vs 39.39 USD (+93%, 22 analysts); de-biased α +5.6% vs CAPM hurdle 12.4%. Downtrend -28% vs 200-day avg; 12-1 mom +17%; RSI 47. Quality z -0.21 (ROE 8%).

??? failure "INTC (INTC) — 🔴 Sell, score -0.36"
    **SELL (exit) 595 sh** → target 0.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 116.37 USD vs 61.46 USD (+89%, 43 analysts); de-biased α +4.3% vs CAPM hurdle 14.0%. Downtrend -30% vs 200-day avg; 12-1 mom +62%; RSI 45. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? failure "ASMI (ASM.AS) — 🔴 Sell, score -0.38"
    Avoid: not owned. Analyst target 1,128.53 EUR vs 637.80 EUR (+77%, 19 analysts); de-biased α +1.4% vs CAPM hurdle 13.2%. Downtrend -21% vs 200-day avg; 12-1 mom +42%; RSI 43. Quality z -0.10 (ROE 19%).

??? failure "ENTG (ENTG) — 🔴 Sell, score -0.50"
    Avoid: not owned. Analyst target 173.36 USD vs 151.14 USD (+15%, 11 analysts); de-biased α -13.6% vs CAPM hurdle 11.0%. Uptrend +8% vs 200-day avg; 12-1 mom +101%; RSI 55. Quality z -0.02 (ROE 6%).

??? failure "ARM (ARM) — 🔴 Sell, score -0.52"
    Avoid: not owned. Analyst target 288.70 USD vs 177.48 USD (+63%, 40 analysts); de-biased α -3.8% vs CAPM hurdle 19.6%. Downtrend -25% vs 200-day avg; 12-1 mom +52%; RSI 45. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "Disco (6146.T) — 🔴 Sell, score -0.56"
    Avoid: not owned. Analyst target 81,730 JPY vs 45,030 JPY (+82%, 20 analysts); de-biased α +3.1% vs CAPM hurdle 11.5%. Downtrend -29% vs 200-day avg; 12-1 mom +12%; RSI 47. Quality z +0.06 (ROE 25%).

??? failure "TXN (TXN) — 🔴 Sell, score -0.60"
    Avoid: not owned. Analyst target 324.71 USD vs 292.95 USD (+11%, 31 analysts); de-biased α -14.1% vs CAPM hurdle 10.8%. Uptrend +10% vs 200-day avg; 12-1 mom +83%; RSI 52. Quality z +0.24 (ROE 30%).

??? failure "SNPS (SNPS) — 🔴 Sell, score -0.67"
    Avoid: not owned. Analyst target 569.78 USD vs 437.08 USD (+30%, 26 analysts); de-biased α -9.5% vs CAPM hurdle 10.3%. Downtrend -1% vs 200-day avg; 12-1 mom +12%; RSI 49. Quality z +0.14 (ROE 7%).

??? failure "TER (TER) — 🔴 Sell, score -0.67"
    **SELL (exit) 123 sh** → target 0.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 446.47 USD vs 244.79 USD (+82%, 15 analysts); de-biased α +3.0% vs CAPM hurdle 12.3%. Downtrend -29% vs 200-day avg; 12-1 mom +51%; RSI 46. Quality z -0.31 (ROE 20%).

??? failure "QCOM (QCOM) — 🔴 Sell, score -0.70"
    Avoid: not owned. Analyst target 194.13 USD vs 168.61 USD (+15%, 30 analysts); de-biased α -13.3% vs CAPM hurdle 11.9%. Downtrend -1% vs 200-day avg; 12-1 mom +0%; RSI 49. Quality z +0.70 (ROE 23%).

??? failure "AVGO (AVGO) — 🔴🔴 Strong Sell, score -0.78"
    Avoid: not owned. Analyst target 531.31 USD vs 341.59 USD (+56%, 47 analysts); de-biased α -3.3% vs CAPM hurdle 11.2%. Downtrend -7% vs 200-day avg; 12-1 mom -18%; RSI 54. Quality z +0.26 (ROE 31%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -1.08"
    Avoid: not owned. Analyst target 405.47 USD vs 314.25 USD (+29%, 26 analysts); de-biased α -9.8% vs CAPM hurdle 10.0%. Downtrend -4% vs 200-day avg; 12-1 mom +5%; RSI 50. Quality z +0.31 (ROE 22%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -1.09"
    Avoid: not owned. Analyst target 76.40 USD vs 36.61 USD (+109%, 10 analysts); de-biased α +9.3% vs CAPM hurdle 14.0%. Downtrend -34% vs 200-day avg; 12-1 mom +9%; RSI 50. Quality z -1.00 (ROE 9%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -1.13"
    Avoid: not owned. Analyst target 7,763 JPY vs 6,053 JPY (+28%, 17 analysts); de-biased α -9.8% vs CAPM hurdle 10.8%. Downtrend -5% vs 200-day avg; 12-1 mom +31%; RSI 62. Quality z -0.20 (ROE 10%).

??? failure "SMIC (0981.HK) — 🔴🔴 Strong Sell, score -1.47"
    Avoid: not owned. Analyst target 95.99 HKD vs 53.30 HKD (+80%, 21 analysts); de-biased α +3.6% vs CAPM hurdle 7.3%. Downtrend -18% vs 200-day avg; 12-1 mom -37%; RSI 57. Quality z -0.99 (ROE 3%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 111 | 711.21 USD | $78,944 | 9.5% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 194,100 KRW | $66,942 | 8.0% | Strong Buy |
| TSM | TSMC | 127 | 374.29 USD | $47,535 | 5.7% | Hold |
| NVDA | NVIDIA | 257 | 159.05 USD | $40,877 | 4.9% | Strong Buy |
| 000660.KS | SK hynix | 41 | 1,270,000 KRW | $39,210 | 4.7% | Strong Buy |
| LRCX | Lam Research | 136 | 205.07 USD | $27,890 | 3.4% | Hold |
| MRVL | Marvell Technology | 171 | 152.38 USD | $26,057 | 3.1% | Strong Buy |
| ASX | ASE Technology | 664 | 34.81 USD | $23,114 | 2.8% | Buy |
| KLAC | KLA Corp | 150 | 148.74 USD | $22,310 | 2.7% | Hold |
| AMAT | Applied Materials | 58 | 337.00 USD | $19,546 | 2.3% | Buy |
| 6857.T | Advantest | 100 | 28,005 JPY | $17,468 | 2.1% | Buy |
| IFX.DE | Infineon Technologies | 335 | 44.88 EUR | $16,344 | 2.0% | Buy |
| ASML | ASML Holding | 12 | 1,314.89 USD | $15,779 | 1.9% | Buy |

## Recent paper trades

| Time | Action | Ticker | Qty | Price (local) | Value (USD) |
|---|---|---|---|---|---|
| 2026-12-01 16:07 UTC | BUY (new) | NVDA | 257 | 159.06 | $40,877 |
| 2026-12-01 16:07 UTC | ADD | IFX.DE | 113 | 44.88 | $5,513 |
| 2026-12-01 16:07 UTC | ADD | MU | 47 | 711.21 | $33,427 |
| 2026-12-01 16:07 UTC | BUY (new) | ASML | 12 | 1,314.88 | $15,779 |
| 2026-12-01 16:07 UTC | TRIM | AMAT | -88 | 337.00 | $29,656 |
| 2026-12-01 16:07 UTC | SELL (exit) | TER | -123 | 244.78 | $30,109 |
| 2026-12-01 16:07 UTC | TRIM | ASX | -346 | 34.81 | $12,044 |
| 2026-12-01 16:07 UTC | TRIM | MRVL | -430 | 152.38 | $65,523 |
| 2026-12-01 16:07 UTC | SELL (exit) | INTC | -595 | 61.45 | $36,566 |
| 2026-11-23 12:44 UTC | TRIM | IFX.DE | -147 | 47.12 | $7,589 |
| 2026-11-20 20:22 UTC | ADD | INTC | 365 | 52.70 | $19,236 |
| 2026-11-20 20:22 UTC | ADD | MRVL | 353 | 123.14 | $43,470 |
| 2026-11-20 20:22 UTC | ADD | ASX | 205 | 26.54 | $5,441 |
| 2026-11-20 20:22 UTC | ADD | TER | 88 | 204.82 | $18,024 |
| 2026-11-20 20:22 UTC | ADD | LRCX | 78 | 183.03 | $14,277 |
| 2026-11-20 20:22 UTC | ADD | AMAT | 62 | 303.82 | $18,837 |
| 2026-11-20 20:22 UTC | TRIM | MU | -52 | 596.09 | $30,997 |
| 2026-11-20 20:22 UTC | TRIM | KLAC | -118 | 126.94 | $14,979 |
| 2026-11-20 20:22 UTC | SELL (exit) | NVDA | -268 | 128.30 | $34,384 |
| 2026-11-20 11:54 UTC | ADD | IFX.DE | 144 | 46.65 | $7,364 |
| 2026-11-17 03:55 UTC | TRIM | 000660.KS | -47 | 1,144,000.00 | $40,195 |
| 2026-11-16 20:30 UTC | ADD | ASX | 231 | 32.86 | $7,591 |
| 2026-11-16 20:30 UTC | ADD | INTC | 78 | 55.61 | $4,338 |
| 2026-11-16 20:30 UTC | TRIM | NVDA | -69 | 155.52 | $10,731 |
| 2026-11-13 16:26 UTC | ADD | NVDA | 79 | 159.94 | $12,635 |

## How the signals are built

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 58.3%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
