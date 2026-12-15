---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-15 05:10 UTC (Tue Dec 15, 12:10 AM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🔴 closed (Tue 00:10) · Tokyo 🟢 open (Tue 14:10) · Korea 🟢 open (Tue 14:10) · Hong Kong 🟢 open (Tue 13:10) · Xetra 🔴 closed (Tue 06:10) · Euronext Amsterdam 🔴 closed (Tue 06:10)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$790,929** | $375,085 (47%) | $415,844 (53%) | -20.91% | -77.14% | 🔴 Risk-off (-20.3%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $790,929), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| ADD | **LRCX**<br><small>Lam Research</small> | 136 | 174.46 USD | $23,727 | Queued · NYSE/Nasdaq closed | analyst α +0.55 · trend -0.18 |
| ADD | **AMAT**<br><small>Applied Materials</small> | 67 | 297.15 USD | $19,909 | Queued · NYSE/Nasdaq closed | analyst α +0.66 · trend -0.10 |
| ADD | **INTC**<br><small>Intel</small> | 372 | 51.83 USD | $19,279 | Queued · NYSE/Nasdaq closed | analyst α +0.85 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| BUY (new) | **Tokyo Electron**<br><small>8035.T</small> | 300 | 7,723 JPY | $14,317 | Executed (paper) | analyst α +0.31 · quality -0.18 |
| TRIM | **SK hynix**<br><small>000660.KS</small> | 16 | 1,118,000 KRW | $13,352 | Executed (paper) | quality +0.33 · momentum +0.30 · ⚠️ cycle-peak P/E, high σ(e) |
| TRIM | **TSM**<br><small>TSMC</small> | 29 | 323.12 USD | $9,370 | Queued · NYSE/Nasdaq closed | quality +0.28 · analyst α -0.15 |
| BUY (new) | **AMD**<br><small>Advanced Micro Devices</small> | 21 | 408.37 USD | $8,576 | Queued · NYSE/Nasdaq closed | momentum +0.41 · analyst α -0.31 |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +2.64 | **MU**<br><small>Micron Technology</small> | 738.38 USD | +106% | +7.1% | +223% | -7% | 50 | +0.12 | 10.4% → 10.0% | – | momentum +0.53 · analyst α +0.41 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.43 | **AMAT**<br><small>Applied Materials</small> | 297.15 USD | +115% | +10.1% | +43% | -33% | 39 | +0.03 | 5.2% → 7.8% | ADD 67 | analyst α +0.66 · trend -0.10 |
| 🟢🟢 Strong Buy | +1.32 | **SK hynix**<br><small>000660.KS</small> | 1,118,000 KRW | – | +0.0% | +103% | -27% | 43 | +0.62 | 5.1% → 5.0% | TRIM 16 | quality +0.33 · momentum +0.30 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +1.18 | **INTC**<br><small>Intel</small> | 51.83 USD | +125% | +11.8% | +58% | -41% | 38 | -0.62 | 1.9% → 4.3% | ADD 372 | analyst α +0.85 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| 🟢🟢 Strong Buy | +0.92 | **MRVL**<br><small>Marvell Technology</small> | 147.53 USD | +99% | +5.5% | +86% | -24% | 44 | -0.12 | 4.2% → 3.8% | – | analyst α +0.27 · momentum +0.23 · ⚠️ rich valuation |
| 🟢🟢 Strong Buy | +0.92 | **LRCX**<br><small>Lam Research</small> | 174.46 USD | +115% | +9.8% | +41% | -37% | 37 | +0.02 | 2.5% → 5.5% | ADD 136 | analyst α +0.55 · trend -0.18 |
| 🟢 Buy | +0.43 | **Tokyo Electron**<br><small>8035.T</small> | 7,723 JPY | +98% | +5.7% | +52% | -26% | 40 | -0.28 | 1.8% → 2.4% | BUY 300 | analyst α +0.31 · quality -0.18 |
| 🟢 Buy | +0.40 | **Advantest**<br><small>6857.T</small> | 25,550 JPY | +67% | -2.4% | +56% | -13% | 42 | +0.33 | 2.0% → 1.7% | – | analyst α -0.19 · quality +0.16 · ⚠️ rich valuation |
| 🟢 Buy | +0.38 | **Infineon**<br><small>IFX.DE</small> | 45.06 EUR | +92% | +3.9% | +40% | -22% | 44 | -0.04 | 2.3% → 2.4% | – | analyst α +0.19 · quality -0.04 |
| 🟢 Buy | +0.31 | **TSM**<br><small>TSMC</small> | 323.12 USD | +71% | -0.6% | +38% | -19% | 38 | +0.58 | 3.6% → 2.4% | TRIM 29 | quality +0.28 · analyst α -0.15 |
| 🟢 Buy | +0.28 | **AMD**<br><small>Advanced Micro Devices</small> | 408.37 USD | +52% | -6.6% | +153% | -9% | 42 | -0.15 | 0.0% → 1.1% | BUY 21 | momentum +0.41 · analyst α -0.31 |
| ⚪ Hold | +0.14 | **ARM**<br><small>Arm Holdings</small> | 151.86 USD | +90% | +1.8% | +46% | -36% | 39 | +0.04 | 0.0% → 0.0% | – | trend -0.16 · analyst α +0.12 · ⚠️ rich valuation, high σ(e) |
| ⚪ Hold | +0.13 | **GFS**<br><small>GlobalFoundries</small> | 35.74 USD | +113% | +9.3% | +7% | -34% | 41 | -0.21 | 0.0% → 0.0% | – | analyst α +0.48 · momentum -0.17 |
| ⚪ Hold | +0.07 | **Samsung**<br><small>005930.KS</small> | 169,600 KRW | – | +0.0% | +93% | -29% | 37 | -0.26 | 7.3% → 7.3% | – | momentum +0.26 · quality -0.16 · ⚠️ cycle-peak P/E |
| ⚪ Hold | +0.06 | **KLAC**<br><small>KLA Corp</small> | 135.23 USD | +73% | -0.3% | +28% | -25% | 43 | +0.51 | 2.6% → 2.6% | – | quality +0.24 · momentum -0.10 |
| ⚪ Hold | +0.05 | **ASX**<br><small>ASE Technology</small> | 30.00 USD | +70% | -0.5% | +128% | -14% | 42 | -0.68 | 1.8% → 1.8% | – | momentum +0.35 · quality -0.28 · ⚠️ rich valuation |
| ⚪ Hold | -0.06 | **ASML**<br><small>ASML Holding</small> | 1,271.44 USD | +65% | -2.6% | +39% | -20% | 40 | +0.42 | 1.9% → 1.9% | – | analyst α -0.23 · quality +0.18 |
| ⚪ Hold | -0.08 | **Disco**<br><small>6146.T</small> | 43,580 JPY | +88% | +3.4% | +13% | -30% | 45 | +0.06 | 0.0% → 0.0% | – | analyst α +0.15 · momentum -0.14 |
| ⚪ Hold | -0.08 | **ASMI**<br><small>ASM.AS</small> | 622.60 EUR | +81% | +1.2% | +37% | -23% | 43 | -0.10 | 0.0% → 0.0% | – | analyst α +0.08 · quality -0.06 |
| ⚪ Hold | -0.13 | **TER**<br><small>Teradyne</small> | 219.98 USD | +103% | +6.9% | +29% | -36% | 43 | -0.31 | 0.0% → 0.0% | – | analyst α +0.36 · quality -0.21 |
| 🔴 Sell | -0.48 | **QCOM**<br><small>Qualcomm</small> | 148.34 USD | +31% | -10.6% | -2% | -13% | 39 | +0.70 | 0.0% → 0.0% | – | analyst α -0.48 · quality +0.43 |
| 🔴 Sell | -0.53 | **ENTG**<br><small>Entegris</small> | 132.34 USD | +31% | -10.8% | +60% | -6% | 44 | -0.02 | 0.0% → 0.0% | – | analyst α -0.55 · trend +0.18 |
| 🔴 Sell | -0.57 | **AVGO**<br><small>Broadcom</small> | 348.11 USD | +53% | -5.3% | -3% | -5% | 56 | +0.26 | 0.0% → 0.0% | – | momentum -0.30 · analyst α -0.27 |
| 🔴 Sell | -0.72 | **TXN**<br><small>Texas Instruments</small> | 261.83 USD | +24% | -12.1% | +73% | -3% | 42 | +0.24 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.25 |
| 🔴🔴 Strong Sell | -0.80 | **NVDA**<br><small>NVIDIA</small> | 123.55 USD | – | +0.0% | -7% | -38% | 31 | +0.47 | 0.0% → 0.0% | – | momentum -0.35 · trend -0.21 |
| 🔴🔴 Strong Sell | -0.81 | **CDNS**<br><small>Cadence Design Systems</small> | 305.60 USD | +33% | -10.2% | -0% | -7% | 49 | +0.31 | 0.0% → 0.0% | – | analyst α -0.41 · momentum -0.23 |
| 🔴🔴 Strong Sell | -1.06 | **SNPS**<br><small>Synopsys</small> | 453.42 USD | +26% | -12.0% | +0% | +3% | 55 | +0.14 | 0.0% → 0.0% | – | analyst α -0.66 · trend +0.32 |
| 🔴🔴 Strong Sell | -1.24 | **Shin-Etsu**<br><small>4063.T</small> | 5,372 JPY | +45% | -7.0% | +24% | -16% | 38 | -0.20 | 0.0% → 0.0% | – | analyst α -0.36 · momentum -0.12 |
| 🔴🔴 Strong Sell | -1.42 | **SMIC**<br><small>0981.HK</small> | 50.35 HKD | +91% | +5.0% | -34% | -21% | 49 | -0.99 | 0.0% → 0.0% | – | momentum -0.53 · quality -0.33 |
| 🔴🔴 Strong Sell | -2.67 | **AMKR**<br><small>Amkor Technology</small> | 29.67 USD | – | +0.0% | -18% | -46% | 39 | -1.00 | 0.0% → 0.0% | – | quality -0.43 · momentum -0.41 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +2.64"
    Within rebalance band of target 10.0%: no trade. Analyst target 1,520.02 USD vs 738.38 USD (+106%, 46 analysts); de-biased α +7.1% vs CAPM hurdle 14.0%. Downtrend -7% vs 200-day avg; 12-1 mom +223%; RSI 50. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +1.43"
    **ADD 67 sh** → target 7.8% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 638.94 USD vs 297.15 USD (+115%, 36 analysts); de-biased α +10.1% vs CAPM hurdle 11.6%. Downtrend -33% vs 200-day avg; 12-1 mom +43%; RSI 39. Quality z +0.03 (ROE 36%).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +1.32"
    **TRIM 16 sh** → target 5.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). No reliable analyst target: α set to 0. Downtrend -27% vs 200-day avg; 12-1 mom +103%; RSI 43. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "INTC (INTC) — 🟢🟢 Strong Buy, score +1.18"
    **ADD 372 sh** → target 4.3% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 116.37 USD vs 51.83 USD (+125%, 43 analysts); de-biased α +11.8% vs CAPM hurdle 14.0%. Downtrend -41% vs 200-day avg; 12-1 mom +58%; RSI 38. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? success "MRVL (MRVL) — 🟢🟢 Strong Buy, score +0.92"
    Within rebalance band of target 3.8%: no trade. Analyst target 293.88 USD vs 147.53 USD (+99%, 43 analysts); de-biased α +5.5% vs CAPM hurdle 14.1%. Downtrend -24% vs 200-day avg; 12-1 mom +86%; RSI 44. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "LRCX (LRCX) — 🟢🟢 Strong Buy, score +0.92"
    **ADD 136 sh** → target 5.5% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 375.06 USD vs 174.46 USD (+115%, 31 analysts); de-biased α +9.8% vs CAPM hurdle 12.6%. Downtrend -37% vs 200-day avg; 12-1 mom +41%; RSI 37. Quality z +0.02 (ROE 65%).

