---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-22 16:47 UTC (Tue Dec 22, 11:47 AM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🟢 open (Tue 11:47) · Tokyo 🔴 closed (Wed 01:47) · Korea 🔴 closed (Wed 01:47) · Hong Kong 🔴 closed (Wed 00:47) · Xetra 🔴 closed (Tue 17:47) · Euronext Amsterdam 🔴 closed (Tue 17:47)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$814,414** | $333,948 (41%) | $480,466 (59%) | -18.56% | -75.34% | 🔴 Risk-off (-14.3%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $814,414), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| BUY (new) | **ASMI**<br><small>ASM.AS</small> | 31 | 619.40 EUR | $20,547 | Queued · Euronext Amsterdam closed | analyst α +0.15 · momentum +0.12 |
| TRIM | **Infineon**<br><small>IFX.DE</small> | 393 | 48.85 EUR | $20,546 | Queued · Xetra closed | analyst α +0.08 · momentum +0.07 |
| TRIM | **KLAC**<br><small>KLA Corp</small> | 58 | 137.37 USD | $7,967 | Executed (paper) | quality +0.24 · momentum -0.12 |
| TRIM | **Tokyo Electron**<br><small>8035.T</small> | 100 | 8,264 JPY | $5,113 | Queued · Tokyo closed | analyst α +0.23 · quality -0.18 |
| ADD | **MRVL**<br><small>Marvell Technology</small> | 32 | 158.75 USD | $5,080 | Executed (paper) | analyst α +0.19 · momentum +0.17 · ⚠️ rich valuation |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +2.60 | **MU**<br><small>Micron Technology</small> | 770.43 USD | +97% | +6.3% | +124% | -4% | 51 | +0.12 | 8.7% → 9.1% | – | momentum +0.53 · analyst α +0.27 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.63 | **SK hynix**<br><small>000660.KS</small> | 1,177,000 KRW | – | +0.0% | +85% | -23% | 47 | +0.62 | 5.2% → 5.5% | – | momentum +0.35 · quality +0.33 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +1.33 | **AMAT**<br><small>Applied Materials</small> | 296.51 USD | +115% | +11.5% | +19% | -33% | 41 | +0.03 | 6.4% → 6.4% | – | analyst α +0.66 · trend -0.16 |
| 🟢🟢 Strong Buy | +1.04 | **NVDA**<br><small>NVIDIA</small> | 135.43 USD | +142% | +17.5% | -30% | -32% | 43 | +0.47 | 5.1% → 5.9% | – | analyst α +0.85 · momentum -0.53 |
| 🟢🟢 Strong Buy | +0.77 | **MRVL**<br><small>Marvell Technology</small> | 158.75 USD | +85% | +3.2% | +46% | -19% | 49 | -0.12 | 2.8% → 2.8% | ADD 32 | analyst α +0.19 · momentum +0.17 · ⚠️ rich valuation |
| 🟢 Buy | +0.50 | **LRCX**<br><small>Lam Research</small> | 177.13 USD | +112% | +10.3% | +7% | -36% | 41 | +0.02 | 2.1% → 2.6% | – | analyst α +0.48 · trend -0.21 |
| 🟢 Buy | +0.49 | **TSM**<br><small>TSMC</small> | 342.90 USD | +61% | -1.8% | +11% | -14% | 46 | +0.58 | 3.7% → 3.3% | – | quality +0.28 · analyst α -0.12 |
| 🟢 Buy | +0.48 | **ASMI**<br><small>ASM.AS</small> | 619.40 EUR | +82% | +2.8% | +34% | -23% | 44 | -0.10 | 0.0% → 2.6% | BUY 31 | analyst α +0.15 · momentum +0.12 |
| 🟢 Buy | +0.36 | **Infineon**<br><small>IFX.DE</small> | 48.85 EUR | +78% | +1.5% | +33% | -16% | 55 | -0.04 | 4.5% → 2.0% | TRIM 393 | analyst α +0.08 · momentum +0.07 |
| 🟢 Buy | +0.30 | **KLAC**<br><small>KLA Corp</small> | 137.37 USD | +70% | +0.3% | +2% | -24% | 45 | +0.51 | 1.6% → 1.5% | TRIM 58 | quality +0.24 · momentum -0.12 |
| 🟢 Buy | +0.25 | **Tokyo Electron**<br><small>8035.T</small> | 8,264 JPY | +85% | +3.7% | +27% | -20% | 46 | -0.28 | 1.9% → 1.2% | TRIM 100 | analyst α +0.23 · quality -0.18 |
| ⚪ Hold | +0.25 | **Advantest**<br><small>6857.T</small> | 28,800 JPY | +48% | -5.8% | +20% | -3% | 52 | +0.33 | 2.2% → 2.2% | – | analyst α -0.23 · quality +0.16 · ⚠️ rich valuation |
| ⚪ Hold | +0.24 | **ASML**<br><small>ASML Holding</small> | 1,339.62 USD | +57% | -3.4% | +21% | -16% | 47 | +0.42 | 2.0% → 2.0% | – | quality +0.18 · analyst α -0.15 |
| ⚪ Hold | +0.19 | **INTC**<br><small>Intel</small> | 55.80 USD | +109% | +9.1% | +39% | -37% | 45 | -0.62 | 2.0% → 2.0% | – | analyst α +0.41 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| ⚪ Hold | +0.12 | **AMD**<br><small>Advanced Micro Devices</small> | 470.77 USD | +32% | -10.4% | +99% | +3% | 51 | -0.15 | 2.1% → 2.1% | – | analyst α -0.48 · momentum +0.41 |
| ⚪ Hold | +0.06 | **ASX**<br><small>ASE Technology</small> | 30.98 USD | +65% | -0.6% | +75% | -12% | 45 | -0.68 | 1.2% → 1.2% | – | momentum +0.30 · quality -0.28 · ⚠️ rich valuation |
| ⚪ Hold | +0.04 | **Samsung**<br><small>005930.KS</small> | 178,600 KRW | – | +0.0% | +69% | -25% | 44 | -0.26 | 7.5% → 7.5% | – | momentum +0.26 · quality -0.16 · ⚠️ cycle-peak P/E |
| ⚪ Hold | -0.09 | **GFS**<br><small>GlobalFoundries</small> | 37.49 USD | +103% | +8.1% | -3% | -30% | 46 | -0.21 | 0.0% → 0.0% | – | analyst α +0.36 · momentum -0.14 |
| ⚪ Hold | -0.23 | **ARM**<br><small>Arm Holdings</small> | 186.68 USD | +55% | -5.8% | +33% | -22% | 53 | +0.04 | 0.0% → 0.0% | – | analyst α -0.19 · momentum +0.10 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.40 | **Disco**<br><small>6146.T</small> | 46,120 JPY | +77% | +2.1% | -12% | -25% | 50 | +0.06 | 0.0% → 0.0% | – | momentum -0.23 · analyst α +0.12 |
| 🔴 Sell | -0.45 | **AVGO**<br><small>Broadcom</small> | 384.46 USD | +38% | -7.6% | -10% | +5% | 63 | +0.26 | 0.0% → 0.0% | – | analyst α -0.36 · trend +0.25 |
| 🔴 Sell | -0.45 | **TER**<br><small>Teradyne</small> | 223.44 USD | +100% | +7.4% | +5% | -34% | 44 | -0.31 | 0.0% → 0.0% | – | analyst α +0.31 · quality -0.21 |
| 🔴 Sell | -0.56 | **TXN**<br><small>Texas Instruments</small> | 287.60 USD | +13% | -13.5% | +53% | +6% | 52 | +0.24 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.32 |
| 🔴🔴 Strong Sell | -0.76 | **QCOM**<br><small>Qualcomm</small> | 159.64 USD | +22% | -11.6% | -13% | -7% | 48 | +0.70 | 0.0% → 0.0% | – | analyst α -0.55 · quality +0.43 |
| 🔴🔴 Strong Sell | -0.76 | **CDNS**<br><small>Cadence Design Systems</small> | 280.17 USD | +45% | -5.9% | -11% | -15% | 38 | +0.31 | 0.0% → 0.0% | – | analyst α -0.27 · momentum -0.20 |
| 🔴🔴 Strong Sell | -0.77 | **SMIC**<br><small>0981.HK</small> | 45.94 HKD | +109% | +10.9% | -28% | -28% | 37 | -0.99 | 0.0% → 0.0% | – | analyst α +0.55 · momentum -0.41 |
| 🔴🔴 Strong Sell | -0.82 | **ENTG**<br><small>Entegris</small> | 145.04 USD | +20% | -12.3% | +49% | +2% | 49 | -0.02 | 0.0% → 0.0% | – | analyst α -0.66 · momentum +0.20 |
| 🔴🔴 Strong Sell | -1.09 | **Shin-Etsu**<br><small>4063.T</small> | 5,554 JPY | +40% | -6.9% | +10% | -13% | 46 | -0.20 | 0.0% → 0.0% | – | analyst α -0.31 · quality -0.11 |
| 🔴🔴 Strong Sell | -1.33 | **SNPS**<br><small>Synopsys</small> | 423.61 USD | +35% | -8.5% | -15% | -4% | 45 | +0.14 | 0.0% → 0.0% | – | analyst α -0.41 · momentum -0.30 |
| 🔴🔴 Strong Sell | -2.94 | **AMKR**<br><small>Amkor Technology</small> | 29.88 USD | – | +0.0% | -25% | -45% | 42 | -1.00 | 0.0% → 0.0% | – | quality -0.43 · momentum -0.35 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +2.60"
    Within rebalance band of target 9.1%: no trade. Analyst target 1,520.02 USD vs 770.43 USD (+97%, 46 analysts); de-biased α +6.3% vs CAPM hurdle 14.0%. Downtrend -4% vs 200-day avg; 12-1 mom +124%; RSI 51. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +1.63"
    Within rebalance band of target 5.5%: no trade. No reliable analyst target: α set to 0. Downtrend -23% vs 200-day avg; 12-1 mom +85%; RSI 47. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +1.33"
    Within rebalance band of target 6.4%: no trade. Analyst target 638.94 USD vs 296.51 USD (+115%, 36 analysts); de-biased α +11.5% vs CAPM hurdle 11.6%. Downtrend -33% vs 200-day avg; 12-1 mom +19%; RSI 41. Quality z +0.03 (ROE 36%).

??? success "NVDA (NVDA) — 🟢🟢 Strong Buy, score +1.04"
    Within rebalance band of target 5.9%: no trade. Analyst target 327.70 USD vs 135.43 USD (+142%, 59 analysts); de-biased α +17.5% vs CAPM hurdle 13.9%. Downtrend -32% vs 200-day avg; 12-1 mom -30%; RSI 43. Quality z +0.47 (ROE 101%).

??? success "MRVL (MRVL) — 🟢🟢 Strong Buy, score +0.77"
    **ADD 32 sh** → target 2.8% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 293.88 USD vs 158.75 USD (+85%, 43 analysts); de-biased α +3.2% vs CAPM hurdle 14.1%. Downtrend -19% vs 200-day avg; 12-1 mom +46%; RSI 49. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "LRCX (LRCX) — 🟢 Buy, score +0.50"
    Within rebalance band of target 2.6%: no trade. Analyst target 375.06 USD vs 177.13 USD (+112%, 31 analysts); de-biased α +10.3% vs CAPM hurdle 12.6%. Downtrend -36% vs 200-day avg; 12-1 mom +7%; RSI 41. Quality z +0.02 (ROE 65%).

??? success "TSM (TSM) — 🟢 Buy, score +0.49"
    Within rebalance band of target 3.3%: no trade. Analyst target 552.26 USD vs 342.90 USD (+61%, 20 analysts); de-biased α -1.8% vs CAPM hurdle 10.8%. Downtrend -14% vs 200-day avg; 12-1 mom +11%; RSI 46. Quality z +0.58 (ROE 35%).

??? success "ASMI (ASM.AS) — 🟢 Buy, score +0.48"
    **BUY (new) 31 sh** → target 2.6% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 1,128.53 EUR vs 619.40 EUR (+82%, 19 analysts); de-biased α +2.8% vs CAPM hurdle 13.2%. Downtrend -23% vs 200-day avg; 12-1 mom +34%; RSI 44. Quality z -0.10 (ROE 19%).

??? success "Infineon (IFX.DE) — 🟢 Buy, score +0.36"
    **TRIM 393 sh** → target 2.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 86.74 EUR vs 48.85 EUR (+78%, 23 analysts); de-biased α +1.5% vs CAPM hurdle 14.1%. Downtrend -16% vs 200-day avg; 12-1 mom +33%; RSI 55. Quality z -0.04 (ROE 6%).

??? success "KLAC (KLAC) — 🟢 Buy, score +0.30"
    **TRIM 58 sh** → target 1.5% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 233.77 USD vs 137.37 USD (+70%, 26 analysts); de-biased α +0.3% vs CAPM hurdle 11.1%. Downtrend -24% vs 200-day avg; 12-1 mom +2%; RSI 45. Quality z +0.51 (ROE 87%).

??? success "Tokyo Electron (8035.T) — 🟢 Buy, score +0.25"
    **TRIM 100 sh** → target 1.2% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 15,275 JPY vs 8,264 JPY (+85%, 23 analysts); de-biased α +3.7% vs CAPM hurdle 12.8%. Downtrend -20% vs 200-day avg; 12-1 mom +27%; RSI 46. Quality z -0.28 (ROE 29%).

??? note "Advantest (6857.T) — ⚪ Hold, score +0.25"
    Hold zone: keep any existing position, no new money. Analyst target 42,686 JPY vs 28,800 JPY (+48%, 21 analysts); de-biased α -5.8% vs CAPM hurdle 13.4%. Downtrend -3% vs 200-day avg; 12-1 mom +20%; RSI 52. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? note "ASML (ASML) — ⚪ Hold, score +0.24"
    Hold zone: keep any existing position, no new money. Analyst target 2,096.77 USD vs 1,339.62 USD (+57%, 16 analysts); de-biased α -3.4% vs CAPM hurdle 12.3%. Downtrend -16% vs 200-day avg; 12-1 mom +21%; RSI 47. Quality z +0.42 (ROE 50%).

??? note "INTC (INTC) — ⚪ Hold, score +0.19"
    Hold zone: keep any existing position, no new money. Analyst target 116.37 USD vs 55.80 USD (+109%, 43 analysts); de-biased α +9.1% vs CAPM hurdle 14.0%. Downtrend -37% vs 200-day avg; 12-1 mom +39%; RSI 45. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? note "AMD (AMD) — ⚪ Hold, score +0.12"
    Hold zone: keep any existing position, no new money. Analyst target 619.51 USD vs 470.77 USD (+32%, 50 analysts); de-biased α -10.4% vs CAPM hurdle 14.9%. Uptrend +3% vs 200-day avg; 12-1 mom +99%; RSI 51. Quality z -0.15 (ROE 7%).

??? note "ASX (ASX) — ⚪ Hold, score +0.06"
    Hold zone: keep any existing position, no new money. Analyst target 51.00 USD vs 30.98 USD (+65%, 1 analysts); de-biased α -0.6% vs CAPM hurdle 11.9%. Downtrend -12% vs 200-day avg; 12-1 mom +75%; RSI 45. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? note "Samsung (005930.KS) — ⚪ Hold, score +0.04"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -25% vs 200-day avg; 12-1 mom +69%; RSI 44. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? note "GFS (GFS) — ⚪ Hold, score -0.09"
    Hold zone: not owned, no entry. Analyst target 76.00 USD vs 37.49 USD (+103%, 22 analysts); de-biased α +8.1% vs CAPM hurdle 12.4%. Downtrend -30% vs 200-day avg; 12-1 mom -3%; RSI 46. Quality z -0.21 (ROE 8%).

??? note "ARM (ARM) — ⚪ Hold, score -0.23"
    Hold zone: not owned, no entry. Analyst target 288.70 USD vs 186.68 USD (+55%, 40 analysts); de-biased α -5.8% vs CAPM hurdle 19.6%. Downtrend -22% vs 200-day avg; 12-1 mom +33%; RSI 53. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "Disco (6146.T) — 🔴 Sell, score -0.40"
    Avoid: not owned. Analyst target 81,730 JPY vs 46,120 JPY (+77%, 20 analysts); de-biased α +2.1% vs CAPM hurdle 11.5%. Downtrend -25% vs 200-day avg; 12-1 mom -12%; RSI 50. Quality z +0.06 (ROE 25%).

??? failure "AVGO (AVGO) — 🔴 Sell, score -0.45"
    Avoid: not owned. Analyst target 531.31 USD vs 384.46 USD (+38%, 47 analysts); de-biased α -7.6% vs CAPM hurdle 11.2%. Uptrend +5% vs 200-day avg; 12-1 mom -10%; RSI 63. Quality z +0.26 (ROE 31%).

??? failure "TER (TER) — 🔴 Sell, score -0.45"
    Avoid: not owned. Analyst target 446.47 USD vs 223.44 USD (+100%, 15 analysts); de-biased α +7.4% vs CAPM hurdle 12.3%. Downtrend -34% vs 200-day avg; 12-1 mom +5%; RSI 44. Quality z -0.31 (ROE 20%).

??? failure "TXN (TXN) — 🔴 Sell, score -0.56"
    Avoid: not owned. Analyst target 324.71 USD vs 287.60 USD (+13%, 31 analysts); de-biased α -13.5% vs CAPM hurdle 10.8%. Uptrend +6% vs 200-day avg; 12-1 mom +53%; RSI 52. Quality z +0.24 (ROE 30%).

??? failure "QCOM (QCOM) — 🔴🔴 Strong Sell, score -0.76"
    Avoid: not owned. Analyst target 194.13 USD vs 159.64 USD (+22%, 30 analysts); de-biased α -11.6% vs CAPM hurdle 11.9%. Downtrend -7% vs 200-day avg; 12-1 mom -13%; RSI 48. Quality z +0.70 (ROE 23%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -0.76"
    Avoid: not owned. Analyst target 405.47 USD vs 280.17 USD (+45%, 26 analysts); de-biased α -5.9% vs CAPM hurdle 10.0%. Downtrend -15% vs 200-day avg; 12-1 mom -11%; RSI 38. Quality z +0.31 (ROE 22%).

??? failure "SMIC (0981.HK) — 🔴🔴 Strong Sell, score -0.77"
    Avoid: not owned. Analyst target 95.99 HKD vs 45.94 HKD (+109%, 21 analysts); de-biased α +10.9% vs CAPM hurdle 7.3%. Downtrend -28% vs 200-day avg; 12-1 mom -28%; RSI 37. Quality z -0.99 (ROE 3%).

??? failure "ENTG (ENTG) — 🔴🔴 Strong Sell, score -0.82"
    Avoid: not owned. Analyst target 173.36 USD vs 145.04 USD (+20%, 11 analysts); de-biased α -12.3% vs CAPM hurdle 11.0%. Uptrend +2% vs 200-day avg; 12-1 mom +49%; RSI 49. Quality z -0.02 (ROE 6%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -1.09"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,554 JPY (+40%, 17 analysts); de-biased α -6.9% vs CAPM hurdle 10.8%. Downtrend -13% vs 200-day avg; 12-1 mom +10%; RSI 46. Quality z -0.20 (ROE 10%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -1.33"
    Avoid: not owned. Analyst target 569.78 USD vs 423.61 USD (+35%, 26 analysts); de-biased α -8.5% vs CAPM hurdle 10.3%. Downtrend -4% vs 200-day avg; 12-1 mom -15%; RSI 45. Quality z +0.14 (ROE 7%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -2.94"
    Avoid: not owned. No reliable analyst target: α set to 0. Downtrend -45% vs 200-day avg; 12-1 mom -25%; RSI 42. Quality z -1.00 (ROE 9%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 92 | 770.43 USD | $70,880 | 8.7% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 178,600 KRW | $61,191 | 7.5% | Hold |
| AMAT | Applied Materials | 176 | 296.51 USD | $52,185 | 6.4% | Strong Buy |
| 000660.KS | SK hynix | 48 | 1,177,000 KRW | $42,263 | 5.2% | Strong Buy |
| NVDA | NVIDIA | 304 | 135.43 USD | $41,169 | 5.1% | Strong Buy |
| IFX.DE | Infineon Technologies | 706 | 48.85 EUR | $36,909 | 4.5% | Buy |
| TSM | TSMC | 89 | 342.90 USD | $30,518 | 3.7% | Buy |
| MRVL | Marvell Technology | 143 | 158.75 USD | $22,701 | 2.8% | Strong Buy |
| 6857.T | Advantest | 100 | 28,800 JPY | $17,819 | 2.2% | Hold |
| AMD | Advanced Micro Devices | 37 | 470.77 USD | $17,418 | 2.1% | Hold |
| LRCX | Lam Research | 98 | 177.13 USD | $17,359 | 2.1% | Buy |
| ASML | ASML Holding | 12 | 1,339.62 USD | $16,076 | 2.0% | Hold |
| INTC | Intel | 285 | 55.80 USD | $15,903 | 2.0% | Hold |
| 8035.T | Tokyo Electron | 300 | 8,264 JPY | $15,339 | 1.9% | Buy |
| KLAC | KLA Corp | 92 | 137.37 USD | $12,638 | 1.6% | Buy |
| ASX | ASE Technology | 326 | 30.98 USD | $10,098 | 1.2% | Hold |

## Recent paper trades

| Time | Action | Ticker | Qty | Price (local) | Value (USD) |
|---|---|---|---|---|---|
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
| 2026-12-08 20:28 UTC | TRIM | LRCX | -24 | 189.78 | $4,555 |
| 2026-12-08 20:28 UTC | TRIM | TSM | -38 | 338.96 | $12,880 |
| 2026-12-08 20:28 UTC | SELL (exit) | NVDA | -257 | 129.89 | $33,382 |
| 2026-12-04 09:10 UTC | TRIM | IFX.DE | -95 | 46.25 | $4,748 |
| 2026-12-03 16:35 UTC | ADD | AMAT | 19 | 347.93 | $6,611 |

## How the signals are built

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 58.2%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
