---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-28 06:37 UTC (Mon Dec 28, 01:37 AM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🔴 closed (Mon 01:37) · Tokyo 🔴 closed (Mon 15:37) · Korea 🔴 closed (Mon 15:37) · Hong Kong 🟢 open (Mon 14:37) · Xetra 🔴 closed (Mon 07:37) · Euronext Amsterdam 🔴 closed (Mon 07:37)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$815,295** | $329,691 (40%) | $485,604 (60%) | -18.47% | -74.94% | 🔴 Risk-off (-13.1%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $815,295), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| TRIM | **NVDA**<br><small>NVIDIA</small> | 88 | 141.83 USD | $12,481 | Queued · NYSE/Nasdaq closed | analyst α +0.55 · momentum -0.35 |
| ADD | **ASX**<br><small>ASE Technology</small> | 230 | 30.98 USD | $7,125 | Queued · NYSE/Nasdaq closed | momentum +0.41 · quality -0.28 · ⚠️ rich valuation |
| TRIM | **LRCX**<br><small>Lam Research</small> | 37 | 179.21 USD | $6,631 | Queued · NYSE/Nasdaq closed | analyst α +0.41 · trend -0.21 |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +3.11 | **MU**<br><small>Micron Technology</small> | 760.88 USD | +100% | +6.2% | +110% | -6% | 50 | +0.12 | 8.6% → 9.6% | – | momentum +0.53 · analyst α +0.23 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.95 | **SK hynix**<br><small>000660.KS</small> | 1,133,000 KRW | – | +0.0% | +90% | -26% | 43 | +0.62 | 5.0% → 5.8% | – | momentum +0.35 · quality +0.33 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +1.26 | **AMAT**<br><small>Applied Materials</small> | 297.59 USD | +115% | +10.6% | +20% | -33% | 42 | +0.03 | 5.2% → 5.4% | – | analyst α +0.48 · trend -0.14 |
| 🟢🟢 Strong Buy | +1.04 | **NVDA**<br><small>NVIDIA</small> | 141.83 USD | +131% | +14.0% | -18% | -28% | 47 | +0.47 | 6.7% → 5.2% | TRIM 88 | analyst α +0.55 · momentum -0.35 |
| 🟢🟢 Strong Buy | +0.93 | **MRVL**<br><small>Marvell Technology</small> | 160.80 USD | +83% | +1.9% | +52% | -18% | 50 | -0.12 | 2.8% → 3.0% | – | momentum +0.20 · analyst α +0.15 · ⚠️ rich valuation |
| 🟢 Buy | +0.71 | **Advantest**<br><small>6857.T</small> | 26,425 JPY | +62% | -3.2% | +28% | -11% | 45 | +0.33 | 2.0% → 2.4% | – | quality +0.16 · analyst α -0.12 · ⚠️ rich valuation |
| 🟢 Buy | +0.61 | **TSM**<br><small>TSMC</small> | 348.84 USD | +58% | -3.2% | +15% | -13% | 48 | +0.58 | 3.8% → 3.7% | – | quality +0.28 · analyst α -0.15 |
| 🟢 Buy | +0.45 | **ASX**<br><small>ASE Technology</small> | 30.98 USD | +65% | -0.9% | +92% | -12% | 45 | -0.68 | 1.2% → 2.1% | ADD 230 | momentum +0.41 · quality -0.28 · ⚠️ rich valuation |
| 🟢 Buy | +0.29 | **Tokyo Electron**<br><small>8035.T</small> | 8,018 JPY | +91% | +4.4% | +33% | -23% | 43 | -0.28 | 1.8% → 1.3% | – | analyst α +0.19 · quality -0.18 |
| 🟢 Buy | +0.26 | **LRCX**<br><small>Lam Research</small> | 179.21 USD | +109% | +9.0% | +5% | -36% | 42 | +0.02 | 2.0% → 1.2% | TRIM 37 | analyst α +0.41 · trend -0.21 |
| ⚪ Hold | +0.20 | **ASML**<br><small>ASML Holding</small> | 1,345.50 USD | +56% | -4.3% | +23% | -15% | 47 | +0.42 | 2.5% → 2.5% | – | analyst α -0.19 · quality +0.18 |
| ⚪ Hold | +0.16 | **KLAC**<br><small>KLA Corp</small> | 138.60 USD | +69% | -0.8% | +6% | -23% | 46 | +0.51 | 1.6% → 1.6% | – | quality +0.24 · momentum -0.10 |
| ⚪ Hold | +0.15 | **Samsung**<br><small>005930.KS</small> | 179,400 KRW | – | +0.0% | +68% | -25% | 45 | -0.26 | 7.6% → 7.6% | – | momentum +0.26 · quality -0.16 · ⚠️ cycle-peak P/E |
| ⚪ Hold | +0.07 | **ASMI**<br><small>ASM.AS</small> | 623.20 EUR | +81% | +1.7% | +14% | -22% | 45 | -0.10 | 0.0% → 0.0% | – | analyst α +0.12 · quality -0.06 |
| ⚪ Hold | +0.00 | **Infineon**<br><small>IFX.DE</small> | 49.28 EUR | +76% | +0.3% | +9% | -15% | 56 | -0.04 | 4.6% → 4.6% | – | momentum -0.05 · analyst α +0.05 |
| ⚪ Hold | -0.01 | **INTC**<br><small>Intel</small> | 57.08 USD | +104% | +7.2% | +51% | -36% | 46 | -0.62 | 2.0% → 2.0% | – | analyst α +0.31 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| ⚪ Hold | -0.22 | **AMD**<br><small>Advanced Micro Devices</small> | 481.12 USD | +29% | -11.8% | +89% | +5% | 52 | -0.15 | 2.2% → 2.2% | – | analyst α -0.48 · momentum +0.30 |
| 🔴 Sell | -0.33 | **TER**<br><small>Teradyne</small> | 220.45 USD | +103% | +7.3% | +7% | -35% | 44 | -0.31 | 0.0% → 0.0% | – | analyst α +0.36 · quality -0.21 |
| 🔴 Sell | -0.39 | **ARM**<br><small>Arm Holdings</small> | 184.76 USD | +56% | -6.1% | +45% | -23% | 52 | +0.04 | 0.0% → 0.0% | – | analyst α -0.23 · momentum +0.12 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.42 | **GFS**<br><small>GlobalFoundries</small> | 37.66 USD | +102% | +7.1% | +2% | -30% | 47 | -0.21 | 0.0% → 0.0% | – | analyst α +0.27 · momentum -0.14 |
| 🔴 Sell | -0.57 | **Disco**<br><small>6146.T</small> | 45,750 JPY | +79% | +1.7% | -8% | -25% | 49 | +0.06 | 0.0% → 0.0% | – | momentum -0.23 · analyst α +0.08 |
| 🔴🔴 Strong Sell | -0.80 | **AVGO**<br><small>Broadcom</small> | 398.35 USD | +33% | -9.6% | -14% | +8% | 66 | +0.26 | 0.0% → 0.0% | – | analyst α -0.41 · trend +0.32 |
| 🔴🔴 Strong Sell | -0.85 | **ENTG**<br><small>Entegris</small> | 143.91 USD | +20% | -12.9% | +51% | +1% | 48 | -0.02 | 0.0% → 0.0% | – | analyst α -0.55 · trend +0.18 |
| 🔴🔴 Strong Sell | -0.88 | **QCOM**<br><small>Qualcomm</small> | 164.96 USD | +18% | -13.4% | -2% | -4% | 52 | +0.70 | 0.0% → 0.0% | – | analyst α -0.66 · quality +0.43 |
| 🔴🔴 Strong Sell | -0.94 | **TXN**<br><small>Texas Instruments</small> | 293.70 USD | +11% | -14.9% | +56% | +8% | 54 | +0.24 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.25 |
| 🔴🔴 Strong Sell | -0.99 | **CDNS**<br><small>Cadence Design Systems</small> | 279.51 USD | +45% | -6.5% | -7% | -15% | 39 | +0.31 | 0.0% → 0.0% | – | analyst α -0.27 · momentum -0.20 |
| 🔴🔴 Strong Sell | -1.01 | **AMKR**<br><small>Amkor Technology</small> | 30.58 USD | +150% | +18.8% | -22% | -44% | 43 | -1.00 | 0.0% → 0.0% | – | analyst α +0.85 · quality -0.43 |
| 🔴🔴 Strong Sell | -1.19 | **SMIC**<br><small>0981.HK</small> | 41.86 HKD | +129% | +15.2% | -29% | -34% | 29 | -0.99 | 0.0% → 0.0% | – | analyst α +0.66 · momentum -0.53 · ⚠️ oversold |
| 🔴🔴 Strong Sell | -1.19 | **Shin-Etsu**<br><small>4063.T</small> | 5,501 JPY | +41% | -7.3% | +18% | -13% | 44 | -0.20 | 0.0% → 0.0% | – | analyst α -0.31 · quality -0.11 |
| 🔴🔴 Strong Sell | -1.41 | **SNPS**<br><small>Synopsys</small> | 425.69 USD | +34% | -9.4% | -15% | -3% | 46 | +0.14 | 0.0% → 0.0% | – | analyst α -0.36 · momentum -0.30 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +3.11"
    Within rebalance band of target 9.6%: no trade. Analyst target 1,520.02 USD vs 760.88 USD (+100%, 46 analysts); de-biased α +6.2% vs CAPM hurdle 14.0%. Downtrend -6% vs 200-day avg; 12-1 mom +110%; RSI 50. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +1.95"
    Within rebalance band of target 5.8%: no trade. No reliable analyst target: α set to 0. Downtrend -26% vs 200-day avg; 12-1 mom +90%; RSI 43. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +1.26"
    Within rebalance band of target 5.4%: no trade. Analyst target 638.94 USD vs 297.59 USD (+115%, 36 analysts); de-biased α +10.6% vs CAPM hurdle 11.6%. Downtrend -33% vs 200-day avg; 12-1 mom +20%; RSI 42. Quality z +0.03 (ROE 36%).

??? success "NVDA (NVDA) — 🟢🟢 Strong Buy, score +1.04"
    **TRIM 88 sh** → target 5.2% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 327.70 USD vs 141.83 USD (+131%, 59 analysts); de-biased α +14.0% vs CAPM hurdle 13.9%. Downtrend -28% vs 200-day avg; 12-1 mom -18%; RSI 47. Quality z +0.47 (ROE 101%).

??? success "MRVL (MRVL) — 🟢🟢 Strong Buy, score +0.93"
    Within rebalance band of target 3.0%: no trade. Analyst target 293.88 USD vs 160.80 USD (+83%, 43 analysts); de-biased α +1.9% vs CAPM hurdle 14.1%. Downtrend -18% vs 200-day avg; 12-1 mom +52%; RSI 50. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "Advantest (6857.T) — 🟢 Buy, score +0.71"
    Within rebalance band of target 2.4%: no trade. Analyst target 42,686 JPY vs 26,425 JPY (+62%, 21 analysts); de-biased α -3.2% vs CAPM hurdle 13.4%. Downtrend -11% vs 200-day avg; 12-1 mom +28%; RSI 45. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? success "TSM (TSM) — 🟢 Buy, score +0.61"
    Within rebalance band of target 3.7%: no trade. Analyst target 552.26 USD vs 348.84 USD (+58%, 20 analysts); de-biased α -3.2% vs CAPM hurdle 10.8%. Downtrend -13% vs 200-day avg; 12-1 mom +15%; RSI 48. Quality z +0.58 (ROE 35%).

??? success "ASX (ASX) — 🟢 Buy, score +0.45"
    **ADD 230 sh** → target 2.1% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 51.00 USD vs 30.98 USD (+65%, 1 analysts); de-biased α -0.9% vs CAPM hurdle 11.9%. Downtrend -12% vs 200-day avg; 12-1 mom +92%; RSI 45. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? success "Tokyo Electron (8035.T) — 🟢 Buy, score +0.29"
    Within rebalance band of target 1.3%: no trade. Analyst target 15,275 JPY vs 8,018 JPY (+91%, 23 analysts); de-biased α +4.4% vs CAPM hurdle 12.8%. Downtrend -23% vs 200-day avg; 12-1 mom +33%; RSI 43. Quality z -0.28 (ROE 29%).

??? success "LRCX (LRCX) — 🟢 Buy, score +0.26"
    **TRIM 37 sh** → target 1.2% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 375.06 USD vs 179.21 USD (+109%, 31 analysts); de-biased α +9.0% vs CAPM hurdle 12.6%. Downtrend -36% vs 200-day avg; 12-1 mom +5%; RSI 42. Quality z +0.02 (ROE 65%).

??? note "ASML (ASML) — ⚪ Hold, score +0.20"
    Hold zone: keep any existing position, no new money. Analyst target 2,096.77 USD vs 1,345.50 USD (+56%, 16 analysts); de-biased α -4.3% vs CAPM hurdle 12.3%. Downtrend -15% vs 200-day avg; 12-1 mom +23%; RSI 47. Quality z +0.42 (ROE 50%).

??? note "KLAC (KLAC) — ⚪ Hold, score +0.16"
    Hold zone: keep any existing position, no new money. Analyst target 233.77 USD vs 138.60 USD (+69%, 26 analysts); de-biased α -0.8% vs CAPM hurdle 11.1%. Downtrend -23% vs 200-day avg; 12-1 mom +6%; RSI 46. Quality z +0.51 (ROE 87%).

??? note "Samsung (005930.KS) — ⚪ Hold, score +0.15"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -25% vs 200-day avg; 12-1 mom +68%; RSI 45. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? note "ASMI (ASM.AS) — ⚪ Hold, score +0.07"
    Hold zone: not owned, no entry. Analyst target 1,128.53 EUR vs 623.20 EUR (+81%, 19 analysts); de-biased α +1.7% vs CAPM hurdle 13.2%. Downtrend -22% vs 200-day avg; 12-1 mom +14%; RSI 45. Quality z -0.10 (ROE 19%).

??? note "Infineon (IFX.DE) — ⚪ Hold, score +0.00"
    Hold zone: keep any existing position, no new money. Analyst target 86.74 EUR vs 49.28 EUR (+76%, 23 analysts); de-biased α +0.3% vs CAPM hurdle 14.1%. Downtrend -15% vs 200-day avg; 12-1 mom +9%; RSI 56. Quality z -0.04 (ROE 6%).

??? note "INTC (INTC) — ⚪ Hold, score -0.01"
    Hold zone: keep any existing position, no new money. Analyst target 116.37 USD vs 57.08 USD (+104%, 43 analysts); de-biased α +7.2% vs CAPM hurdle 14.0%. Downtrend -36% vs 200-day avg; 12-1 mom +51%; RSI 46. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? note "AMD (AMD) — ⚪ Hold, score -0.22"
    Hold zone: keep any existing position, no new money. Analyst target 619.51 USD vs 481.12 USD (+29%, 50 analysts); de-biased α -11.8% vs CAPM hurdle 14.9%. Uptrend +5% vs 200-day avg; 12-1 mom +89%; RSI 52. Quality z -0.15 (ROE 7%).

??? failure "TER (TER) — 🔴 Sell, score -0.33"
    Avoid: not owned. Analyst target 446.47 USD vs 220.45 USD (+103%, 15 analysts); de-biased α +7.3% vs CAPM hurdle 12.3%. Downtrend -35% vs 200-day avg; 12-1 mom +7%; RSI 44. Quality z -0.31 (ROE 20%).

??? failure "ARM (ARM) — 🔴 Sell, score -0.39"
    Avoid: not owned. Analyst target 288.70 USD vs 184.76 USD (+56%, 40 analysts); de-biased α -6.1% vs CAPM hurdle 19.6%. Downtrend -23% vs 200-day avg; 12-1 mom +45%; RSI 52. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "GFS (GFS) — 🔴 Sell, score -0.42"
    Avoid: not owned. Analyst target 76.00 USD vs 37.66 USD (+102%, 22 analysts); de-biased α +7.1% vs CAPM hurdle 12.4%. Downtrend -30% vs 200-day avg; 12-1 mom +2%; RSI 47. Quality z -0.21 (ROE 8%).

??? failure "Disco (6146.T) — 🔴 Sell, score -0.57"
    Avoid: not owned. Analyst target 81,730 JPY vs 45,750 JPY (+79%, 20 analysts); de-biased α +1.7% vs CAPM hurdle 11.5%. Downtrend -25% vs 200-day avg; 12-1 mom -8%; RSI 49. Quality z +0.06 (ROE 25%).

??? failure "AVGO (AVGO) — 🔴🔴 Strong Sell, score -0.80"
    Avoid: not owned. Analyst target 531.31 USD vs 398.35 USD (+33%, 47 analysts); de-biased α -9.6% vs CAPM hurdle 11.2%. Uptrend +8% vs 200-day avg; 12-1 mom -14%; RSI 66. Quality z +0.26 (ROE 31%).

??? failure "ENTG (ENTG) — 🔴🔴 Strong Sell, score -0.85"
    Avoid: not owned. Analyst target 173.36 USD vs 143.91 USD (+20%, 11 analysts); de-biased α -12.9% vs CAPM hurdle 11.0%. Uptrend +1% vs 200-day avg; 12-1 mom +51%; RSI 48. Quality z -0.02 (ROE 6%).

??? failure "QCOM (QCOM) — 🔴🔴 Strong Sell, score -0.88"
    Avoid: not owned. Analyst target 194.13 USD vs 164.96 USD (+18%, 30 analysts); de-biased α -13.4% vs CAPM hurdle 11.9%. Downtrend -4% vs 200-day avg; 12-1 mom -2%; RSI 52. Quality z +0.70 (ROE 23%).

??? failure "TXN (TXN) — 🔴🔴 Strong Sell, score -0.94"
    Avoid: not owned. Analyst target 324.71 USD vs 293.70 USD (+11%, 31 analysts); de-biased α -14.9% vs CAPM hurdle 10.8%. Uptrend +8% vs 200-day avg; 12-1 mom +56%; RSI 54. Quality z +0.24 (ROE 30%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -0.99"
    Avoid: not owned. Analyst target 405.47 USD vs 279.51 USD (+45%, 26 analysts); de-biased α -6.5% vs CAPM hurdle 10.0%. Downtrend -15% vs 200-day avg; 12-1 mom -7%; RSI 39. Quality z +0.31 (ROE 22%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -1.01"
    Avoid: not owned. Analyst target 76.40 USD vs 30.58 USD (+150%, 10 analysts); de-biased α +18.8% vs CAPM hurdle 14.0%. Downtrend -44% vs 200-day avg; 12-1 mom -22%; RSI 43. Quality z -1.00 (ROE 9%).

??? failure "SMIC (0981.HK) — 🔴🔴 Strong Sell, score -1.19"
    Avoid: not owned. Analyst target 95.99 HKD vs 41.86 HKD (+129%, 21 analysts); de-biased α +15.2% vs CAPM hurdle 7.3%. Downtrend -34% vs 200-day avg; 12-1 mom -29%; RSI 29. Quality z -0.99 (ROE 3%). ⚠️ oversold.

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -1.19"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,501 JPY (+41%, 17 analysts); de-biased α -7.3% vs CAPM hurdle 10.8%. Downtrend -13% vs 200-day avg; 12-1 mom +18%; RSI 44. Quality z -0.20 (ROE 10%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -1.41"
    Avoid: not owned. Analyst target 569.78 USD vs 425.69 USD (+34%, 26 analysts); de-biased α -9.4% vs CAPM hurdle 10.3%. Downtrend -3% vs 200-day avg; 12-1 mom -15%; RSI 46. Quality z +0.14 (ROE 7%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 92 | 760.88 USD | $70,001 | 8.6% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 179,400 KRW | $61,585 | 7.6% | Hold |
| NVDA | NVIDIA | 387 | 141.83 USD | $54,888 | 6.7% | Strong Buy |
| AMAT | Applied Materials | 142 | 297.59 USD | $42,258 | 5.2% | Strong Buy |
| 000660.KS | SK hynix | 48 | 1,133,000 KRW | $40,762 | 5.0% | Strong Buy |
| IFX.DE | Infineon Technologies | 706 | 49.28 EUR | $37,226 | 4.6% | Hold |
| TSM | TSMC | 89 | 348.84 USD | $31,047 | 3.8% | Buy |
| MRVL | Marvell Technology | 143 | 160.80 USD | $22,994 | 2.8% | Strong Buy |
| ASML | ASML Holding | 15 | 1,345.50 USD | $20,182 | 2.5% | Hold |
| AMD | Advanced Micro Devices | 37 | 481.12 USD | $17,801 | 2.2% | Hold |
| LRCX | Lam Research | 93 | 179.21 USD | $16,667 | 2.0% | Buy |
| INTC | Intel | 285 | 57.08 USD | $16,268 | 2.0% | Hold |
| 6857.T | Advantest | 100 | 26,425 JPY | $16,267 | 2.0% | Buy |
| 8035.T | Tokyo Electron | 300 | 8,018 JPY | $14,807 | 1.8% | Buy |
| KLAC | KLA Corp | 92 | 138.60 USD | $12,751 | 1.6% | Hold |
| ASX | ASE Technology | 326 | 30.98 USD | $10,099 | 1.2% | Buy |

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

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 61.2%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