??? success "Tokyo Electron (8035.T) — 🟢 Buy, score +0.43"
    **BUY (new) 300 sh** → target 2.4% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 15,275 JPY vs 7,723 JPY (+98%, 23 analysts); de-biased α +5.7% vs CAPM hurdle 12.8%. Downtrend -26% vs 200-day avg; 12-1 mom +52%; RSI 40. Quality z -0.28 (ROE 29%).

??? success "Advantest (6857.T) — 🟢 Buy, score +0.40"
    Within rebalance band of target 1.7%: no trade. Analyst target 42,686 JPY vs 25,550 JPY (+67%, 21 analysts); de-biased α -2.4% vs CAPM hurdle 13.4%. Downtrend -13% vs 200-day avg; 12-1 mom +56%; RSI 42. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? success "Infineon (IFX.DE) — 🟢 Buy, score +0.38"
    Within rebalance band of target 2.4%: no trade. Analyst target 86.74 EUR vs 45.06 EUR (+92%, 23 analysts); de-biased α +3.9% vs CAPM hurdle 14.1%. Downtrend -22% vs 200-day avg; 12-1 mom +40%; RSI 44. Quality z -0.04 (ROE 6%).

??? success "TSM (TSM) — 🟢 Buy, score +0.31"
    **TRIM 29 sh** → target 2.4% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 552.26 USD vs 323.12 USD (+71%, 20 analysts); de-biased α -0.6% vs CAPM hurdle 10.8%. Downtrend -19% vs 200-day avg; 12-1 mom +38%; RSI 38. Quality z +0.58 (ROE 35%).

