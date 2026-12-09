---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-09 21:01 UTC (Wed Dec 09, 04:01 PM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🔴 closed (Wed 16:01) · Tokyo 🔴 closed (Thu 06:01) · Korea 🔴 closed (Thu 06:01) · Hong Kong 🔴 closed (Thu 05:01) · Xetra 🔴 closed (Wed 22:01) · Euronext Amsterdam 🔴 closed (Wed 22:01)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$816,616** | $396,349 (49%) | $420,268 (51%) | -18.34% | -75.99% | 🔴 Risk-off (-16.2%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $816,616), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| BUY (new) | **NVDA**<br><small>NVIDIA</small> | 516 | 132.89 USD | $68,571 | Queued · NYSE/Nasdaq closed | analyst α +0.85 · momentum -0.30 |
| BUY (new) | **AMD**<br><small>Advanced Micro Devices</small> | 32 | 437.99 USD | $14,016 | Queued · NYSE/Nasdaq closed | momentum +0.41 · analyst α -0.31 |
| ADD | **SK hynix**<br><small>000660.KS</small> | 14 | 1,235,500 KRW | $13,124 | Queued · Korea closed | momentum +0.35 · quality +0.33 · ⚠️ cycle-peak P/E, high σ(e) |
| TRIM | **MRVL**<br><small>Marvell Technology</small> | 77 | 153.94 USD | $11,853 | Queued · NYSE/Nasdaq closed | momentum +0.23 · analyst α +0.15 · ⚠️ rich valuation |
| TRIM | **INTC**<br><small>Intel</small> | 147 | 57.54 USD | $8,458 | Queued · NYSE/Nasdaq closed | analyst α +0.48 · trend -0.25 · ⚠️ rich valuation, high σ(e) |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +3.26 | **MU**<br><small>Micron Technology</small> | 739.09 USD | +106% | +7.8% | +197% | -6% | 50 | +0.12 | 10.0% → 10.0% | – | analyst α +0.55 · momentum +0.53 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.81 | **SK hynix**<br><small>000660.KS</small> | 1,235,500 KRW | – | +0.0% | +123% | -19% | 50 | +0.62 | 4.7% → 6.3% | ADD 14 | momentum +0.35 · quality +0.33 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +1.45 | **NVDA**<br><small>NVIDIA</small> | 132.89 USD | +147% | +18.1% | -3% | -34% | 34 | +0.47 | 0.0% → 8.4% | BUY 516 | analyst α +0.85 · momentum -0.30 |
| 🟢🟢 Strong Buy | +1.08 | **AMAT**<br><small>Applied Materials</small> | 325.81 USD | +96% | +6.1% | +39% | -27% | 44 | +0.03 | 5.5% → 5.3% | – | analyst α +0.41 · trend -0.09 |
| 🟢 Buy | +0.74 | **MRVL**<br><small>Marvell Technology</small> | 153.94 USD | +91% | +4.1% | +68% | -20% | 47 | -0.12 | 4.2% → 2.8% | TRIM 77 | momentum +0.23 · analyst α +0.15 · ⚠️ rich valuation |
| 🟢 Buy | +0.58 | **LRCX**<br><small>Lam Research</small> | 191.69 USD | +96% | +5.7% | +36% | -32% | 42 | +0.02 | 2.6% → 3.2% | – | analyst α +0.31 · trend -0.14 |
| 🟢 Buy | +0.47 | **AMD**<br><small>Advanced Micro Devices</small> | 437.99 USD | +41% | -8.5% | +130% | -1% | 45 | -0.15 | 0.0% → 1.7% | BUY 32 | momentum +0.41 · analyst α -0.31 |
| 🟢 Buy | +0.29 | **INTC**<br><small>Intel</small> | 57.54 USD | +102% | +7.0% | +47% | -35% | 43 | -0.62 | 2.0% → 1.0% | TRIM 147 | analyst α +0.48 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| 🟢 Buy | +0.27 | **Advantest**<br><small>6857.T</small> | 26,640 JPY | +60% | -3.4% | +49% | -10% | 44 | +0.33 | 2.0% → 1.0% | – | analyst α -0.27 · quality +0.16 · ⚠️ rich valuation |
| ⚪ Hold | +0.21 | **Infineon**<br><small>IFX.DE</small> | 46.21 EUR | +88% | +3.4% | +35% | -20% | 47 | -0.04 | 2.4% → 2.4% | – | analyst α +0.12 · quality -0.04 |
| ⚪ Hold | +0.20 | **TSM**<br><small>TSMC</small> | 341.20 USD | +62% | -2.2% | +30% | -15% | 41 | +0.58 | 3.7% → 3.7% | – | quality +0.28 · analyst α -0.19 |
| ⚪ Hold | +0.16 | **Tokyo Electron**<br><small>8035.T</small> | 8,084 JPY | +89% | +4.2% | +39% | -22% | 42 | -0.28 | 0.0% → 0.0% | – | analyst α +0.19 · quality -0.18 |
| ⚪ Hold | +0.08 | **Samsung**<br><small>005930.KS</small> | 181,500 KRW | – | +0.0% | +97% | -24% | 42 | -0.26 | 7.7% → 7.7% | – | momentum +0.26 · quality -0.16 · ⚠️ cycle-peak P/E |
| ⚪ Hold | +0.04 | **ASML**<br><small>ASML Holding</small> | 1,310.09 USD | +60% | -3.0% | +36% | -18% | 40 | +0.42 | 1.9% → 1.9% | – | analyst α -0.23 · quality +0.18 |
| ⚪ Hold | +0.04 | **KLAC**<br><small>KLA Corp</small> | 143.54 USD | +63% | -2.1% | +24% | -21% | 47 | +0.51 | 2.6% → 2.6% | – | quality +0.24 · analyst α -0.12 |
| ⚪ Hold | -0.04 | **ASX**<br><small>ASE Technology</small> | 32.96 USD | +55% | -2.1% | +120% | -5% | 47 | -0.68 | 1.9% → 1.9% | – | momentum +0.30 · quality -0.28 · ⚠️ rich valuation |
| ⚪ Hold | -0.05 | **GFS**<br><small>GlobalFoundries</small> | 38.66 USD | +97% | +6.0% | +2% | -29% | 47 | -0.21 | 0.0% → 0.0% | – | analyst α +0.36 · momentum -0.14 |
| 🔴 Sell | -0.26 | **ASMI**<br><small>ASM.AS</small> | 613.60 EUR | +84% | +2.7% | +32% | -24% | 41 | -0.10 | 0.0% → 0.0% | – | quality -0.06 · trend -0.06 |
| 🔴 Sell | -0.49 | **Disco**<br><small>6146.T</small> | 44,810 JPY | +82% | +2.8% | +0% | -29% | 47 | +0.06 | 0.0% → 0.0% | – | momentum -0.20 · trend -0.12 |
| 🔴 Sell | -0.50 | **ARM**<br><small>Arm Holdings</small> | 161.24 USD | +79% | -0.2% | +33% | -32% | 42 | +0.04 | 0.0% → 0.0% | – | trend -0.16 · analyst α -0.05 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.62 | **TER**<br><small>Teradyne</small> | 228.66 USD | +95% | +5.7% | +21% | -34% | 44 | -0.31 | 0.0% → 0.0% | – | analyst α +0.27 · quality -0.21 |
| 🔴 Sell | -0.63 | **TXN**<br><small>Texas Instruments</small> | 284.66 USD | +14% | -13.8% | +67% | +6% | 50 | +0.24 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.32 |
| 🔴 Sell | -0.66 | **QCOM**<br><small>Qualcomm</small> | 161.06 USD | +21% | -12.5% | -1% | -5% | 46 | +0.70 | 0.0% → 0.0% | – | analyst α -0.55 · quality +0.43 |
| 🔴 Sell | -0.67 | **AVGO**<br><small>Broadcom</small> | 316.41 USD | +68% | -0.7% | -20% | -14% | 46 | +0.26 | 0.0% → 0.0% | – | momentum -0.35 · quality +0.11 |
| 🔴 Sell | -0.70 | **ENTG**<br><small>Entegris</small> | 147.35 USD | +18% | -13.4% | +58% | +5% | 50 | -0.02 | 0.0% → 0.0% | – | analyst α -0.66 · trend +0.25 |
| 🔴🔴 Strong Sell | -0.92 | **CDNS**<br><small>Cadence Design Systems</small> | 311.94 USD | +30% | -10.1% | -0% | -5% | 51 | +0.31 | 0.0% → 0.0% | – | analyst α -0.41 · momentum -0.23 |
| 🔴🔴 Strong Sell | -0.94 | **SNPS**<br><small>Synopsys</small> | 457.32 USD | +25% | -11.5% | +0% | +4% | 57 | +0.14 | 0.0% → 0.0% | – | analyst α -0.48 · trend +0.21 |
| 🔴🔴 Strong Sell | -1.27 | **Shin-Etsu**<br><small>4063.T</small> | 5,751 JPY | +35% | -8.6% | +23% | -10% | 49 | -0.20 | 0.0% → 0.0% | – | analyst α -0.36 · quality -0.11 |
| 🔴🔴 Strong Sell | -1.30 | **AMKR**<br><small>Amkor Technology</small> | 32.03 USD | +139% | +16.2% | -21% | -42% | 42 | -1.00 | 0.0% → 0.0% | – | analyst α +0.66 · quality -0.43 |
| 🔴🔴 Strong Sell | -1.64 | **SMIC**<br><small>0981.HK</small> | 52.00 HKD | +85% | +4.2% | -32% | -19% | 53 | -0.99 | 0.0% → 0.0% | – | momentum -0.53 · quality -0.33 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +3.26"
    Within rebalance band of target 10.0%: no trade. Analyst target 1,520.02 USD vs 739.09 USD (+106%, 46 analysts); de-biased α +7.8% vs CAPM hurdle 14.0%. Downtrend -6% vs 200-day avg; 12-1 mom +197%; RSI 50. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +1.81"
    **ADD 14 sh** → target 6.3% of NAV (sized ∝ score ÷ σ(e), cap 10%). No reliable analyst target: α set to 0. Downtrend -19% vs 200-day avg; 12-1 mom +123%; RSI 50. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "NVDA (NVDA) — 🟢🟢 Strong Buy, score +1.45"
    **BUY (new) 516 sh** → target 8.4% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 327.70 USD vs 132.89 USD (+147%, 59 analysts); de-biased α +18.1% vs CAPM hurdle 13.9%. Downtrend -34% vs 200-day avg; 12-1 mom -3%; RSI 34. Quality z +0.47 (ROE 101%).

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +1.08"
    Within rebalance band of target 5.3%: no trade. Analyst target 638.94 USD vs 325.81 USD (+96%, 36 analysts); de-biased α +6.1% vs CAPM hurdle 11.6%. Downtrend -27% vs 200-day avg; 12-1 mom +39%; RSI 44. Quality z +0.03 (ROE 36%).

??? success "MRVL (MRVL) — 🟢 Buy, score +0.74"
    **TRIM 77 sh** → target 2.8% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 293.88 USD vs 153.94 USD (+91%, 43 analysts); de-biased α +4.1% vs CAPM hurdle 14.1%. Downtrend -20% vs 200-day avg; 12-1 mom +68%; RSI 47. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "LRCX (LRCX) — 🟢 Buy, score +0.58"
    Within rebalance band of target 3.2%: no trade. Analyst target 375.06 USD vs 191.69 USD (+96%, 31 analysts); de-biased α +5.7% vs CAPM hurdle 12.6%. Downtrend -32% vs 200-day avg; 12-1 mom +36%; RSI 42. Quality z +0.02 (ROE 65%).

??? success "AMD (AMD) — 🟢 Buy, score +0.47"
    **BUY (new) 32 sh** → target 1.7% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 619.51 USD vs 437.99 USD (+41%, 50 analysts); de-biased α -8.5% vs CAPM hurdle 14.9%. Downtrend -1% vs 200-day avg; 12-1 mom +130%; RSI 45. Quality z -0.15 (ROE 7%).

??? success "INTC (INTC) — 🟢 Buy, score +0.29"
    **TRIM 147 sh** → target 1.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 116.37 USD vs 57.54 USD (+102%, 43 analysts); de-biased α +7.0% vs CAPM hurdle 14.0%. Downtrend -35% vs 200-day avg; 12-1 mom +47%; RSI 43. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? success "Advantest (6857.T) — 🟢 Buy, score +0.27"
    Within rebalance band of target 1.0%: no trade. Analyst target 42,686 JPY vs 26,640 JPY (+60%, 21 analysts); de-biased α -3.4% vs CAPM hurdle 13.4%. Downtrend -10% vs 200-day avg; 12-1 mom +49%; RSI 44. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? note "Infineon (IFX.DE) — ⚪ Hold, score +0.21"
    Hold zone: keep any existing position, no new money. Analyst target 86.74 EUR vs 46.21 EUR (+88%, 23 analysts); de-biased α +3.4% vs CAPM hurdle 14.1%. Downtrend -20% vs 200-day avg; 12-1 mom +35%; RSI 47. Quality z -0.04 (ROE 6%).

??? note "TSM (TSM) — ⚪ Hold, score +0.20"
    Hold zone: keep any existing position, no new money. Analyst target 552.26 USD vs 341.20 USD (+62%, 20 analysts); de-biased α -2.2% vs CAPM hurdle 10.8%. Downtrend -15% vs 200-day avg; 12-1 mom +30%; RSI 41. Quality z +0.58 (ROE 35%).

??? note "Tokyo Electron (8035.T) — ⚪ Hold, score +0.16"
    Hold zone: not owned, no entry. Analyst target 15,275 JPY vs 8,084 JPY (+89%, 23 analysts); de-biased α +4.2% vs CAPM hurdle 12.8%. Downtrend -22% vs 200-day avg; 12-1 mom +39%; RSI 42. Quality z -0.28 (ROE 29%).

??? note "Samsung (005930.KS) — ⚪ Hold, score +0.08"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -24% vs 200-day avg; 12-1 mom +97%; RSI 42. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? note "ASML (ASML) — ⚪ Hold, score +0.04"
    Hold zone: keep any existing position, no new money. Analyst target 2,096.77 USD vs 1,310.09 USD (+60%, 16 analysts); de-biased α -3.0% vs CAPM hurdle 12.3%. Downtrend -18% vs 200-day avg; 12-1 mom +36%; RSI 40. Quality z +0.42 (ROE 50%).

??? note "KLAC (KLAC) — ⚪ Hold, score +0.04"
    Hold zone: keep any existing position, no new money. Analyst target 233.77 USD vs 143.54 USD (+63%, 26 analysts); de-biased α -2.1% vs CAPM hurdle 11.1%. Downtrend -21% vs 200-day avg; 12-1 mom +24%; RSI 47. Quality z +0.51 (ROE 87%).

??? note "ASX (ASX) — ⚪ Hold, score -0.04"
    Hold zone: keep any existing position, no new money. Analyst target 51.00 USD vs 32.96 USD (+55%, 1 analysts); de-biased α -2.1% vs CAPM hurdle 11.9%. Downtrend -5% vs 200-day avg; 12-1 mom +120%; RSI 47. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? note "GFS (GFS) — ⚪ Hold, score -0.05"
    Hold zone: not owned, no entry. Analyst target 76.00 USD vs 38.66 USD (+97%, 22 analysts); de-biased α +6.0% vs CAPM hurdle 12.4%. Downtrend -29% vs 200-day avg; 12-1 mom +2%; RSI 47. Quality z -0.21 (ROE 8%).

??? failure "ASMI (ASM.AS) — 🔴 Sell, score -0.26"
    Avoid: not owned. Analyst target 1,128.53 EUR vs 613.60 EUR (+84%, 19 analysts); de-biased α +2.7% vs CAPM hurdle 13.2%. Downtrend -24% vs 200-day avg; 12-1 mom +32%; RSI 41. Quality z -0.10 (ROE 19%).

??? failure "Disco (6146.T) — 🔴 Sell, score -0.49"
    Avoid: not owned. Analyst target 81,730 JPY vs 44,810 JPY (+82%, 20 analysts); de-biased α +2.8% vs CAPM hurdle 11.5%. Downtrend -29% vs 200-day avg; 12-1 mom +0%; RSI 47. Quality z +0.06 (ROE 25%).

??? failure "ARM (ARM) — 🔴 Sell, score -0.50"
    Avoid: not owned. Analyst target 288.70 USD vs 161.24 USD (+79%, 40 analysts); de-biased α -0.2% vs CAPM hurdle 19.6%. Downtrend -32% vs 200-day avg; 12-1 mom +33%; RSI 42. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "TER (TER) — 🔴 Sell, score -0.62"
    Avoid: not owned. Analyst target 446.47 USD vs 228.66 USD (+95%, 15 analysts); de-biased α +5.7% vs CAPM hurdle 12.3%. Downtrend -34% vs 200-day avg; 12-1 mom +21%; RSI 44. Quality z -0.31 (ROE 20%).

??? failure "TXN (TXN) — 🔴 Sell, score -0.63"
    Avoid: not owned. Analyst target 324.71 USD vs 284.66 USD (+14%, 31 analysts); de-biased α -13.8% vs CAPM hurdle 10.8%. Uptrend +6% vs 200-day avg; 12-1 mom +67%; RSI 50. Quality z +0.24 (ROE 30%).

??? failure "QCOM (QCOM) — 🔴 Sell, score -0.66"
    Avoid: not owned. Analyst target 194.13 USD vs 161.06 USD (+21%, 30 analysts); de-biased α -12.5% vs CAPM hurdle 11.9%. Downtrend -5% vs 200-day avg; 12-1 mom -1%; RSI 46. Quality z +0.70 (ROE 23%).

??? failure "AVGO (AVGO) — 🔴 Sell, score -0.67"
    Avoid: not owned. Analyst target 531.31 USD vs 316.41 USD (+68%, 47 analysts); de-biased α -0.7% vs CAPM hurdle 11.2%. Downtrend -14% vs 200-day avg; 12-1 mom -20%; RSI 46. Quality z +0.26 (ROE 31%).

??? failure "ENTG (ENTG) — 🔴 Sell, score -0.70"
    Avoid: not owned. Analyst target 173.36 USD vs 147.35 USD (+18%, 11 analysts); de-biased α -13.4% vs CAPM hurdle 11.0%. Uptrend +5% vs 200-day avg; 12-1 mom +58%; RSI 50. Quality z -0.02 (ROE 6%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -0.92"
    Avoid: not owned. Analyst target 405.47 USD vs 311.94 USD (+30%, 26 analysts); de-biased α -10.1% vs CAPM hurdle 10.0%. Downtrend -5% vs 200-day avg; 12-1 mom -0%; RSI 51. Quality z +0.31 (ROE 22%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -0.94"
    Avoid: not owned. Analyst target 569.78 USD vs 457.32 USD (+25%, 26 analysts); de-biased α -11.5% vs CAPM hurdle 10.3%. Uptrend +4% vs 200-day avg; 12-1 mom +0%; RSI 57. Quality z +0.14 (ROE 7%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -1.27"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,751 JPY (+35%, 17 analysts); de-biased α -8.6% vs CAPM hurdle 10.8%. Downtrend -10% vs 200-day avg; 12-1 mom +23%; RSI 49. Quality z -0.20 (ROE 10%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -1.30"
    Avoid: not owned. Analyst target 76.40 USD vs 32.03 USD (+139%, 10 analysts); de-biased α +16.2% vs CAPM hurdle 14.0%. Downtrend -42% vs 200-day avg; 12-1 mom -21%; RSI 42. Quality z -1.00 (ROE 9%).

??? failure "SMIC (0981.HK) — 🔴🔴 Strong Sell, score -1.64"
    Avoid: not owned. Analyst target 95.99 HKD vs 52.00 HKD (+85%, 21 analysts); de-biased α +4.2% vs CAPM hurdle 7.3%. Downtrend -19% vs 200-day avg; 12-1 mom -32%; RSI 53. Quality z -0.99 (ROE 3%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 111 | 739.09 USD | $82,039 | 10.0% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 181,500 KRW | $63,074 | 7.7% | Hold |
| AMAT | Applied Materials | 139 | 325.81 USD | $45,288 | 5.5% | Strong Buy |
| 000660.KS | SK hynix | 41 | 1,235,500 KRW | $38,436 | 4.7% | Strong Buy |
| MRVL | Marvell Technology | 225 | 153.94 USD | $34,637 | 4.2% | Buy |
| TSM | TSMC | 89 | 341.20 USD | $30,367 | 3.7% | Hold |
| KLAC | KLA Corp | 150 | 143.54 USD | $21,531 | 2.6% | Hold |
| LRCX | Lam Research | 112 | 191.69 USD | $21,469 | 2.6% | Buy |
| IFX.DE | Infineon Technologies | 383 | 46.21 EUR | $19,279 | 2.4% | Hold |
| 6857.T | Advantest | 100 | 26,640 JPY | $16,537 | 2.0% | Buy |
| INTC | Intel | 285 | 57.54 USD | $16,399 | 2.0% | Buy |
| ASML | ASML Holding | 12 | 1,310.09 USD | $15,721 | 1.9% | Hold |
| ASX | ASE Technology | 470 | 32.96 USD | $15,491 | 1.9% | Hold |

## Recent paper trades

| Time | Action | Ticker | Qty | Price (local) | Value (USD) |
|---|---|---|---|---|---|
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
| 2026-11-20 20:22 UTC | ADD | TER | 88 | 204.82 | $18,024 |

## How the signals are built

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 60.4%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
