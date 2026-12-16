---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-16 21:45 UTC (Wed Dec 16, 04:45 PM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🔴 closed (Wed 16:45) · Tokyo 🔴 closed (Thu 06:45) · Korea 🔴 closed (Thu 06:45) · Hong Kong 🔴 closed (Thu 05:45) · Xetra 🔴 closed (Wed 22:45) · Euronext Amsterdam 🔴 closed (Wed 22:45)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$808,957** | $375,085 (46%) | $433,872 (54%) | -19.10% | -75.83% | 🔴 Risk-off (-15.6%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $808,957), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| ADD | **Infineon**<br><small>IFX.DE</small> | 590 | 45.20 EUR | $28,461 | Queued · Xetra closed | analyst α +0.31 · momentum +0.10 |
| TRIM | **MRVL**<br><small>Marvell Technology</small> | 90 | 159.11 USD | $14,320 | Queued · NYSE/Nasdaq closed | momentum +0.23 · analyst α +0.08 · ⚠️ rich valuation |
| ADD | **LRCX**<br><small>Lam Research</small> | 72 | 184.85 USD | $13,309 | Queued · NYSE/Nasdaq closed | analyst α +0.48 · trend -0.18 |
| ADD | **AMAT**<br><small>Applied Materials</small> | 37 | 304.75 USD | $11,276 | Queued · NYSE/Nasdaq closed | analyst α +0.55 · trend -0.16 |
| ADD | **TSM**<br><small>TSMC</small> | 32 | 333.39 USD | $10,668 | Queued · NYSE/Nasdaq closed | quality +0.28 · analyst α -0.08 |
| ADD | **INTC**<br><small>Intel</small> | 159 | 53.53 USD | $8,510 | Queued · NYSE/Nasdaq closed | analyst α +0.66 · trend -0.25 · ⚠️ rich valuation, high σ(e) |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +2.87 | **MU**<br><small>Micron Technology</small> | 800.76 USD | +90% | +4.2% | +203% | +0% | 56 | +0.12 | 11.0% → 9.8% | – | momentum +0.53 · analyst α +0.23 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.76 | **SK hynix**<br><small>000660.KS</small> | 1,175,000 KRW | – | +0.0% | +111% | -23% | 47 | +0.62 | 5.1% → 5.8% | – | quality +0.33 · momentum +0.30 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +1.41 | **AMAT**<br><small>Applied Materials</small> | 304.75 USD | +110% | +9.8% | +35% | -31% | 42 | +0.03 | 5.2% → 6.6% | ADD 37 | analyst α +0.55 · trend -0.16 |
| 🟢🟢 Strong Buy | +1.06 | **Infineon**<br><small>IFX.DE</small> | 45.20 EUR | +92% | +4.8% | +40% | -22% | 45 | -0.04 | 2.3% → 5.8% | ADD 590 | analyst α +0.31 · momentum +0.10 |
| 🟢🟢 Strong Buy | +0.93 | **INTC**<br><small>Intel</small> | 53.53 USD | +117% | +11.1% | +48% | -39% | 41 | -0.62 | 1.9% → 2.9% | ADD 159 | analyst α +0.66 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| 🟢🟢 Strong Buy | +0.82 | **LRCX**<br><small>Lam Research</small> | 184.85 USD | +103% | +7.9% | +29% | -34% | 43 | +0.02 | 2.6% → 4.2% | ADD 72 | analyst α +0.48 · trend -0.18 |
| 🟢🟢 Strong Buy | +0.75 | **TSM**<br><small>TSMC</small> | 333.39 USD | +66% | -0.9% | +31% | -17% | 43 | +0.58 | 3.7% → 5.0% | ADD 32 | quality +0.28 · analyst α -0.08 |
| 🟢 Buy | +0.74 | **MRVL**<br><small>Marvell Technology</small> | 159.11 USD | +85% | +2.9% | +73% | -18% | 51 | -0.12 | 4.4% → 2.6% | TRIM 90 | momentum +0.23 · analyst α +0.08 · ⚠️ rich valuation |
| 🟢 Buy | +0.36 | **Tokyo Electron**<br><small>8035.T</small> | 8,122 JPY | +88% | +4.3% | +34% | -22% | 44 | -0.28 | 1.9% → 1.7% | – | analyst α +0.27 · quality -0.18 |
| 🟢 Buy | +0.31 | **ASX**<br><small>ASE Technology</small> | 31.10 USD | +64% | -0.8% | +113% | -11% | 45 | -0.68 | 1.8% → 1.6% | – | momentum +0.35 · quality -0.28 · ⚠️ rich valuation |
| ⚪ Hold | +0.24 | **AMD**<br><small>Advanced Micro Devices</small> | 453.90 USD | +36% | -9.4% | +143% | +1% | 50 | -0.15 | 0.0% → 0.0% | – | analyst α -0.41 · momentum +0.41 |
| ⚪ Hold | +0.14 | **Samsung**<br><small>005930.KS</small> | 173,100 KRW | – | +0.0% | +84% | -28% | 39 | -0.26 | 7.2% → 7.2% | – | momentum +0.26 · quality -0.16 · ⚠️ cycle-peak P/E |
| ⚪ Hold | +0.06 | **Advantest**<br><small>6857.T</small> | 25,855 JPY | +65% | -1.8% | +25% | -12% | 43 | +0.33 | 2.0% → 2.0% | – | quality +0.16 · analyst α -0.15 · ⚠️ rich valuation |
| ⚪ Hold | +0.02 | **ASML**<br><small>ASML Holding</small> | 1,329.58 USD | +58% | -3.3% | +30% | -16% | 46 | +0.42 | 2.0% → 2.0% | – | analyst α -0.23 · quality +0.18 |
| ⚪ Hold | +0.02 | **ASMI**<br><small>ASM.AS</small> | 604.20 EUR | +87% | +3.7% | +29% | -25% | 40 | -0.10 | 0.0% → 0.0% | – | analyst α +0.15 · quality -0.06 |
| ⚪ Hold | +0.00 | **GFS**<br><small>GlobalFoundries</small> | 37.58 USD | +102% | +7.7% | +6% | -30% | 47 | -0.21 | 0.0% → 0.0% | – | analyst α +0.41 · momentum -0.14 |
| ⚪ Hold | -0.09 | **KLAC**<br><small>KLA Corp</small> | 140.87 USD | +66% | -1.0% | +18% | -22% | 48 | +0.51 | 2.6% → 2.6% | – | quality +0.24 · momentum -0.12 |
| 🔴 Sell | -0.39 | **ARM**<br><small>Arm Holdings</small> | 170.73 USD | +69% | -2.4% | +41% | -28% | 49 | +0.04 | 0.0% → 0.0% | – | analyst α -0.19 · momentum +0.12 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.40 | **Disco**<br><small>6146.T</small> | 44,760 JPY | +83% | +3.2% | -1% | -28% | 48 | +0.06 | 0.0% → 0.0% | – | momentum -0.20 · analyst α +0.12 |
| 🔴 Sell | -0.47 | **TXN**<br><small>Texas Instruments</small> | 273.06 USD | +19% | -12.3% | +69% | +1% | 47 | +0.24 | 0.0% → 0.0% | – | analyst α -0.66 · trend +0.21 |
| 🔴 Sell | -0.55 | **AVGO**<br><small>Broadcom</small> | 359.73 USD | +48% | -5.5% | -1% | -2% | 60 | +0.26 | 0.0% → 0.0% | – | analyst α -0.27 · momentum -0.17 |
| 🔴 Sell | -0.68 | **TER**<br><small>Teradyne</small> | 237.52 USD | +88% | +4.2% | +19% | -30% | 49 | -0.31 | 0.0% → 0.0% | – | quality -0.21 · analyst α +0.19 |
| 🔴🔴 Strong Sell | -0.90 | **AMKR**<br><small>Amkor Technology</small> | 30.98 USD | +147% | +18.5% | -22% | -43% | 43 | -1.00 | 0.0% → 0.0% | – | analyst α +0.85 · quality -0.43 |
| 🔴🔴 Strong Sell | -0.95 | **QCOM**<br><small>Qualcomm</small> | 157.05 USD | +24% | -11.4% | -5% | -8% | 47 | +0.70 | 0.0% → 0.0% | – | analyst α -0.55 · quality +0.43 |
| 🔴🔴 Strong Sell | -0.97 | **NVDA**<br><small>NVIDIA</small> | 123.06 USD | – | +0.0% | -11% | -38% | 33 | +0.47 | 0.0% → 0.0% | – | momentum -0.35 · trend -0.21 |
| 🔴🔴 Strong Sell | -0.98 | **CDNS**<br><small>Cadence Design Systems</small> | 307.20 USD | +32% | -9.3% | -3% | -7% | 50 | +0.31 | 0.0% → 0.0% | – | analyst α -0.36 · momentum -0.23 |
| 🔴🔴 Strong Sell | -1.14 | **ENTG**<br><small>Entegris</small> | 151.07 USD | +15% | -13.8% | +56% | +7% | 53 | -0.02 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.32 |
| 🔴🔴 Strong Sell | -1.21 | **SNPS**<br><small>Synopsys</small> | 450.67 USD | +26% | -10.7% | -3% | +2% | 54 | +0.14 | 0.0% → 0.0% | – | analyst α -0.48 · momentum -0.26 |
| 🔴🔴 Strong Sell | -1.31 | **Shin-Etsu**<br><small>4063.T</small> | 5,336 JPY | +45% | -5.7% | +20% | -16% | 37 | -0.20 | 0.0% → 0.0% | – | analyst α -0.31 · quality -0.11 |
| 🔴🔴 Strong Sell | -1.45 | **SMIC**<br><small>0981.HK</small> | 49.98 HKD | +92% | +6.4% | -31% | -22% | 48 | -0.99 | 0.0% → 0.0% | – | momentum -0.53 · analyst α +0.36 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +2.87"
    Within rebalance band of target 9.8%: no trade. Analyst target 1,520.02 USD vs 800.76 USD (+90%, 46 analysts); de-biased α +4.2% vs CAPM hurdle 14.0%. Uptrend +0% vs 200-day avg; 12-1 mom +203%; RSI 56. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +1.76"
    Within rebalance band of target 5.8%: no trade. No reliable analyst target: α set to 0. Downtrend -23% vs 200-day avg; 12-1 mom +111%; RSI 47. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +1.41"
    **ADD 37 sh** → target 6.6% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 638.94 USD vs 304.75 USD (+110%, 36 analysts); de-biased α +9.8% vs CAPM hurdle 11.6%. Downtrend -31% vs 200-day avg; 12-1 mom +35%; RSI 42. Quality z +0.03 (ROE 36%).

??? success "Infineon (IFX.DE) — 🟢🟢 Strong Buy, score +1.06"
    **ADD 590 sh** → target 5.8% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 86.74 EUR vs 45.20 EUR (+92%, 23 analysts); de-biased α +4.8% vs CAPM hurdle 14.1%. Downtrend -22% vs 200-day avg; 12-1 mom +40%; RSI 45. Quality z -0.04 (ROE 6%).

??? success "INTC (INTC) — 🟢🟢 Strong Buy, score +0.93"
    **ADD 159 sh** → target 2.9% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 116.37 USD vs 53.53 USD (+117%, 43 analysts); de-biased α +11.1% vs CAPM hurdle 14.0%. Downtrend -39% vs 200-day avg; 12-1 mom +48%; RSI 41. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? success "LRCX (LRCX) — 🟢🟢 Strong Buy, score +0.82"
    **ADD 72 sh** → target 4.2% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 375.06 USD vs 184.85 USD (+103%, 31 analysts); de-biased α +7.9% vs CAPM hurdle 12.6%. Downtrend -34% vs 200-day avg; 12-1 mom +29%; RSI 43. Quality z +0.02 (ROE 65%).

??? success "TSM (TSM) — 🟢🟢 Strong Buy, score +0.75"
    **ADD 32 sh** → target 5.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 552.26 USD vs 333.39 USD (+66%, 20 analysts); de-biased α -0.9% vs CAPM hurdle 10.8%. Downtrend -17% vs 200-day avg; 12-1 mom +31%; RSI 43. Quality z +0.58 (ROE 35%).

??? success "MRVL (MRVL) — 🟢 Buy, score +0.74"
    **TRIM 90 sh** → target 2.6% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 293.88 USD vs 159.11 USD (+85%, 43 analysts); de-biased α +2.9% vs CAPM hurdle 14.1%. Downtrend -18% vs 200-day avg; 12-1 mom +73%; RSI 51. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "Tokyo Electron (8035.T) — 🟢 Buy, score +0.36"
    Within rebalance band of target 1.7%: no trade. Analyst target 15,275 JPY vs 8,122 JPY (+88%, 23 analysts); de-biased α +4.3% vs CAPM hurdle 12.8%. Downtrend -22% vs 200-day avg; 12-1 mom +34%; RSI 44. Quality z -0.28 (ROE 29%).

??? success "ASX (ASX) — 🟢 Buy, score +0.31"
    Within rebalance band of target 1.6%: no trade. Analyst target 51.00 USD vs 31.10 USD (+64%, 1 analysts); de-biased α -0.8% vs CAPM hurdle 11.9%. Downtrend -11% vs 200-day avg; 12-1 mom +113%; RSI 45. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? note "AMD (AMD) — ⚪ Hold, score +0.24"
    Hold zone: not owned, no entry. Analyst target 619.51 USD vs 453.90 USD (+36%, 50 analysts); de-biased α -9.4% vs CAPM hurdle 14.9%. Uptrend +1% vs 200-day avg; 12-1 mom +143%; RSI 50. Quality z -0.15 (ROE 7%).

??? note "Samsung (005930.KS) — ⚪ Hold, score +0.14"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -28% vs 200-day avg; 12-1 mom +84%; RSI 39. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? note "Advantest (6857.T) — ⚪ Hold, score +0.06"
    Hold zone: keep any existing position, no new money. Analyst target 42,686 JPY vs 25,855 JPY (+65%, 21 analysts); de-biased α -1.8% vs CAPM hurdle 13.4%. Downtrend -12% vs 200-day avg; 12-1 mom +25%; RSI 43. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? note "ASML (ASML) — ⚪ Hold, score +0.02"
    Hold zone: keep any existing position, no new money. Analyst target 2,096.77 USD vs 1,329.58 USD (+58%, 16 analysts); de-biased α -3.3% vs CAPM hurdle 12.3%. Downtrend -16% vs 200-day avg; 12-1 mom +30%; RSI 46. Quality z +0.42 (ROE 50%).

??? note "ASMI (ASM.AS) — ⚪ Hold, score +0.02"
    Hold zone: not owned, no entry. Analyst target 1,128.53 EUR vs 604.20 EUR (+87%, 19 analysts); de-biased α +3.7% vs CAPM hurdle 13.2%. Downtrend -25% vs 200-day avg; 12-1 mom +29%; RSI 40. Quality z -0.10 (ROE 19%).

??? note "GFS (GFS) — ⚪ Hold, score +0.00"
    Hold zone: not owned, no entry. Analyst target 76.00 USD vs 37.58 USD (+102%, 22 analysts); de-biased α +7.7% vs CAPM hurdle 12.4%. Downtrend -30% vs 200-day avg; 12-1 mom +6%; RSI 47. Quality z -0.21 (ROE 8%).

??? note "KLAC (KLAC) — ⚪ Hold, score -0.09"
    Hold zone: keep any existing position, no new money. Analyst target 233.77 USD vs 140.87 USD (+66%, 26 analysts); de-biased α -1.0% vs CAPM hurdle 11.1%. Downtrend -22% vs 200-day avg; 12-1 mom +18%; RSI 48. Quality z +0.51 (ROE 87%).

??? failure "ARM (ARM) — 🔴 Sell, score -0.39"
    Avoid: not owned. Analyst target 288.70 USD vs 170.73 USD (+69%, 40 analysts); de-biased α -2.4% vs CAPM hurdle 19.6%. Downtrend -28% vs 200-day avg; 12-1 mom +41%; RSI 49. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "Disco (6146.T) — 🔴 Sell, score -0.40"
    Avoid: not owned. Analyst target 81,730 JPY vs 44,760 JPY (+83%, 20 analysts); de-biased α +3.2% vs CAPM hurdle 11.5%. Downtrend -28% vs 200-day avg; 12-1 mom -1%; RSI 48. Quality z +0.06 (ROE 25%).

??? failure "TXN (TXN) — 🔴 Sell, score -0.47"
    Avoid: not owned. Analyst target 324.71 USD vs 273.06 USD (+19%, 31 analysts); de-biased α -12.3% vs CAPM hurdle 10.8%. Uptrend +1% vs 200-day avg; 12-1 mom +69%; RSI 47. Quality z +0.24 (ROE 30%).

??? failure "AVGO (AVGO) — 🔴 Sell, score -0.55"
    Avoid: not owned. Analyst target 531.31 USD vs 359.73 USD (+48%, 47 analysts); de-biased α -5.5% vs CAPM hurdle 11.2%. Downtrend -2% vs 200-day avg; 12-1 mom -1%; RSI 60. Quality z +0.26 (ROE 31%).

??? failure "TER (TER) — 🔴 Sell, score -0.68"
    Avoid: not owned. Analyst target 446.47 USD vs 237.52 USD (+88%, 15 analysts); de-biased α +4.2% vs CAPM hurdle 12.3%. Downtrend -30% vs 200-day avg; 12-1 mom +19%; RSI 49. Quality z -0.31 (ROE 20%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -0.90"
    Avoid: not owned. Analyst target 76.40 USD vs 30.98 USD (+147%, 10 analysts); de-biased α +18.5% vs CAPM hurdle 14.0%. Downtrend -43% vs 200-day avg; 12-1 mom -22%; RSI 43. Quality z -1.00 (ROE 9%).

??? failure "QCOM (QCOM) — 🔴🔴 Strong Sell, score -0.95"
    Avoid: not owned. Analyst target 194.13 USD vs 157.05 USD (+24%, 30 analysts); de-biased α -11.4% vs CAPM hurdle 11.9%. Downtrend -8% vs 200-day avg; 12-1 mom -5%; RSI 47. Quality z +0.70 (ROE 23%).

??? failure "NVDA (NVDA) — 🔴🔴 Strong Sell, score -0.97"
    Avoid: not owned. No reliable analyst target: α set to 0. Downtrend -38% vs 200-day avg; 12-1 mom -11%; RSI 33. Quality z +0.47 (ROE 101%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -0.98"
    Avoid: not owned. Analyst target 405.47 USD vs 307.20 USD (+32%, 26 analysts); de-biased α -9.3% vs CAPM hurdle 10.0%. Downtrend -7% vs 200-day avg; 12-1 mom -3%; RSI 50. Quality z +0.31 (ROE 22%).

??? failure "ENTG (ENTG) — 🔴🔴 Strong Sell, score -1.14"
    Avoid: not owned. Analyst target 173.36 USD vs 151.07 USD (+15%, 11 analysts); de-biased α -13.8% vs CAPM hurdle 11.0%. Uptrend +7% vs 200-day avg; 12-1 mom +56%; RSI 53. Quality z -0.02 (ROE 6%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -1.21"
    Avoid: not owned. Analyst target 569.78 USD vs 450.67 USD (+26%, 26 analysts); de-biased α -10.7% vs CAPM hurdle 10.3%. Uptrend +2% vs 200-day avg; 12-1 mom -3%; RSI 54. Quality z +0.14 (ROE 7%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -1.31"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,336 JPY (+45%, 17 analysts); de-biased α -5.7% vs CAPM hurdle 10.8%. Downtrend -16% vs 200-day avg; 12-1 mom +20%; RSI 37. Quality z -0.20 (ROE 10%).

??? failure "SMIC (0981.HK) — 🔴🔴 Strong Sell, score -1.45"
    Avoid: not owned. Analyst target 95.99 HKD vs 49.98 HKD (+92%, 21 analysts); de-biased α +6.4% vs CAPM hurdle 7.3%. Downtrend -22% vs 200-day avg; 12-1 mom -31%; RSI 48. Quality z -0.99 (ROE 3%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 111 | 800.76 USD | $88,884 | 11.0% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 173,100 KRW | $58,466 | 7.2% | Hold |
| AMAT | Applied Materials | 139 | 304.75 USD | $42,360 | 5.2% | Strong Buy |
| 000660.KS | SK hynix | 48 | 1,175,000 KRW | $41,593 | 5.1% | Strong Buy |
| MRVL | Marvell Technology | 225 | 159.11 USD | $35,800 | 4.4% | Buy |
| TSM | TSMC | 89 | 333.39 USD | $29,672 | 3.7% | Strong Buy |
| KLAC | KLA Corp | 150 | 140.87 USD | $21,130 | 2.6% | Hold |
| LRCX | Lam Research | 112 | 184.85 USD | $20,703 | 2.6% | Strong Buy |
| IFX.DE | Infineon Technologies | 383 | 45.20 EUR | $18,476 | 2.3% | Strong Buy |
| ASML | ASML Holding | 12 | 1,329.58 USD | $15,955 | 2.0% | Hold |
| 6857.T | Advantest | 100 | 25,855 JPY | $15,940 | 2.0% | Hold |
| INTC | Intel | 285 | 53.53 USD | $15,255 | 1.9% | Strong Buy |
| 8035.T | Tokyo Electron | 300 | 8,122 JPY | $15,022 | 1.9% | Buy |
| ASX | ASE Technology | 470 | 31.10 USD | $14,617 | 1.8% | Buy |

## Recent paper trades

| Time | Action | Ticker | Qty | Price (local) | Value (USD) |
|---|---|---|---|---|---|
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

## How the signals are built

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 59.1%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