??? success "AMD (AMD) — 🟢 Buy, score +0.28"
    **BUY (new) 21 sh** → target 1.1% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 619.51 USD vs 408.37 USD (+52%, 50 analysts); de-biased α -6.6% vs CAPM hurdle 14.9%. Downtrend -9% vs 200-day avg; 12-1 mom +153%; RSI 42. Quality z -0.15 (ROE 7%).

??? note "ARM (ARM) — ⚪ Hold, score +0.14"
    Hold zone: not owned, no entry. Analyst target 288.70 USD vs 151.86 USD (+90%, 40 analysts); de-biased α +1.8% vs CAPM hurdle 19.6%. Downtrend -36% vs 200-day avg; 12-1 mom +46%; RSI 39. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? note "GFS (GFS) — ⚪ Hold, score +0.13"
    Hold zone: not owned, no entry. Analyst target 76.00 USD vs 35.74 USD (+113%, 22 analysts); de-biased α +9.3% vs CAPM hurdle 12.4%. Downtrend -34% vs 200-day avg; 12-1 mom +7%; RSI 41. Quality z -0.21 (ROE 8%).

??? note "Samsung (005930.KS) — ⚪ Hold, score +0.07"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -29% vs 200-day avg; 12-1 mom +93%; RSI 37. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? note "KLAC (KLAC) — ⚪ Hold, score +0.06"
    Hold zone: keep any existing position, no new money. Analyst target 233.77 USD vs 135.23 USD (+73%, 26 analysts); de-biased α -0.3% vs CAPM hurdle 11.1%. Downtrend -25% vs 200-day avg; 12-1 mom +28%; RSI 43. Quality z +0.51 (ROE 87%).

