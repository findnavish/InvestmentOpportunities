---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-11 03:30 UTC (Thu Dec 10, 10:30 PM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🔴 closed (Thu 22:30) · Tokyo 🟢 open (Fri 12:30) · Korea 🟢 open (Fri 12:30) · Hong Kong 🟢 open (Fri 11:30) · Xetra 🔴 closed (Fri 04:30) · Euronext Amsterdam 🔴 closed (Fri 04:30)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$794,540** | $376,063 (47%) | $418,477 (53%) | -20.55% | -77.22% | 🔴 Risk-off (-20.5%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $794,540), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| ADD | **AMAT**<br><small>Applied Materials</small> | 71 | 296.62 USD | $21,060 | Queued · NYSE/Nasdaq closed | analyst α +0.66 · trend -0.12 |
| ADD | **SK hynix**<br><small>000660.KS</small> | 23 | 1,174,000 KRW | $20,275 | Executed (paper) | momentum +0.41 · quality +0.33 · ⚠️ cycle-peak P/E, high σ(e) |
| ADD | **INTC**<br><small>Intel</small> | 312 | 53.27 USD | $16,620 | Queued · NYSE/Nasdaq closed | analyst α +0.85 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| ADD | **Infineon**<br><small>IFX.DE</small> | 225 | 45.71 EUR | $11,078 | Queued · Xetra closed | analyst α +0.15 · momentum +0.10 |
| BUY (new) | **AMD**<br><small>Advanced Micro Devices</small> | 22 | 407.02 USD | $8,954 | Queued · NYSE/Nasdaq closed | momentum +0.35 · analyst α -0.31 |
| ADD | **LRCX**<br><small>Lam Research</small> | 47 | 177.68 USD | $8,351 | Queued · NYSE/Nasdaq closed | analyst α +0.41 · trend -0.16 |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +2.88 | **MU**<br><small>Micron Technology</small> | 709.00 USD | +114% | +9.1% | +188% | -10% | 47 | +0.12 | 9.9% → 10.0% | – | analyst α +0.55 · momentum +0.53 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.68 | **SK hynix**<br><small>000660.KS</small> | 1,174,000 KRW | – | +0.0% | +134% | -23% | 46 | +0.62 | 7.1% → 7.1% | ADD 23 | momentum +0.41 · quality +0.33 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +1.31 | **AMAT**<br><small>Applied Materials</small> | 296.62 USD | +115% | +10.0% | +40% | -33% | 38 | +0.03 | 5.2% → 7.9% | ADD 71 | analyst α +0.66 · trend -0.12 |
| 🟢🟢 Strong Buy | +0.99 | **INTC**<br><small>Intel</small> | 53.27 USD | +118% | +10.1% | +44% | -40% | 39 | -0.62 | 1.9% → 4.0% | ADD 312 | analyst α +0.85 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| 🟢🟢 Strong Buy | +0.87 | **MRVL**<br><small>Marvell Technology</small> | 145.23 USD | +102% | +6.1% | +74% | -25% | 43 | -0.12 | 4.1% → 4.0% | – | analyst α +0.27 · momentum +0.23 · ⚠️ rich valuation |
| 🟢 Buy | +0.54 | **LRCX**<br><small>Lam Research</small> | 177.68 USD | +111% | +8.7% | +35% | -37% | 37 | +0.02 | 2.5% → 3.6% | ADD 47 | analyst α +0.41 · trend -0.16 |
| 🟢 Buy | +0.54 | **Infineon**<br><small>IFX.DE</small> | 45.71 EUR | +90% | +3.1% | +44% | -21% | 45 | -0.04 | 2.4% → 3.8% | ADD 225 | analyst α +0.15 · momentum +0.10 |
| 🟢 Buy | +0.39 | **TSM**<br><small>TSMC</small> | 324.27 USD | +70% | -0.9% | +32% | -19% | 37 | +0.58 | 3.6% → 3.3% | – | quality +0.28 · analyst α -0.12 |
| 🟢 Buy | +0.29 | **Advantest**<br><small>6857.T</small> | 25,790 JPY | +66% | -2.9% | +54% | -13% | 42 | +0.33 | 2.0% → 1.4% | – | analyst α -0.27 · momentum +0.17 · ⚠️ rich valuation |
| 🟢 Buy | +0.26 | **AMD**<br><small>Advanced Micro Devices</small> | 407.02 USD | +52% | -6.7% | +132% | -8% | 41 | -0.15 | 0.0% → 1.2% | BUY 22 | momentum +0.35 · analyst α -0.31 |
| ⚪ Hold | +0.25 | **Tokyo Electron**<br><small>8035.T</small> | 7,714 JPY | +98% | +5.6% | +46% | -26% | 39 | -0.28 | 0.0% → 0.0% | – | analyst α +0.23 · quality -0.18 |
| ⚪ Hold | +0.21 | **ASMI**<br><small>ASM.AS</small> | 607.80 EUR | +86% | +2.2% | +42% | -25% | 40 | -0.10 | 0.0% → 0.0% | – | analyst α +0.12 · quality -0.06 |
| ⚪ Hold | +0.08 | **KLAC**<br><small>KLA Corp</small> | 135.96 USD | +72% | -0.7% | +25% | -25% | 43 | +0.51 | 2.6% → 2.6% | – | quality +0.24 · analyst α -0.08 |
| ⚪ Hold | +0.07 | **Samsung**<br><small>005930.KS</small> | 176,400 KRW | – | +0.0% | +112% | -26% | 40 | -0.26 | 7.6% → 7.6% | – | momentum +0.26 · quality -0.16 · ⚠️ cycle-peak P/E |
| ⚪ Hold | +0.04 | **ASML**<br><small>ASML Holding</small> | 1,247.30 USD | +68% | -1.9% | +36% | -22% | 35 | +0.42 | 1.9% → 1.9% | – | analyst α -0.19 · quality +0.18 |
| ⚪ Hold | +0.01 | **Disco**<br><small>6146.T</small> | 43,500 JPY | +88% | +3.3% | +10% | -31% | 44 | +0.06 | 0.0% → 0.0% | – | analyst α +0.19 · momentum -0.14 |
| ⚪ Hold | -0.03 | **ASX**<br><small>ASE Technology</small> | 31.22 USD | +63% | -1.4% | +124% | -11% | 44 | -0.68 | 1.8% → 1.8% | – | momentum +0.30 · quality -0.28 · ⚠️ rich valuation |
| ⚪ Hold | -0.10 | **GFS**<br><small>GlobalFoundries</small> | 36.34 USD | +109% | +8.3% | +2% | -33% | 42 | -0.21 | 0.0% → 0.0% | – | analyst α +0.36 · momentum -0.17 |
| ⚪ Hold | -0.13 | **TER**<br><small>Teradyne</small> | 211.06 USD | +112% | +8.9% | +23% | -39% | 39 | -0.31 | 0.0% → 0.0% | – | analyst α +0.48 · trend -0.21 |
| ⚪ Hold | -0.18 | **ARM**<br><small>Arm Holdings</small> | 152.16 USD | +90% | +1.6% | +28% | -36% | 39 | +0.04 | 0.0% → 0.0% | – | trend -0.14 · analyst α +0.08 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.51 | **ENTG**<br><small>Entegris</small> | 134.39 USD | +29% | -11.4% | +50% | -5% | 44 | -0.02 | 0.0% → 0.0% | – | analyst α -0.55 · trend +0.21 |
| 🔴 Sell | -0.54 | **TXN**<br><small>Texas Instruments</small> | 269.66 USD | +20% | -13.1% | +71% | +1% | 44 | +0.24 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.32 |
| 🔴 Sell | -0.61 | **NVDA**<br><small>NVIDIA</small> | 125.51 USD | – | +0.0% | -8% | -37% | 31 | +0.47 | 0.0% → 0.0% | – | momentum -0.30 · quality +0.21 |
| 🔴 Sell | -0.74 | **QCOM**<br><small>Qualcomm</small> | 151.93 USD | +28% | -11.5% | +0% | -11% | 40 | +0.70 | 0.0% → 0.0% | – | analyst α -0.66 · quality +0.43 |
| 🔴🔴 Strong Sell | -0.79 | **CDNS**<br><small>Cadence Design Systems</small> | 297.24 USD | +36% | -9.4% | -1% | -10% | 45 | +0.31 | 0.0% → 0.0% | – | analyst α -0.41 · momentum -0.23 |
| 🔴🔴 Strong Sell | -0.84 | **AVGO**<br><small>Broadcom</small> | 322.25 USD | +65% | -2.4% | -18% | -12% | 48 | +0.26 | 0.0% → 0.0% | – | momentum -0.35 · analyst α -0.23 |
| 🔴🔴 Strong Sell | -0.93 | **SNPS**<br><small>Synopsys</small> | 442.20 USD | +29% | -11.3% | -1% | +0% | 52 | +0.14 | 0.0% → 0.0% | – | analyst α -0.48 · momentum -0.26 |
| 🔴🔴 Strong Sell | -1.16 | **Shin-Etsu**<br><small>4063.T</small> | 5,493 JPY | +41% | -7.9% | +24% | -14% | 41 | -0.20 | 0.0% → 0.0% | – | analyst α -0.36 · quality -0.11 |
| 🔴🔴 Strong Sell | -1.25 | **SMIC**<br><small>0981.HK</small> | 49.04 HKD | +96% | +6.1% | -27% | -23% | 46 | -0.99 | 0.0% → 0.0% | – | momentum -0.53 · quality -0.33 |
| 🔴🔴 Strong Sell | -2.60 | **AMKR**<br><small>Amkor Technology</small> | 29.99 USD | – | +0.0% | -22% | -45% | 39 | -1.00 | 0.0% → 0.0% | – | quality -0.43 · momentum -0.41 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +2.88"
    Within rebalance band of target 10.0%: no trade. Analyst target 1,520.02 USD vs 709.00 USD (+114%, 46 analysts); de-biased α +9.1% vs CAPM hurdle 14.0%. Downtrend -10% vs 200-day avg; 12-1 mom +188%; RSI 47. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +1.68"
    **ADD 23 sh** → target 7.1% of NAV (sized ∝ score ÷ σ(e), cap 10%). No reliable analyst target: α set to 0. Downtrend -23% vs 200-day avg; 12-1 mom +134%; RSI 46. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +1.31"
    **ADD 71 sh** → target 7.9% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 638.94 USD vs 296.62 USD (+115%, 36 analysts); de-biased α +10.0% vs CAPM hurdle 11.6%. Downtrend -33% vs 200-day avg; 12-1 mom +40%; RSI 38. Quality z +0.03 (ROE 36%).

??? success "INTC (INTC) — 🟢🟢 Strong Buy, score +0.99"
    **ADD 312 sh** → target 4.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 116.37 USD vs 53.27 USD (+118%, 43 analysts); de-biased α +10.1% vs CAPM hurdle 14.0%. Downtrend -40% vs 200-day avg; 12-1 mom +44%; RSI 39. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? success "MRVL (MRVL) — 🟢🟢 Strong Buy, score +0.87"
    Within rebalance band of target 4.0%: no trade. Analyst target 293.88 USD vs 145.23 USD (+102%, 43 analysts); de-biased α +6.1% vs CAPM hurdle 14.1%. Downtrend -25% vs 200-day avg; 12-1 mom +74%; RSI 43. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "LRCX (LRCX) — 🟢 Buy, score +0.54"
    **ADD 47 sh** → target 3.6% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 375.06 USD vs 177.68 USD (+111%, 31 analysts); de-biased α +8.7% vs CAPM hurdle 12.6%. Downtrend -37% vs 200-day avg; 12-1 mom +35%; RSI 37. Quality z +0.02 (ROE 65%).

??? success "Infineon (IFX.DE) — 🟢 Buy, score +0.54"
    **ADD 225 sh** → target 3.8% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 86.74 EUR vs 45.71 EUR (+90%, 23 analysts); de-biased α +3.1% vs CAPM hurdle 14.1%. Downtrend -21% vs 200-day avg; 12-1 mom +44%; RSI 45. Quality z -0.04 (ROE 6%).

??? success "TSM (TSM) — 🟢 Buy, score +0.39"
    Within rebalance band of target 3.3%: no trade. Analyst target 552.26 USD vs 324.27 USD (+70%, 20 analysts); de-biased α -0.9% vs CAPM hurdle 10.8%. Downtrend -19% vs 200-day avg; 12-1 mom +32%; RSI 37. Quality z +0.58 (ROE 35%).

??? success "Advantest (6857.T) — 🟢 Buy, score +0.29"
    Within rebalance band of target 1.4%: no trade. Analyst target 42,686 JPY vs 25,790 JPY (+66%, 21 analysts); de-biased α -2.9% vs CAPM hurdle 13.4%. Downtrend -13% vs 200-day avg; 12-1 mom +54%; RSI 42. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? success "AMD (AMD) — 🟢 Buy, score +0.26"
    **BUY (new) 22 sh** → target 1.2% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 619.51 USD vs 407.02 USD (+52%, 50 analysts); de-biased α -6.7% vs CAPM hurdle 14.9%. Downtrend -8% vs 200-day avg; 12-1 mom +132%; RSI 41. Quality z -0.15 (ROE 7%).

??? note "Tokyo Electron (8035.T) — ⚪ Hold, score +0.25"
    Hold zone: not owned, no entry. Analyst target 15,275 JPY vs 7,714 JPY (+98%, 23 analysts); de-biased α +5.6% vs CAPM hurdle 12.8%. Downtrend -26% vs 200-day avg; 12-1 mom +46%; RSI 39. Quality z -0.28 (ROE 29%).

??? note "ASMI (ASM.AS) — ⚪ Hold, score +0.21"
    Hold zone: not owned, no entry. Analyst target 1,128.53 EUR vs 607.80 EUR (+86%, 19 analysts); de-biased α +2.2% vs CAPM hurdle 13.2%. Downtrend -25% vs 200-day avg; 12-1 mom +42%; RSI 40. Quality z -0.10 (ROE 19%).

??? note "KLAC (KLAC) — ⚪ Hold, score +0.08"
    Hold zone: keep any existing position, no new money. Analyst target 233.77 USD vs 135.96 USD (+72%, 26 analysts); de-biased α -0.7% vs CAPM hurdle 11.1%. Downtrend -25% vs 200-day avg; 12-1 mom +25%; RSI 43. Quality z +0.51 (ROE 87%).

??? note "Samsung (005930.KS) — ⚪ Hold, score +0.07"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -26% vs 200-day avg; 12-1 mom +112%; RSI 40. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? note "ASML (ASML) — ⚪ Hold, score +0.04"
    Hold zone: keep any existing position, no new money. Analyst target 2,096.77 USD vs 1,247.30 USD (+68%, 16 analysts); de-biased α -1.9% vs CAPM hurdle 12.3%. Downtrend -22% vs 200-day avg; 12-1 mom +36%; RSI 35. Quality z +0.42 (ROE 50%).

??? note "Disco (6146.T) — ⚪ Hold, score +0.01"
    Hold zone: not owned, no entry. Analyst target 81,730 JPY vs 43,500 JPY (+88%, 20 analysts); de-biased α +3.3% vs CAPM hurdle 11.5%. Downtrend -31% vs 200-day avg; 12-1 mom +10%; RSI 44. Quality z +0.06 (ROE 25%).

??? note "ASX (ASX) — ⚪ Hold, score -0.03"
    Hold zone: keep any existing position, no new money. Analyst target 51.00 USD vs 31.22 USD (+63%, 1 analysts); de-biased α -1.4% vs CAPM hurdle 11.9%. Downtrend -11% vs 200-day avg; 12-1 mom +124%; RSI 44. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? note "GFS (GFS) — ⚪ Hold, score -0.10"
    Hold zone: not owned, no entry. Analyst target 76.00 USD vs 36.34 USD (+109%, 22 analysts); de-biased α +8.3% vs CAPM hurdle 12.4%. Downtrend -33% vs 200-day avg; 12-1 mom +2%; RSI 42. Quality z -0.21 (ROE 8%).

??? note "TER (TER) — ⚪ Hold, score -0.13"
    Hold zone: not owned, no entry. Analyst target 446.47 USD vs 211.06 USD (+112%, 15 analysts); de-biased α +8.9% vs CAPM hurdle 12.3%. Downtrend -39% vs 200-day avg; 12-1 mom +23%; RSI 39. Quality z -0.31 (ROE 20%).

??? note "ARM (ARM) — ⚪ Hold, score -0.18"
    Hold zone: not owned, no entry. Analyst target 288.70 USD vs 152.16 USD (+90%, 40 analysts); de-biased α +1.6% vs CAPM hurdle 19.6%. Downtrend -36% vs 200-day avg; 12-1 mom +28%; RSI 39. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "ENTG (ENTG) — 🔴 Sell, score -0.51"
    Avoid: not owned. Analyst target 173.36 USD vs 134.39 USD (+29%, 11 analysts); de-biased α -11.4% vs CAPM hurdle 11.0%. Downtrend -5% vs 200-day avg; 12-1 mom +50%; RSI 44. Quality z -0.02 (ROE 6%).

??? failure "TXN (TXN) — 🔴 Sell, score -0.54"
    Avoid: not owned. Analyst target 324.71 USD vs 269.66 USD (+20%, 31 analysts); de-biased α -13.1% vs CAPM hurdle 10.8%. Uptrend +1% vs 200-day avg; 12-1 mom +71%; RSI 44. Quality z +0.24 (ROE 30%).

??? failure "NVDA (NVDA) — 🔴 Sell, score -0.61"
    Avoid: not owned. No reliable analyst target: α set to 0. Downtrend -37% vs 200-day avg; 12-1 mom -8%; RSI 31. Quality z +0.47 (ROE 101%).

??? failure "QCOM (QCOM) — 🔴 Sell, score -0.74"
    Avoid: not owned. Analyst target 194.13 USD vs 151.93 USD (+28%, 30 analysts); de-biased α -11.5% vs CAPM hurdle 11.9%. Downtrend -11% vs 200-day avg; 12-1 mom +0%; RSI 40. Quality z +0.70 (ROE 23%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -0.79"
    Avoid: not owned. Analyst target 405.47 USD vs 297.24 USD (+36%, 26 analysts); de-biased α -9.4% vs CAPM hurdle 10.0%. Downtrend -10% vs 200-day avg; 12-1 mom -1%; RSI 45. Quality z +0.31 (ROE 22%).

??? failure "AVGO (AVGO) — 🔴🔴 Strong Sell, score -0.84"
    Avoid: not owned. Analyst target 531.31 USD vs 322.25 USD (+65%, 47 analysts); de-biased α -2.4% vs CAPM hurdle 11.2%. Downtrend -12% vs 200-day avg; 12-1 mom -18%; RSI 48. Quality z +0.26 (ROE 31%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -0.93"
    Avoid: not owned. Analyst target 569.78 USD vs 442.20 USD (+29%, 26 analysts); de-biased α -11.3% vs CAPM hurdle 10.3%. Uptrend +0% vs 200-day avg; 12-1 mom -1%; RSI 52. Quality z +0.14 (ROE 7%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -1.16"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,493 JPY (+41%, 17 analysts); de-biased α -7.9% vs CAPM hurdle 10.8%. Downtrend -14% vs 200-day avg; 12-1 mom +24%; RSI 41. Quality z -0.20 (ROE 10%).

??? failure "SMIC (0981.HK) — 🔴🔴 Strong Sell, score -1.25"
    Avoid: not owned. Analyst target 95.99 HKD vs 49.04 HKD (+96%, 21 analysts); de-biased α +6.1% vs CAPM hurdle 7.3%. Downtrend -23% vs 200-day avg; 12-1 mom -27%; RSI 46. Quality z -0.99 (ROE 3%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -2.60"
    Avoid: not owned. No reliable analyst target: α set to 0. Downtrend -45% vs 200-day avg; 12-1 mom -22%; RSI 39. Quality z -1.00 (ROE 9%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 111 | 709.00 USD | $78,699 | 9.9% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 176,400 KRW | $60,664 | 7.6% | Hold |
| 000660.KS | SK hynix | 64 | 1,174,000 KRW | $56,418 | 7.1% | Strong Buy |
| AMAT | Applied Materials | 139 | 296.62 USD | $41,230 | 5.2% | Strong Buy |
| MRVL | Marvell Technology | 225 | 145.23 USD | $32,676 | 4.1% | Strong Buy |
| TSM | TSMC | 89 | 324.27 USD | $28,860 | 3.6% | Buy |
| KLAC | KLA Corp | 150 | 135.96 USD | $20,394 | 2.6% | Hold |
| LRCX | Lam Research | 112 | 177.68 USD | $19,900 | 2.5% | Buy |
| IFX.DE | Infineon Technologies | 383 | 45.71 EUR | $18,857 | 2.4% | Buy |
| 6857.T | Advantest | 100 | 25,790 JPY | $15,958 | 2.0% | Buy |
| INTC | Intel | 285 | 53.27 USD | $15,182 | 1.9% | Strong Buy |
| ASML | ASML Holding | 12 | 1,247.30 USD | $14,968 | 1.9% | Hold |
| ASX | ASE Technology | 470 | 31.22 USD | $14,671 | 1.8% | Hold |

## Recent paper trades

| Time | Action | Ticker | Qty | Price (local) | Value (USD) |
|---|---|---|---|---|---|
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
| 2026-12-02 13:53 UTC | ADD | IFX.DE | 143 | 45.52 | $7,068 |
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

## How the signals are built

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 63.9%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
