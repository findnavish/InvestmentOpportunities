---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-21 18:58 UTC (Mon Dec 21, 01:58 PM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🟢 open (Mon 13:58) · Tokyo 🔴 closed (Tue 03:58) · Korea 🔴 closed (Tue 03:58) · Hong Kong 🔴 closed (Tue 02:58) · Xetra 🔴 closed (Mon 19:58) · Euronext Amsterdam 🔴 closed (Mon 19:58)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$836,133** | $331,067 (40%) | $505,066 (60%) | -16.39% | -74.25% | 🔴 Risk-off (-10.5%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $836,133), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| TRIM | **NVDA**<br><small>NVIDIA</small> | 149 | 141.52 USD | $21,086 | Executed (paper) | analyst α +0.66 · momentum -0.41 |
| ADD | **AMAT**<br><small>Applied Materials</small> | 37 | 312.02 USD | $11,545 | Executed (paper) | analyst α +0.55 · trend -0.16 |
| ADD | **AMD**<br><small>Advanced Micro Devices</small> | 15 | 499.32 USD | $7,490 | Executed (paper) | analyst α -0.41 · momentum +0.41 |
| TRIM | **LRCX**<br><small>Lam Research</small> | 27 | 187.74 USD | $5,069 | Executed (paper) | analyst α +0.41 · trend -0.21 |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +3.00 | **MU**<br><small>Micron Technology</small> | 793.44 USD | +92% | +6.3% | +178% | -1% | 53 | +0.12 | 8.7% → 9.8% | – | momentum +0.53 · analyst α +0.27 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.82 | **SK hynix**<br><small>000660.KS</small> | 1,245,000 KRW | – | +0.0% | +97% | -19% | 52 | +0.62 | 5.4% → 5.8% | – | quality +0.33 · momentum +0.30 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +1.47 | **AMAT**<br><small>Applied Materials</small> | 312.02 USD | +105% | +10.3% | +34% | -29% | 45 | +0.03 | 6.6% → 6.6% | ADD 37 | analyst α +0.55 · trend -0.16 |
| 🟢🟢 Strong Buy | +0.98 | **NVDA**<br><small>NVIDIA</small> | 141.52 USD | +132% | +16.3% | -16% | -29% | 46 | +0.47 | 5.1% → 5.1% | TRIM 149 | analyst α +0.66 · momentum -0.41 |
| 🟢 Buy | +0.67 | **AMD**<br><small>Advanced Micro Devices</small> | 499.32 USD | +24% | -10.8% | +143% | +10% | 55 | -0.15 | 2.2% → 2.2% | ADD 15 | analyst α -0.41 · momentum +0.41 |
| 🟢 Buy | +0.58 | **MRVL**<br><small>Marvell Technology</small> | 171.77 USD | +71% | +1.1% | +64% | -12% | 56 | -0.12 | 2.3% → 2.0% | – | momentum +0.20 · quality -0.08 · ⚠️ rich valuation |
| 🟢 Buy | +0.56 | **TSM**<br><small>TSMC</small> | 355.58 USD | +55% | -1.8% | +25% | -11% | 50 | +0.58 | 3.8% → 3.6% | – | quality +0.28 · analyst α -0.12 |
| 🟢 Buy | +0.47 | **Advantest**<br><small>6857.T</small> | 29,925 JPY | +43% | -5.8% | +34% | +1% | 56 | +0.33 | 2.2% → 1.7% | – | analyst α -0.19 · quality +0.16 · ⚠️ rich valuation |
| 🟢 Buy | +0.45 | **LRCX**<br><small>Lam Research</small> | 187.74 USD | +100% | +8.8% | +24% | -33% | 45 | +0.02 | 2.2% → 2.2% | TRIM 27 | analyst α +0.41 · trend -0.21 |
| 🟢 Buy | +0.31 | **Tokyo Electron**<br><small>8035.T</small> | 8,558 JPY | +78% | +3.6% | +37% | -18% | 50 | -0.28 | 1.9% → 1.4% | – | analyst α +0.19 · quality -0.18 |
| 🟢 Buy | +0.27 | **ASML**<br><small>ASML Holding</small> | 1,395.13 USD | +50% | -3.5% | +32% | -12% | 52 | +0.42 | 2.0% → 1.6% | – | quality +0.18 · analyst α -0.15 |
| ⚪ Hold | +0.19 | **ASMI**<br><small>ASM.AS</small> | 645.00 EUR | +75% | +2.4% | +25% | -20% | 49 | -0.10 | 0.0% → 0.0% | – | analyst α +0.15 · quality -0.06 |
| ⚪ Hold | +0.17 | **ASX**<br><small>ASE Technology</small> | 32.67 USD | +56% | -0.9% | +107% | -7% | 49 | -0.68 | 1.3% → 1.3% | – | momentum +0.35 · quality -0.28 · ⚠️ rich valuation |
| ⚪ Hold | +0.12 | **Infineon**<br><small>IFX.DE</small> | 50.01 EUR | +73% | +1.9% | +25% | -14% | 59 | -0.04 | 4.5% → 4.5% | – | analyst α +0.08 · quality -0.04 |
| ⚪ Hold | +0.09 | **Samsung**<br><small>005930.KS</small> | 185,700 KRW | – | +0.0% | +73% | -22% | 48 | -0.26 | 7.6% → 7.6% | – | momentum +0.26 · quality -0.16 · ⚠️ cycle-peak P/E |
| ⚪ Hold | +0.03 | **KLAC**<br><small>KLA Corp</small> | 145.11 USD | +61% | -0.5% | +16% | -20% | 50 | +0.51 | 2.6% → 2.6% | – | quality +0.24 · momentum -0.12 |
| ⚪ Hold | -0.01 | **INTC**<br><small>Intel</small> | 58.26 USD | +100% | +8.3% | +54% | -34% | 48 | -0.62 | 2.0% → 2.0% | – | analyst α +0.36 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.25 | **GFS**<br><small>GlobalFoundries</small> | 39.48 USD | +93% | +7.0% | +8% | -27% | 51 | -0.21 | 0.0% → 0.0% | – | analyst α +0.31 · momentum -0.14 |
| 🔴 Sell | -0.37 | **ARM**<br><small>Arm Holdings</small> | 195.70 USD | +48% | -6.1% | +56% | -18% | 58 | +0.04 | 0.0% → 0.0% | – | analyst α -0.27 · momentum +0.14 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.42 | **Disco**<br><small>6146.T</small> | 47,510 JPY | +72% | +2.2% | -1% | -23% | 54 | +0.06 | 0.0% → 0.0% | – | momentum -0.20 · analyst α +0.12 |
| 🔴 Sell | -0.65 | **AVGO**<br><small>Broadcom</small> | 395.74 USD | +34% | -7.2% | +6% | +8% | 69 | +0.26 | 0.0% → 0.0% | – | analyst α -0.31 · momentum -0.17 |
| 🔴 Sell | -0.69 | **QCOM**<br><small>Qualcomm</small> | 163.87 USD | +18% | -11.0% | -6% | -4% | 51 | +0.70 | 0.0% → 0.0% | – | analyst α -0.48 · quality +0.43 |
| 🔴 Sell | -0.71 | **TER**<br><small>Teradyne</small> | 240.22 USD | +86% | +5.3% | +20% | -29% | 49 | -0.31 | 0.0% → 0.0% | – | analyst α +0.23 · quality -0.21 |
| 🔴 Sell | -0.73 | **AMKR**<br><small>Amkor Technology</small> | 32.13 USD | +138% | +18.0% | -13% | -41% | 46 | -1.00 | 0.0% → 0.0% | – | analyst α +0.85 · quality -0.43 |
| 🔴🔴 Strong Sell | -0.87 | **TXN**<br><small>Texas Instruments</small> | 295.39 USD | +10% | -12.9% | +66% | +9% | 55 | +0.24 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.25 |
| 🔴🔴 Strong Sell | -1.03 | **ENTG**<br><small>Entegris</small> | 152.99 USD | +13% | -12.5% | +64% | +8% | 53 | -0.02 | 0.0% → 0.0% | – | analyst α -0.66 · trend +0.18 |
| 🔴🔴 Strong Sell | -1.07 | **CDNS**<br><small>Cadence Design Systems</small> | 323.89 USD | +25% | -9.3% | -3% | -2% | 57 | +0.31 | 0.0% → 0.0% | – | analyst α -0.36 · momentum -0.23 |
| 🔴🔴 Strong Sell | -1.21 | **Shin-Etsu**<br><small>4063.T</small> | 5,641 JPY | +38% | -6.0% | +16% | -11% | 49 | -0.20 | 0.0% → 0.0% | – | analyst α -0.23 · quality -0.11 |
| 🔴🔴 Strong Sell | -1.44 | **SMIC**<br><small>0981.HK</small> | 49.18 HKD | +95% | +8.9% | -27% | -23% | 45 | -0.99 | 0.0% → 0.0% | – | momentum -0.53 · analyst α +0.48 |
| 🔴🔴 Strong Sell | -1.73 | **SNPS**<br><small>Synopsys</small> | 480.47 USD | +19% | -11.0% | -6% | +9% | 61 | +0.14 | 0.0% → 0.0% | – | analyst α -0.55 · momentum -0.30 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +3.00"
    Within rebalance band of target 9.8%: no trade. Analyst target 1,520.02 USD vs 793.44 USD (+92%, 46 analysts); de-biased α +6.3% vs CAPM hurdle 14.0%. Downtrend -1% vs 200-day avg; 12-1 mom +178%; RSI 53. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +1.82"
    Within rebalance band of target 5.8%: no trade. No reliable analyst target: α set to 0. Downtrend -19% vs 200-day avg; 12-1 mom +97%; RSI 52. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +1.47"
    **ADD 37 sh** → target 6.6% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 638.94 USD vs 312.02 USD (+105%, 36 analysts); de-biased α +10.3% vs CAPM hurdle 11.6%. Downtrend -29% vs 200-day avg; 12-1 mom +34%; RSI 45. Quality z +0.03 (ROE 36%).

??? success "NVDA (NVDA) — 🟢🟢 Strong Buy, score +0.98"
    **TRIM 149 sh** → target 5.1% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 327.70 USD vs 141.52 USD (+132%, 59 analysts); de-biased α +16.3% vs CAPM hurdle 13.9%. Downtrend -29% vs 200-day avg; 12-1 mom -16%; RSI 46. Quality z +0.47 (ROE 101%).

??? success "AMD (AMD) — 🟢 Buy, score +0.67"
    **ADD 15 sh** → target 2.2% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 619.51 USD vs 499.32 USD (+24%, 50 analysts); de-biased α -10.8% vs CAPM hurdle 14.9%. Uptrend +10% vs 200-day avg; 12-1 mom +143%; RSI 55. Quality z -0.15 (ROE 7%).

??? success "MRVL (MRVL) — 🟢 Buy, score +0.58"
    Within rebalance band of target 2.0%: no trade. Analyst target 293.88 USD vs 171.77 USD (+71%, 43 analysts); de-biased α +1.1% vs CAPM hurdle 14.1%. Downtrend -12% vs 200-day avg; 12-1 mom +64%; RSI 56. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "TSM (TSM) — 🟢 Buy, score +0.56"
    Within rebalance band of target 3.6%: no trade. Analyst target 552.26 USD vs 355.58 USD (+55%, 20 analysts); de-biased α -1.8% vs CAPM hurdle 10.8%. Downtrend -11% vs 200-day avg; 12-1 mom +25%; RSI 50. Quality z +0.58 (ROE 35%).

??? success "Advantest (6857.T) — 🟢 Buy, score +0.47"
    Within rebalance band of target 1.7%: no trade. Analyst target 42,686 JPY vs 29,925 JPY (+43%, 21 analysts); de-biased α -5.8% vs CAPM hurdle 13.4%. Uptrend +1% vs 200-day avg; 12-1 mom +34%; RSI 56. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? success "LRCX (LRCX) — 🟢 Buy, score +0.45"
    **TRIM 27 sh** → target 2.2% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 375.06 USD vs 187.74 USD (+100%, 31 analysts); de-biased α +8.8% vs CAPM hurdle 12.6%. Downtrend -33% vs 200-day avg; 12-1 mom +24%; RSI 45. Quality z +0.02 (ROE 65%).

??? success "Tokyo Electron (8035.T) — 🟢 Buy, score +0.31"
    Within rebalance band of target 1.4%: no trade. Analyst target 15,275 JPY vs 8,558 JPY (+78%, 23 analysts); de-biased α +3.6% vs CAPM hurdle 12.8%. Downtrend -18% vs 200-day avg; 12-1 mom +37%; RSI 50. Quality z -0.28 (ROE 29%).

??? success "ASML (ASML) — 🟢 Buy, score +0.27"
    Within rebalance band of target 1.6%: no trade. Analyst target 2,096.77 USD vs 1,395.13 USD (+50%, 16 analysts); de-biased α -3.5% vs CAPM hurdle 12.3%. Downtrend -12% vs 200-day avg; 12-1 mom +32%; RSI 52. Quality z +0.42 (ROE 50%).

??? note "ASMI (ASM.AS) — ⚪ Hold, score +0.19"
    Hold zone: not owned, no entry. Analyst target 1,128.53 EUR vs 645.00 EUR (+75%, 19 analysts); de-biased α +2.4% vs CAPM hurdle 13.2%. Downtrend -20% vs 200-day avg; 12-1 mom +25%; RSI 49. Quality z -0.10 (ROE 19%).

??? note "ASX (ASX) — ⚪ Hold, score +0.17"
    Hold zone: keep any existing position, no new money. Analyst target 51.00 USD vs 32.67 USD (+56%, 1 analysts); de-biased α -0.9% vs CAPM hurdle 11.9%. Downtrend -7% vs 200-day avg; 12-1 mom +107%; RSI 49. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? note "Infineon (IFX.DE) — ⚪ Hold, score +0.12"
    Hold zone: keep any existing position, no new money. Analyst target 86.74 EUR vs 50.01 EUR (+73%, 23 analysts); de-biased α +1.9% vs CAPM hurdle 14.1%. Downtrend -14% vs 200-day avg; 12-1 mom +25%; RSI 59. Quality z -0.04 (ROE 6%).

??? note "Samsung (005930.KS) — ⚪ Hold, score +0.09"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -22% vs 200-day avg; 12-1 mom +73%; RSI 48. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? note "KLAC (KLAC) — ⚪ Hold, score +0.03"
    Hold zone: keep any existing position, no new money. Analyst target 233.77 USD vs 145.11 USD (+61%, 26 analysts); de-biased α -0.5% vs CAPM hurdle 11.1%. Downtrend -20% vs 200-day avg; 12-1 mom +16%; RSI 50. Quality z +0.51 (ROE 87%).

??? note "INTC (INTC) — ⚪ Hold, score -0.01"
    Hold zone: keep any existing position, no new money. Analyst target 116.37 USD vs 58.26 USD (+100%, 43 analysts); de-biased α +8.3% vs CAPM hurdle 14.0%. Downtrend -34% vs 200-day avg; 12-1 mom +54%; RSI 48. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? failure "GFS (GFS) — 🔴 Sell, score -0.25"
    Avoid: not owned. Analyst target 76.00 USD vs 39.48 USD (+93%, 22 analysts); de-biased α +7.0% vs CAPM hurdle 12.4%. Downtrend -27% vs 200-day avg; 12-1 mom +8%; RSI 51. Quality z -0.21 (ROE 8%).

??? failure "ARM (ARM) — 🔴 Sell, score -0.37"
    Avoid: not owned. Analyst target 288.70 USD vs 195.70 USD (+48%, 40 analysts); de-biased α -6.1% vs CAPM hurdle 19.6%. Downtrend -18% vs 200-day avg; 12-1 mom +56%; RSI 58. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "Disco (6146.T) — 🔴 Sell, score -0.42"
    Avoid: not owned. Analyst target 81,730 JPY vs 47,510 JPY (+72%, 20 analysts); de-biased α +2.2% vs CAPM hurdle 11.5%. Downtrend -23% vs 200-day avg; 12-1 mom -1%; RSI 54. Quality z +0.06 (ROE 25%).

??? failure "AVGO (AVGO) — 🔴 Sell, score -0.65"
    Avoid: not owned. Analyst target 531.31 USD vs 395.74 USD (+34%, 47 analysts); de-biased α -7.2% vs CAPM hurdle 11.2%. Uptrend +8% vs 200-day avg; 12-1 mom +6%; RSI 69. Quality z +0.26 (ROE 31%).

??? failure "QCOM (QCOM) — 🔴 Sell, score -0.69"
    Avoid: not owned. Analyst target 194.13 USD vs 163.87 USD (+18%, 30 analysts); de-biased α -11.0% vs CAPM hurdle 11.9%. Downtrend -4% vs 200-day avg; 12-1 mom -6%; RSI 51. Quality z +0.70 (ROE 23%).

??? failure "TER (TER) — 🔴 Sell, score -0.71"
    Avoid: not owned. Analyst target 446.47 USD vs 240.22 USD (+86%, 15 analysts); de-biased α +5.3% vs CAPM hurdle 12.3%. Downtrend -29% vs 200-day avg; 12-1 mom +20%; RSI 49. Quality z -0.31 (ROE 20%).

??? failure "AMKR (AMKR) — 🔴 Sell, score -0.73"
    Avoid: not owned. Analyst target 76.40 USD vs 32.13 USD (+138%, 10 analysts); de-biased α +18.0% vs CAPM hurdle 14.0%. Downtrend -41% vs 200-day avg; 12-1 mom -13%; RSI 46. Quality z -1.00 (ROE 9%).

??? failure "TXN (TXN) — 🔴🔴 Strong Sell, score -0.87"
    Avoid: not owned. Analyst target 324.71 USD vs 295.39 USD (+10%, 31 analysts); de-biased α -12.9% vs CAPM hurdle 10.8%. Uptrend +9% vs 200-day avg; 12-1 mom +66%; RSI 55. Quality z +0.24 (ROE 30%).

??? failure "ENTG (ENTG) — 🔴🔴 Strong Sell, score -1.03"
    Avoid: not owned. Analyst target 173.36 USD vs 152.99 USD (+13%, 11 analysts); de-biased α -12.5% vs CAPM hurdle 11.0%. Uptrend +8% vs 200-day avg; 12-1 mom +64%; RSI 53. Quality z -0.02 (ROE 6%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -1.07"
    Avoid: not owned. Analyst target 405.47 USD vs 323.89 USD (+25%, 26 analysts); de-biased α -9.3% vs CAPM hurdle 10.0%. Downtrend -2% vs 200-day avg; 12-1 mom -3%; RSI 57. Quality z +0.31 (ROE 22%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -1.21"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,641 JPY (+38%, 17 analysts); de-biased α -6.0% vs CAPM hurdle 10.8%. Downtrend -11% vs 200-day avg; 12-1 mom +16%; RSI 49. Quality z -0.20 (ROE 10%).

??? failure "SMIC (0981.HK) — 🔴🔴 Strong Sell, score -1.44"
    Avoid: not owned. Analyst target 95.99 HKD vs 49.18 HKD (+95%, 21 analysts); de-biased α +8.9% vs CAPM hurdle 7.3%. Downtrend -23% vs 200-day avg; 12-1 mom -27%; RSI 45. Quality z -0.99 (ROE 3%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -1.73"
    Avoid: not owned. Analyst target 569.78 USD vs 480.47 USD (+19%, 26 analysts); de-biased α -11.0% vs CAPM hurdle 10.3%. Uptrend +9% vs 200-day avg; 12-1 mom -6%; RSI 61. Quality z +0.14 (ROE 7%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 92 | 793.44 USD | $72,996 | 8.7% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 185,700 KRW | $63,784 | 7.6% | Hold |
| AMAT | Applied Materials | 176 | 312.02 USD | $54,916 | 6.6% | Strong Buy |
| 000660.KS | SK hynix | 48 | 1,245,000 KRW | $44,817 | 5.4% | Strong Buy |
| NVDA | NVIDIA | 304 | 141.52 USD | $43,022 | 5.1% | Strong Buy |
| IFX.DE | Infineon Technologies | 706 | 50.01 EUR | $37,786 | 4.5% | Hold |
| TSM | TSMC | 89 | 355.58 USD | $31,647 | 3.8% | Buy |
| KLAC | KLA Corp | 150 | 145.11 USD | $21,767 | 2.6% | Hold |
| MRVL | Marvell Technology | 111 | 171.77 USD | $19,067 | 2.3% | Buy |
| 6857.T | Advantest | 100 | 29,925 JPY | $18,513 | 2.2% | Buy |
| AMD | Advanced Micro Devices | 37 | 499.32 USD | $18,475 | 2.2% | Buy |
| LRCX | Lam Research | 98 | 187.74 USD | $18,399 | 2.2% | Buy |
| ASML | ASML Holding | 12 | 1,395.13 USD | $16,742 | 2.0% | Buy |
| INTC | Intel | 285 | 58.26 USD | $16,603 | 2.0% | Hold |
| 8035.T | Tokyo Electron | 300 | 8,558 JPY | $15,883 | 1.9% | Buy |
| ASX | ASE Technology | 326 | 32.67 USD | $10,650 | 1.3% | Hold |

## Recent paper trades

| Time | Action | Ticker | Qty | Price (local) | Value (USD) |
|---|---|---|---|---|---|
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
| 2026-12-03 16:35 UTC | TRIM | MRVL | -71 | 162.73 | $11,554 |
| 2026-12-03 16:35 UTC | TRIM | ASX | -194 | 36.01 | $6,985 |

## How the signals are built

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 52.5%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