??? note "ASX (ASX) — ⚪ Hold, score +0.05"
    Hold zone: keep any existing position, no new money. Analyst target 51.00 USD vs 30.00 USD (+70%, 1 analysts); de-biased α -0.5% vs CAPM hurdle 11.9%. Downtrend -14% vs 200-day avg; 12-1 mom +128%; RSI 42. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? note "ASML (ASML) — ⚪ Hold, score -0.06"
    Hold zone: keep any existing position, no new money. Analyst target 2,096.77 USD vs 1,271.44 USD (+65%, 16 analysts); de-biased α -2.6% vs CAPM hurdle 12.3%. Downtrend -20% vs 200-day avg; 12-1 mom +39%; RSI 40. Quality z +0.42 (ROE 50%).

??? note "Disco (6146.T) — ⚪ Hold, score -0.08"
    Hold zone: not owned, no entry. Analyst target 81,730 JPY vs 43,580 JPY (+88%, 20 analysts); de-biased α +3.4% vs CAPM hurdle 11.5%. Downtrend -30% vs 200-day avg; 12-1 mom +13%; RSI 45. Quality z +0.06 (ROE 25%).

??? note "ASMI (ASM.AS) — ⚪ Hold, score -0.08"
    Hold zone: not owned, no entry. Analyst target 1,128.53 EUR vs 622.60 EUR (+81%, 19 analysts); de-biased α +1.2% vs CAPM hurdle 13.2%. Downtrend -23% vs 200-day avg; 12-1 mom +37%; RSI 43. Quality z -0.10 (ROE 19%).

??? note "TER (TER) — ⚪ Hold, score -0.13"
    Hold zone: not owned, no entry. Analyst target 446.47 USD vs 219.98 USD (+103%, 15 analysts); de-biased α +6.9% vs CAPM hurdle 12.3%. Downtrend -36% vs 200-day avg; 12-1 mom +29%; RSI 43. Quality z -0.31 (ROE 20%).

??? failure "QCOM (QCOM) — 🔴 Sell, score -0.48"
    Avoid: not owned. Analyst target 194.13 USD vs 148.34 USD (+31%, 30 analysts); de-biased α -10.6% vs CAPM hurdle 11.9%. Downtrend -13% vs 200-day avg; 12-1 mom -2%; RSI 39. Quality z +0.70 (ROE 23%).

