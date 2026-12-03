---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-03 16:35 UTC (Thu Dec 03, 11:35 AM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🟢 open (Thu 11:35) · Tokyo 🔴 closed (Fri 01:35) · Korea 🔴 closed (Fri 01:35) · Hong Kong 🔴 closed (Fri 00:35) · Xetra 🔴 closed (Thu 17:35) · Euronext Amsterdam 🔴 closed (Thu 17:35)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$849,083** | $394,614 (46%) | $454,469 (54%) | -15.09% | -73.95% | 🔴 Risk-off (-8.9%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $849,083), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| ADD | **SK hynix**<br><small>000660.KS</small> | 43 | 1,328,000 KRW | $43,250 | Queued · Korea closed | analyst α +0.66 · momentum +0.41 · ⚠️ cycle-peak P/E, high σ(e) |
| TRIM | **MRVL**<br><small>Marvell Technology</small> | 71 | 162.73 USD | $11,554 | Executed (paper) | momentum +0.17 · analyst α +0.15 · ⚠️ rich valuation |
| TRIM | **ASX**<br><small>ASE Technology</small> | 194 | 36.01 USD | $6,985 | Executed (paper) | momentum +0.35 · quality -0.28 · ⚠️ rich valuation |
| ADD | **AMAT**<br><small>Applied Materials</small> | 19 | 347.93 USD | $6,611 | Executed (paper) | analyst α +0.31 · trend -0.09 |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +2.99 | **SK hynix**<br><small>000660.KS</small> | 1,328,000 KRW | +137% | +17.4% | +169% | -12% | 57 | +0.62 | 4.9% → 10.0% | ADD 43 | analyst α +0.66 · momentum +0.41 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +2.41 | **MU**<br><small>Micron Technology</small> | 770.92 USD | +97% | +7.6% | +257% | -2% | 52 | +0.12 | 10.1% → 9.2% | – | momentum +0.53 · analyst α +0.41 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +2.03 | **Samsung**<br><small>005930.KS</small> | 199,200 KRW | +140% | +19.1% | +136% | -17% | 50 | -0.26 | 8.1% → 10.0% | – | analyst α +0.85 · momentum +0.30 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +0.81 | **NVDA**<br><small>NVIDIA</small> | 150.01 USD | +118% | +13.0% | +14% | -26% | 39 | +0.47 | 4.5% → 5.0% | – | analyst α +0.55 · trend -0.21 |
| 🟢 Buy | +0.61 | **AMAT**<br><small>Applied Materials</small> | 347.93 USD | +84% | +4.9% | +44% | -22% | 47 | +0.03 | 3.2% → 3.2% | ADD 19 | analyst α +0.31 · trend -0.09 |
| 🟢 Buy | +0.50 | **Advantest**<br><small>6857.T</small> | 29,885 JPY | +43% | -5.8% | +86% | +1% | 52 | +0.33 | 2.2% → 2.1% | – | analyst α -0.27 · momentum +0.20 · ⚠️ rich valuation |
| 🟢 Buy | +0.48 | **MRVL**<br><small>Marvell Technology</small> | 162.73 USD | +81% | +3.5% | +85% | -15% | 49 | -0.12 | 1.9% → 1.9% | TRIM 71 | momentum +0.17 · analyst α +0.15 · ⚠️ rich valuation |
| 🟢 Buy | +0.35 | **ASX**<br><small>ASE Technology</small> | 36.01 USD | +42% | -2.8% | +158% | +4% | 52 | -0.68 | 2.0% → 2.0% | TRIM 194 | momentum +0.35 · quality -0.28 · ⚠️ rich valuation |
| ⚪ Hold | +0.20 | **TSM**<br><small>TSMC</small> | 378.93 USD | +46% | -4.3% | +40% | -6% | 50 | +0.58 | 5.7% → 5.7% | – | quality +0.28 · analyst α -0.23 |
| ⚪ Hold | +0.14 | **ASML**<br><small>ASML Holding</small> | 1,366.72 USD | +53% | -2.8% | +41% | -14% | 44 | +0.42 | 1.9% → 1.9% | – | quality +0.18 · analyst α -0.12 |
| ⚪ Hold | +0.11 | **Infineon**<br><small>IFX.DE</small> | 47.55 EUR | +82% | +4.0% | +39% | -18% | 49 | -0.04 | 2.9% → 2.9% | – | analyst α +0.19 · momentum -0.05 |
| ⚪ Hold | +0.06 | **LRCX**<br><small>Lam Research</small> | 212.89 USD | +76% | +2.8% | +47% | -24% | 48 | +0.02 | 3.4% → 3.4% | – | trend -0.16 · analyst α +0.12 |
| ⚪ Hold | -0.01 | **KLAC**<br><small>KLA Corp</small> | 155.87 USD | +50% | -3.4% | +32% | -14% | 53 | +0.51 | 2.8% → 2.8% | – | quality +0.24 · analyst α -0.15 |
| ⚪ Hold | -0.10 | **Tokyo Electron**<br><small>8035.T</small> | 9,219 JPY | +66% | +0.3% | +62% | -11% | 52 | -0.28 | 0.0% → 0.0% | – | quality -0.18 · momentum +0.12 |
| ⚪ Hold | -0.14 | **AMD**<br><small>Advanced Micro Devices</small> | 489.96 USD | +26% | -10.3% | +125% | +12% | 51 | -0.15 | 0.0% → 0.0% | – | analyst α -0.48 · momentum +0.26 |
| 🔴 Sell | -0.36 | **ARM**<br><small>Arm Holdings</small> | 182.92 USD | +58% | -3.6% | +48% | -23% | 47 | +0.04 | 0.0% → 0.0% | – | analyst α -0.19 · trend -0.10 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.39 | **GFS**<br><small>GlobalFoundries</small> | 41.67 USD | +82% | +4.4% | +16% | -24% | 53 | -0.21 | 0.0% → 0.0% | – | analyst α +0.23 · momentum -0.14 |
| 🔴 Sell | -0.42 | **ASMI**<br><small>ASM.AS</small> | 661.20 EUR | +71% | +1.3% | +24% | -18% | 47 | -0.10 | 0.0% → 0.0% | – | momentum -0.12 · trend -0.07 |
| 🔴 Sell | -0.45 | **TXN**<br><small>Texas Instruments</small> | 294.76 USD | +10% | -12.9% | +82% | +11% | 53 | +0.24 | 0.0% → 0.0% | – | analyst α -0.66 · trend +0.21 |
| 🔴 Sell | -0.52 | **INTC**<br><small>Intel</small> | 63.11 USD | +84% | +4.4% | +39% | -28% | 47 | -0.62 | 0.0% → 0.0% | – | analyst α +0.27 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.54 | **Disco**<br><small>6146.T</small> | 48,940 JPY | +67% | +0.9% | +11% | -23% | 55 | +0.06 | 0.0% → 0.0% | – | momentum -0.20 · trend -0.12 |
| 🔴 Sell | -0.57 | **TER**<br><small>Teradyne</small> | 257.81 USD | +73% | +2.1% | +42% | -25% | 50 | -0.31 | 0.0% → 0.0% | – | quality -0.21 · trend -0.18 |
| 🔴 Sell | -0.64 | **AVGO**<br><small>Broadcom</small> | 344.03 USD | +54% | -2.2% | -12% | -6% | 54 | +0.26 | 0.0% → 0.0% | – | momentum -0.41 · quality +0.11 |
| 🔴 Sell | -0.65 | **QCOM**<br><small>Qualcomm</small> | 167.29 USD | +16% | -11.7% | -2% | -2% | 48 | +0.70 | 0.0% → 0.0% | – | analyst α -0.55 · quality +0.43 |
| 🔴 Sell | -0.70 | **ENTG**<br><small>Entegris</small> | 167.35 USD | +4% | -15.0% | +92% | +19% | 61 | -0.02 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.32 |
| 🔴🔴 Strong Sell | -0.76 | **SNPS**<br><small>Synopsys</small> | 429.55 USD | +33% | -7.6% | +3% | -2% | 47 | +0.14 | 0.0% → 0.0% | – | analyst α -0.31 · momentum -0.23 |
| 🔴🔴 Strong Sell | -0.87 | **CDNS**<br><small>Cadence Design Systems</small> | 310.34 USD | +31% | -8.0% | +2% | -6% | 49 | +0.31 | 0.0% → 0.0% | – | analyst α -0.36 · momentum -0.26 |
| 🔴🔴 Strong Sell | -1.09 | **Shin-Etsu**<br><small>4063.T</small> | 6,156 JPY | +26% | -8.9% | +34% | -3% | 64 | -0.20 | 0.0% → 0.0% | – | analyst α -0.41 · quality -0.11 |
| 🔴🔴 Strong Sell | -1.18 | **SMIC**<br><small>0981.HK</small> | 53.25 HKD | +80% | +5.1% | -32% | -18% | 56 | -0.99 | 0.0% → 0.0% | – | momentum -0.53 · analyst α +0.36 |
| 🔴🔴 Strong Sell | -1.29 | **AMKR**<br><small>Amkor Technology</small> | 36.40 USD | +110% | +10.9% | -7% | -34% | 50 | -1.00 | 0.0% → 0.0% | – | analyst α +0.48 · quality -0.43 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +2.99"
    **ADD 43 sh** → target 10.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 3,141,025 KRW vs 1,328,000 KRW (+137%, 38 analysts); de-biased α +17.4% vs CAPM hurdle 14.3%. Downtrend -12% vs 200-day avg; 12-1 mom +169%; RSI 57. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +2.41"
    Within rebalance band of target 9.2%: no trade. Analyst target 1,520.02 USD vs 770.92 USD (+97%, 46 analysts); de-biased α +7.6% vs CAPM hurdle 14.0%. Downtrend -2% vs 200-day avg; 12-1 mom +257%; RSI 52. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "Samsung (005930.KS) — 🟢🟢 Strong Buy, score +2.03"
    Within rebalance band of target 10.0%: no trade. Analyst target 477,517 KRW vs 199,200 KRW (+140%, 36 analysts); de-biased α +19.1% vs CAPM hurdle 11.3%. Downtrend -17% vs 200-day avg; 12-1 mom +136%; RSI 50. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? success "NVDA (NVDA) — 🟢🟢 Strong Buy, score +0.81"
    Within rebalance band of target 5.0%: no trade. Analyst target 327.70 USD vs 150.01 USD (+118%, 59 analysts); de-biased α +13.0% vs CAPM hurdle 13.9%. Downtrend -26% vs 200-day avg; 12-1 mom +14%; RSI 39. Quality z +0.47 (ROE 101%).

??? success "AMAT (AMAT) — 🟢 Buy, score +0.61"
    **ADD 19 sh** → target 3.2% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 638.94 USD vs 347.93 USD (+84%, 36 analysts); de-biased α +4.9% vs CAPM hurdle 11.6%. Downtrend -22% vs 200-day avg; 12-1 mom +44%; RSI 47. Quality z +0.03 (ROE 36%).

??? success "Advantest (6857.T) — 🟢 Buy, score +0.50"
    Within rebalance band of target 2.1%: no trade. Analyst target 42,686 JPY vs 29,885 JPY (+43%, 21 analysts); de-biased α -5.8% vs CAPM hurdle 13.4%. Uptrend +1% vs 200-day avg; 12-1 mom +86%; RSI 52. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? success "MRVL (MRVL) — 🟢 Buy, score +0.48"
    **TRIM 71 sh** → target 1.9% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 293.88 USD vs 162.73 USD (+81%, 43 analysts); de-biased α +3.5% vs CAPM hurdle 14.1%. Downtrend -15% vs 200-day avg; 12-1 mom +85%; RSI 49. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "ASX (ASX) — 🟢 Buy, score +0.35"
    **TRIM 194 sh** → target 2.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 51.00 USD vs 36.01 USD (+42%, 1 analysts); de-biased α -2.8% vs CAPM hurdle 11.9%. Uptrend +4% vs 200-day avg; 12-1 mom +158%; RSI 52. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? note "TSM (TSM) — ⚪ Hold, score +0.20"
    Hold zone: keep any existing position, no new money. Analyst target 552.26 USD vs 378.93 USD (+46%, 20 analysts); de-biased α -4.3% vs CAPM hurdle 10.8%. Downtrend -6% vs 200-day avg; 12-1 mom +40%; RSI 50. Quality z +0.58 (ROE 35%).

??? note "ASML (ASML) — ⚪ Hold, score +0.14"
    Hold zone: keep any existing position, no new money. Analyst target 2,096.77 USD vs 1,366.72 USD (+53%, 16 analysts); de-biased α -2.8% vs CAPM hurdle 12.3%. Downtrend -14% vs 200-day avg; 12-1 mom +41%; RSI 44. Quality z +0.42 (ROE 50%).

??? note "Infineon (IFX.DE) — ⚪ Hold, score +0.11"
    Hold zone: keep any existing position, no new money. Analyst target 86.74 EUR vs 47.55 EUR (+82%, 23 analysts); de-biased α +4.0% vs CAPM hurdle 14.1%. Downtrend -18% vs 200-day avg; 12-1 mom +39%; RSI 49. Quality z -0.04 (ROE 6%).

??? note "LRCX (LRCX) — ⚪ Hold, score +0.06"
    Hold zone: keep any existing position, no new money. Analyst target 375.06 USD vs 212.89 USD (+76%, 31 analysts); de-biased α +2.8% vs CAPM hurdle 12.6%. Downtrend -24% vs 200-day avg; 12-1 mom +47%; RSI 48. Quality z +0.02 (ROE 65%).

??? note "KLAC (KLAC) — ⚪ Hold, score -0.01"
    Hold zone: keep any existing position, no new money. Analyst target 233.77 USD vs 155.87 USD (+50%, 26 analysts); de-biased α -3.4% vs CAPM hurdle 11.1%. Downtrend -14% vs 200-day avg; 12-1 mom +32%; RSI 53. Quality z +0.51 (ROE 87%).

??? note "Tokyo Electron (8035.T) — ⚪ Hold, score -0.10"
    Hold zone: not owned, no entry. Analyst target 15,275 JPY vs 9,219 JPY (+66%, 23 analysts); de-biased α +0.3% vs CAPM hurdle 12.8%. Downtrend -11% vs 200-day avg; 12-1 mom +62%; RSI 52. Quality z -0.28 (ROE 29%).

??? note "AMD (AMD) — ⚪ Hold, score -0.14"
    Hold zone: not owned, no entry. Analyst target 619.51 USD vs 489.96 USD (+26%, 50 analysts); de-biased α -10.3% vs CAPM hurdle 14.9%. Uptrend +12% vs 200-day avg; 12-1 mom +125%; RSI 51. Quality z -0.15 (ROE 7%).

??? failure "ARM (ARM) — 🔴 Sell, score -0.36"
    Avoid: not owned. Analyst target 288.70 USD vs 182.92 USD (+58%, 40 analysts); de-biased α -3.6% vs CAPM hurdle 19.6%. Downtrend -23% vs 200-day avg; 12-1 mom +48%; RSI 47. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "GFS (GFS) — 🔴 Sell, score -0.39"
    Avoid: not owned. Analyst target 76.00 USD vs 41.67 USD (+82%, 22 analysts); de-biased α +4.4% vs CAPM hurdle 12.4%. Downtrend -24% vs 200-day avg; 12-1 mom +16%; RSI 53. Quality z -0.21 (ROE 8%).

??? failure "ASMI (ASM.AS) — 🔴 Sell, score -0.42"
    Avoid: not owned. Analyst target 1,128.53 EUR vs 661.20 EUR (+71%, 19 analysts); de-biased α +1.3% vs CAPM hurdle 13.2%. Downtrend -18% vs 200-day avg; 12-1 mom +24%; RSI 47. Quality z -0.10 (ROE 19%).

??? failure "TXN (TXN) — 🔴 Sell, score -0.45"
    Avoid: not owned. Analyst target 324.71 USD vs 294.76 USD (+10%, 31 analysts); de-biased α -12.9% vs CAPM hurdle 10.8%. Uptrend +11% vs 200-day avg; 12-1 mom +82%; RSI 53. Quality z +0.24 (ROE 30%).

??? failure "INTC (INTC) — 🔴 Sell, score -0.52"
    Avoid: not owned. Analyst target 116.37 USD vs 63.11 USD (+84%, 43 analysts); de-biased α +4.4% vs CAPM hurdle 14.0%. Downtrend -28% vs 200-day avg; 12-1 mom +39%; RSI 47. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? failure "Disco (6146.T) — 🔴 Sell, score -0.54"
    Avoid: not owned. Analyst target 81,730 JPY vs 48,940 JPY (+67%, 20 analysts); de-biased α +0.9% vs CAPM hurdle 11.5%. Downtrend -23% vs 200-day avg; 12-1 mom +11%; RSI 55. Quality z +0.06 (ROE 25%).

??? failure "TER (TER) — 🔴 Sell, score -0.57"
    Avoid: not owned. Analyst target 446.47 USD vs 257.81 USD (+73%, 15 analysts); de-biased α +2.1% vs CAPM hurdle 12.3%. Downtrend -25% vs 200-day avg; 12-1 mom +42%; RSI 50. Quality z -0.31 (ROE 20%).

??? failure "AVGO (AVGO) — 🔴 Sell, score -0.64"
    Avoid: not owned. Analyst target 531.31 USD vs 344.03 USD (+54%, 47 analysts); de-biased α -2.2% vs CAPM hurdle 11.2%. Downtrend -6% vs 200-day avg; 12-1 mom -12%; RSI 54. Quality z +0.26 (ROE 31%).

??? failure "QCOM (QCOM) — 🔴 Sell, score -0.65"
    Avoid: not owned. Analyst target 194.13 USD vs 167.29 USD (+16%, 30 analysts); de-biased α -11.7% vs CAPM hurdle 11.9%. Downtrend -2% vs 200-day avg; 12-1 mom -2%; RSI 48. Quality z +0.70 (ROE 23%).

??? failure "ENTG (ENTG) — 🔴 Sell, score -0.70"
    Avoid: not owned. Analyst target 173.36 USD vs 167.35 USD (+4%, 11 analysts); de-biased α -15.0% vs CAPM hurdle 11.0%. Uptrend +19% vs 200-day avg; 12-1 mom +92%; RSI 61. Quality z -0.02 (ROE 6%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -0.76"
    Avoid: not owned. Analyst target 569.78 USD vs 429.55 USD (+33%, 26 analysts); de-biased α -7.6% vs CAPM hurdle 10.3%. Downtrend -2% vs 200-day avg; 12-1 mom +3%; RSI 47. Quality z +0.14 (ROE 7%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -0.87"
    Avoid: not owned. Analyst target 405.47 USD vs 310.34 USD (+31%, 26 analysts); de-biased α -8.0% vs CAPM hurdle 10.0%. Downtrend -6% vs 200-day avg; 12-1 mom +2%; RSI 49. Quality z +0.31 (ROE 22%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -1.09"
    Avoid: not owned. Analyst target 7,763 JPY vs 6,156 JPY (+26%, 17 analysts); de-biased α -8.9% vs CAPM hurdle 10.8%. Downtrend -3% vs 200-day avg; 12-1 mom +34%; RSI 64. Quality z -0.20 (ROE 10%).

??? failure "SMIC (0981.HK) — 🔴🔴 Strong Sell, score -1.18"
    Avoid: not owned. Analyst target 95.99 HKD vs 53.25 HKD (+80%, 21 analysts); de-biased α +5.1% vs CAPM hurdle 7.3%. Downtrend -18% vs 200-day avg; 12-1 mom -32%; RSI 56. Quality z -0.99 (ROE 3%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -1.29"
    Avoid: not owned. Analyst target 76.40 USD vs 36.40 USD (+110%, 10 analysts); de-biased α +10.9% vs CAPM hurdle 14.0%. Downtrend -34% vs 200-day avg; 12-1 mom -7%; RSI 50. Quality z -1.00 (ROE 9%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 111 | 770.92 USD | $85,572 | 10.1% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 199,200 KRW | $69,099 | 8.1% | Strong Buy |
| TSM | TSMC | 127 | 378.93 USD | $48,124 | 5.7% | Hold |
| 000660.KS | SK hynix | 41 | 1,328,000 KRW | $41,238 | 4.9% | Strong Buy |
| NVDA | NVIDIA | 257 | 150.01 USD | $38,553 | 4.5% | Strong Buy |
| LRCX | Lam Research | 136 | 212.89 USD | $28,953 | 3.4% | Hold |
| AMAT | Applied Materials | 77 | 347.93 USD | $26,791 | 3.2% | Buy |
| IFX.DE | Infineon Technologies | 478 | 47.55 EUR | $24,593 | 2.9% | Hold |
| KLAC | KLA Corp | 150 | 155.87 USD | $23,380 | 2.8% | Hold |
| 6857.T | Advantest | 100 | 29,885 JPY | $18,570 | 2.2% | Buy |
| ASX | ASE Technology | 470 | 36.01 USD | $16,922 | 2.0% | Buy |
| ASML | ASML Holding | 12 | 1,366.72 USD | $16,401 | 1.9% | Hold |
| MRVL | Marvell Technology | 100 | 162.73 USD | $16,273 | 1.9% | Buy |

## Recent paper trades

| Time | Action | Ticker | Qty | Price (local) | Value (USD) |
|---|---|---|---|---|---|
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
| 2026-11-20 20:22 UTC | ADD | LRCX | 78 | 183.03 | $14,277 |
| 2026-11-20 20:22 UTC | ADD | AMAT | 62 | 303.82 | $18,837 |
| 2026-11-20 20:22 UTC | TRIM | MU | -52 | 596.09 | $30,997 |
| 2026-11-20 20:22 UTC | TRIM | KLAC | -118 | 126.94 | $14,979 |
| 2026-11-20 20:22 UTC | SELL (exit) | NVDA | -268 | 128.30 | $34,384 |
| 2026-11-20 11:54 UTC | ADD | IFX.DE | 144 | 46.65 | $7,364 |
| 2026-11-17 03:55 UTC | TRIM | 000660.KS | -47 | 1,144,000.00 | $40,195 |

## How the signals are built

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 52.7%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