??? failure "ENTG (ENTG) — 🔴 Sell, score -0.53"
    Avoid: not owned. Analyst target 173.36 USD vs 132.34 USD (+31%, 11 analysts); de-biased α -10.8% vs CAPM hurdle 11.0%. Downtrend -6% vs 200-day avg; 12-1 mom +60%; RSI 44. Quality z -0.02 (ROE 6%).

??? failure "AVGO (AVGO) — 🔴 Sell, score -0.57"
    Avoid: not owned. Analyst target 531.31 USD vs 348.11 USD (+53%, 47 analysts); de-biased α -5.3% vs CAPM hurdle 11.2%. Downtrend -5% vs 200-day avg; 12-1 mom -3%; RSI 56. Quality z +0.26 (ROE 31%).

??? failure "TXN (TXN) — 🔴 Sell, score -0.72"
    Avoid: not owned. Analyst target 324.71 USD vs 261.83 USD (+24%, 31 analysts); de-biased α -12.1% vs CAPM hurdle 10.8%. Downtrend -3% vs 200-day avg; 12-1 mom +73%; RSI 42. Quality z +0.24 (ROE 30%).

??? failure "NVDA (NVDA) — 🔴🔴 Strong Sell, score -0.80"
    Avoid: not owned. No reliable analyst target: α set to 0. Downtrend -38% vs 200-day avg; 12-1 mom -7%; RSI 31. Quality z +0.47 (ROE 101%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -0.81"
    Avoid: not owned. Analyst target 405.47 USD vs 305.60 USD (+33%, 26 analysts); de-biased α -10.2% vs CAPM hurdle 10.0%. Downtrend -7% vs 200-day avg; 12-1 mom -0%; RSI 49. Quality z +0.31 (ROE 22%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -1.06"
    Avoid: not owned. Analyst target 569.78 USD vs 453.42 USD (+26%, 26 analysts); de-biased α -12.0% vs CAPM hurdle 10.3%. Uptrend +3% vs 200-day avg; 12-1 mom +0%; RSI 55. Quality z +0.14 (ROE 7%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -1.24"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,372 JPY (+45%, 17 analysts); de-biased α -7.0% vs CAPM hurdle 10.8%. Downtrend -16% vs 200-day avg; 12-1 mom +24%; RSI 38. Quality z -0.20 (ROE 10%).

??? failure "SMIC (0981.HK) — 🔴🔴 Strong Sell, score -1.42"
    Avoid: not owned. Analyst target 95.99 HKD vs 50.35 HKD (+91%, 21 analysts); de-biased α +5.0% vs CAPM hurdle 7.3%. Downtrend -21% vs 200-day avg; 12-1 mom -34%; RSI 49. Quality z -0.99 (ROE 3%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -2.67"
    Avoid: not owned. No reliable analyst target: α set to 0. Downtrend -46% vs 200-day avg; 12-1 mom -18%; RSI 39. Quality z -1.00 (ROE 9%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 111 | 738.38 USD | $81,960 | 10.4% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 169,600 KRW | $57,982 | 7.3% | Hold |
| AMAT | Applied Materials | 139 | 297.15 USD | $41,304 | 5.2% | Strong Buy |
| 000660.KS | SK hynix | 48 | 1,118,000 KRW | $40,057 | 5.1% | Strong Buy |
| MRVL | Marvell Technology | 225 | 147.53 USD | $33,194 | 4.2% | Strong Buy |
| TSM | TSMC | 89 | 323.12 USD | $28,758 | 3.6% | Buy |
| KLAC | KLA Corp | 150 | 135.23 USD | $20,284 | 2.6% | Hold |
| LRCX | Lam Research | 112 | 174.46 USD | $19,540 | 2.5% | Strong Buy |
| IFX.DE | Infineon Technologies | 383 | 45.06 EUR | $18,533 | 2.3% | Buy |
| 6857.T | Advantest | 100 | 25,550 JPY | $15,788 | 2.0% | Buy |
| ASML | ASML Holding | 12 | 1,271.44 USD | $15,257 | 1.9% | Hold |
| INTC | Intel | 285 | 51.83 USD | $14,770 | 1.9% | Strong Buy |
| 8035.T | Tokyo Electron | 300 | 7,723 JPY | $14,317 | 1.8% | Buy |
| ASX | ASE Technology | 470 | 30.00 USD | $14,100 | 1.8% | Hold |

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

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 63.4%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
