---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-04 09:10 UTC (Fri Dec 04, 04:10 AM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🔴 closed (Fri 04:10) · Tokyo 🔴 closed (Fri 18:10) · Korea 🔴 closed (Fri 18:10) · Hong Kong 🔴 closed (Fri 17:10) · Xetra 🟢 open (Fri 10:10) · Euronext Amsterdam 🟢 open (Fri 10:10)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$838,590** | $399,360 (48%) | $439,230 (52%) | -16.14% | -73.96% | 🔴 Risk-off (-8.9%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $838,590), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| ADD | **NVDA**<br><small>NVIDIA</small> | 253 | 150.47 USD | $38,069 | Queued · NYSE/Nasdaq closed | analyst α +0.85 · quality +0.21 |
| BUY (new) | **Tokyo Electron**<br><small>8035.T</small> | 200 | 8,476 JPY | $10,527 | Queued · Tokyo closed | analyst α +0.23 · quality -0.18 |
| ADD | **AMAT**<br><small>Applied Materials</small> | 25 | 344.05 USD | $8,601 | Queued · NYSE/Nasdaq closed | analyst α +0.41 · trend -0.09 |
| ADD | **MRVL**<br><small>Marvell Technology</small> | 39 | 161.45 USD | $6,297 | Queued · NYSE/Nasdaq closed | momentum +0.23 · analyst α +0.19 · ⚠️ rich valuation |
| TRIM | **Infineon**<br><small>IFX.DE</small> | 95 | 46.25 EUR | $4,748 | Executed (paper) | analyst α +0.36 · momentum -0.10 |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +3.18 | **MU**<br><small>Micron Technology</small> | 761.25 USD | +100% | +8.8% | +240% | -3% | 51 | +0.12 | 10.1% → 9.6% | – | analyst α +0.55 · momentum +0.53 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.89 | **NVDA**<br><small>NVIDIA</small> | 150.47 USD | +118% | +13.4% | +12% | -25% | 39 | +0.47 | 4.6% → 9.2% | ADD 253 | analyst α +0.85 · quality +0.21 |
| 🟢🟢 Strong Buy | +1.66 | **SK hynix**<br><small>000660.KS</small> | 1,249,000 KRW | – | +0.0% | +144% | -18% | 51 | +0.62 | 4.6% → 4.8% | – | momentum +0.35 · quality +0.33 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +1.02 | **AMAT**<br><small>Applied Materials</small> | 344.05 USD | +86% | +6.0% | +38% | -23% | 46 | +0.03 | 3.2% → 4.2% | ADD 25 | analyst α +0.41 · trend -0.09 |
| 🟢🟢 Strong Buy | +0.86 | **MRVL**<br><small>Marvell Technology</small> | 161.45 USD | +82% | +4.4% | +85% | -16% | 49 | -0.12 | 1.9% → 2.7% | ADD 39 | momentum +0.23 · analyst α +0.19 · ⚠️ rich valuation |
| 🟢 Buy | +0.56 | **Advantest**<br><small>6857.T</small> | 27,965 JPY | +53% | -2.7% | +81% | -5% | 47 | +0.33 | 2.1% → 1.8% | – | analyst α -0.23 · momentum +0.20 · ⚠️ rich valuation |
| 🟢 Buy | +0.48 | **ASX**<br><small>ASE Technology</small> | 35.67 USD | +43% | -2.3% | +146% | +3% | 52 | -0.68 | 2.0% → 2.2% | – | momentum +0.41 · quality -0.28 · ⚠️ rich valuation |
| 🟢 Buy | +0.47 | **Infineon**<br><small>IFX.DE</small> | 46.25 EUR | +88% | +5.9% | +23% | -20% | 46 | -0.04 | 2.3% → 2.3% | TRIM 95 | analyst α +0.36 · momentum -0.10 |
| 🟢 Buy | +0.37 | **Tokyo Electron**<br><small>8035.T</small> | 8,476 JPY | +80% | +4.5% | +59% | -19% | 45 | -0.28 | 0.0% → 1.5% | BUY 200 | analyst α +0.23 · quality -0.18 |
| ⚪ Hold | +0.24 | **ASML**<br><small>ASML Holding</small> | 1,369.12 USD | +53% | -2.3% | +32% | -14% | 44 | +0.42 | 2.0% → 2.0% | – | quality +0.18 · analyst α -0.08 |
| ⚪ Hold | +0.24 | **TSM**<br><small>TSMC</small> | 375.75 USD | +47% | -3.4% | +35% | -7% | 49 | +0.58 | 5.7% → 5.7% | – | quality +0.28 · analyst α -0.27 |
| ⚪ Hold | +0.14 | **Samsung**<br><small>005930.KS</small> | 188,800 KRW | – | +0.0% | +114% | -21% | 45 | -0.26 | 7.8% → 7.8% | – | momentum +0.26 · quality -0.16 · ⚠️ cycle-peak P/E |
| ⚪ Hold | +0.09 | **LRCX**<br><small>Lam Research</small> | 211.06 USD | +78% | +3.8% | +39% | -25% | 47 | +0.02 | 3.4% → 3.4% | – | trend -0.14 · momentum +0.10 |
| ⚪ Hold | -0.02 | **KLAC**<br><small>KLA Corp</small> | 154.52 USD | +51% | -2.4% | +24% | -15% | 53 | +0.51 | 2.8% → 2.8% | – | quality +0.24 · analyst α -0.19 |
| ⚪ Hold | -0.07 | **AMD**<br><small>Advanced Micro Devices</small> | 490.29 USD | +26% | -9.7% | +125% | +11% | 51 | -0.15 | 0.0% → 0.0% | – | analyst α -0.48 · momentum +0.30 |
| 🔴 Sell | -0.33 | **ASMI**<br><small>ASM.AS</small> | 631.20 EUR | +79% | +3.9% | +15% | -22% | 43 | -0.10 | 0.0% → 0.0% | – | momentum -0.12 · analyst α +0.12 |
| 🔴 Sell | -0.34 | **GFS**<br><small>GlobalFoundries</small> | 41.13 USD | +85% | +5.6% | +6% | -24% | 51 | -0.21 | 0.0% → 0.0% | – | analyst α +0.31 · momentum -0.20 |
| 🔴 Sell | -0.44 | **ARM**<br><small>Arm Holdings</small> | 179.82 USD | +61% | -2.3% | +38% | -24% | 46 | +0.04 | 0.0% → 0.0% | – | analyst α -0.15 · trend -0.10 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.45 | **Disco**<br><small>6146.T</small> | 45,850 JPY | +78% | +4.3% | +8% | -28% | 48 | +0.06 | 0.0% → 0.0% | – | trend -0.21 · momentum -0.17 |
| 🔴 Sell | -0.46 | **TXN**<br><small>Texas Instruments</small> | 294.62 USD | +10% | -12.3% | +74% | +10% | 53 | +0.24 | 0.0% → 0.0% | – | analyst α -0.66 · trend +0.21 |
| 🔴 Sell | -0.49 | **QCOM**<br><small>Qualcomm</small> | 169.01 USD | +15% | -11.4% | +1% | -1% | 50 | +0.70 | 0.0% → 0.0% | – | analyst α -0.55 · quality +0.43 |
| 🔴 Sell | -0.51 | **INTC**<br><small>Intel</small> | 63.09 USD | +84% | +5.0% | +33% | -28% | 47 | -0.62 | 0.0% → 0.0% | – | analyst α +0.27 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.65 | **AVGO**<br><small>Broadcom</small> | 344.07 USD | +54% | -1.6% | -14% | -6% | 54 | +0.26 | 0.0% → 0.0% | – | momentum -0.41 · quality +0.11 |
| 🔴🔴 Strong Sell | -0.94 | **SNPS**<br><small>Synopsys</small> | 425.92 USD | +34% | -6.7% | -1% | -3% | 46 | +0.14 | 0.0% → 0.0% | – | analyst α -0.31 · momentum -0.26 |
| 🔴🔴 Strong Sell | -0.96 | **TER**<br><small>Teradyne</small> | 255.03 USD | +75% | +3.1% | +29% | -26% | 50 | -0.31 | 0.0% → 0.0% | – | quality -0.21 · trend -0.18 |
| 🔴🔴 Strong Sell | -1.03 | **ENTG**<br><small>Entegris</small> | 170.79 USD | +2% | -14.9% | +66% | +21% | 63 | -0.02 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.32 |
| 🔴🔴 Strong Sell | -1.07 | **AMKR**<br><small>Amkor Technology</small> | 36.24 USD | +111% | +11.8% | -7% | -35% | 49 | -1.00 | 0.0% → 0.0% | – | analyst α +0.66 · quality -0.43 |
| 🔴🔴 Strong Sell | -1.10 | **SMIC**<br><small>0981.HK</small> | 50.85 HKD | +89% | +7.8% | -31% | -21% | 51 | -0.99 | 0.0% → 0.0% | – | momentum -0.53 · analyst α +0.48 |
| 🔴🔴 Strong Sell | -1.16 | **Shin-Etsu**<br><small>4063.T</small> | 5,950 JPY | +30% | -7.2% | +32% | -7% | 55 | -0.20 | 0.0% → 0.0% | – | analyst α -0.41 · quality -0.11 |
| 🔴🔴 Strong Sell | -1.19 | **CDNS**<br><small>Cadence Design Systems</small> | 306.26 USD | +32% | -7.0% | -2% | -7% | 46 | +0.31 | 0.0% → 0.0% | – | analyst α -0.36 · momentum -0.30 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +3.18"
    Within rebalance band of target 9.6%: no trade. Analyst target 1,520.02 USD vs 761.25 USD (+100%, 46 analysts); de-biased α +8.8% vs CAPM hurdle 14.0%. Downtrend -3% vs 200-day avg; 12-1 mom +240%; RSI 51. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "NVDA (NVDA) — 🟢🟢 Strong Buy, score +1.89"
    **ADD 253 sh** → target 9.2% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 327.70 USD vs 150.47 USD (+118%, 59 analysts); de-biased α +13.4% vs CAPM hurdle 13.9%. Downtrend -25% vs 200-day avg; 12-1 mom +12%; RSI 39. Quality z +0.47 (ROE 101%).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +1.66"
    Within rebalance band of target 4.8%: no trade. No reliable analyst target: α set to 0. Downtrend -18% vs 200-day avg; 12-1 mom +144%; RSI 51. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +1.02"
    **ADD 25 sh** → target 4.2% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 638.94 USD vs 344.05 USD (+86%, 36 analysts); de-biased α +6.0% vs CAPM hurdle 11.6%. Downtrend -23% vs 200-day avg; 12-1 mom +38%; RSI 46. Quality z +0.03 (ROE 36%).

??? success "MRVL (MRVL) — 🟢🟢 Strong Buy, score +0.86"
    **ADD 39 sh** → target 2.7% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 293.88 USD vs 161.45 USD (+82%, 43 analysts); de-biased α +4.4% vs CAPM hurdle 14.1%. Downtrend -16% vs 200-day avg; 12-1 mom +85%; RSI 49. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "Advantest (6857.T) — 🟢 Buy, score +0.56"
    Within rebalance band of target 1.8%: no trade. Analyst target 42,686 JPY vs 27,965 JPY (+53%, 21 analysts); de-biased α -2.7% vs CAPM hurdle 13.4%. Downtrend -5% vs 200-day avg; 12-1 mom +81%; RSI 47. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? success "ASX (ASX) — 🟢 Buy, score +0.48"
    Within rebalance band of target 2.2%: no trade. Analyst target 51.00 USD vs 35.67 USD (+43%, 1 analysts); de-biased α -2.3% vs CAPM hurdle 11.9%. Uptrend +3% vs 200-day avg; 12-1 mom +146%; RSI 52. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? success "Infineon (IFX.DE) — 🟢 Buy, score +0.47"
    **TRIM 95 sh** → target 2.3% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 86.74 EUR vs 46.25 EUR (+88%, 23 analysts); de-biased α +5.9% vs CAPM hurdle 14.1%. Downtrend -20% vs 200-day avg; 12-1 mom +23%; RSI 46. Quality z -0.04 (ROE 6%).

??? success "Tokyo Electron (8035.T) — 🟢 Buy, score +0.37"
    **BUY (new) 200 sh** → target 1.5% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 15,275 JPY vs 8,476 JPY (+80%, 23 analysts); de-biased α +4.5% vs CAPM hurdle 12.8%. Downtrend -19% vs 200-day avg; 12-1 mom +59%; RSI 45. Quality z -0.28 (ROE 29%).

??? note "ASML (ASML) — ⚪ Hold, score +0.24"
    Hold zone: keep any existing position, no new money. Analyst target 2,096.77 USD vs 1,369.12 USD (+53%, 16 analysts); de-biased α -2.3% vs CAPM hurdle 12.3%. Downtrend -14% vs 200-day avg; 12-1 mom +32%; RSI 44. Quality z +0.42 (ROE 50%).

??? note "TSM (TSM) — ⚪ Hold, score +0.24"
    Hold zone: keep any existing position, no new money. Analyst target 552.26 USD vs 375.75 USD (+47%, 20 analysts); de-biased α -3.4% vs CAPM hurdle 10.8%. Downtrend -7% vs 200-day avg; 12-1 mom +35%; RSI 49. Quality z +0.58 (ROE 35%).

??? note "Samsung (005930.KS) — ⚪ Hold, score +0.14"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -21% vs 200-day avg; 12-1 mom +114%; RSI 45. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? note "LRCX (LRCX) — ⚪ Hold, score +0.09"
    Hold zone: keep any existing position, no new money. Analyst target 375.06 USD vs 211.06 USD (+78%, 31 analysts); de-biased α +3.8% vs CAPM hurdle 12.6%. Downtrend -25% vs 200-day avg; 12-1 mom +39%; RSI 47. Quality z +0.02 (ROE 65%).

??? note "KLAC (KLAC) — ⚪ Hold, score -0.02"
    Hold zone: keep any existing position, no new money. Analyst target 233.77 USD vs 154.52 USD (+51%, 26 analysts); de-biased α -2.4% vs CAPM hurdle 11.1%. Downtrend -15% vs 200-day avg; 12-1 mom +24%; RSI 53. Quality z +0.51 (ROE 87%).

??? note "AMD (AMD) — ⚪ Hold, score -0.07"
    Hold zone: not owned, no entry. Analyst target 619.51 USD vs 490.29 USD (+26%, 50 analysts); de-biased α -9.7% vs CAPM hurdle 14.9%. Uptrend +11% vs 200-day avg; 12-1 mom +125%; RSI 51. Quality z -0.15 (ROE 7%).

??? failure "ASMI (ASM.AS) — 🔴 Sell, score -0.33"
    Avoid: not owned. Analyst target 1,128.53 EUR vs 631.20 EUR (+79%, 19 analysts); de-biased α +3.9% vs CAPM hurdle 13.2%. Downtrend -22% vs 200-day avg; 12-1 mom +15%; RSI 43. Quality z -0.10 (ROE 19%).

??? failure "GFS (GFS) — 🔴 Sell, score -0.34"
    Avoid: not owned. Analyst target 76.00 USD vs 41.13 USD (+85%, 22 analysts); de-biased α +5.6% vs CAPM hurdle 12.4%. Downtrend -24% vs 200-day avg; 12-1 mom +6%; RSI 51. Quality z -0.21 (ROE 8%).

??? failure "ARM (ARM) — 🔴 Sell, score -0.44"
    Avoid: not owned. Analyst target 288.70 USD vs 179.82 USD (+61%, 40 analysts); de-biased α -2.3% vs CAPM hurdle 19.6%. Downtrend -24% vs 200-day avg; 12-1 mom +38%; RSI 46. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "Disco (6146.T) — 🔴 Sell, score -0.45"
    Avoid: not owned. Analyst target 81,730 JPY vs 45,850 JPY (+78%, 20 analysts); de-biased α +4.3% vs CAPM hurdle 11.5%. Downtrend -28% vs 200-day avg; 12-1 mom +8%; RSI 48. Quality z +0.06 (ROE 25%).

??? failure "TXN (TXN) — 🔴 Sell, score -0.46"
    Avoid: not owned. Analyst target 324.71 USD vs 294.62 USD (+10%, 31 analysts); de-biased α -12.3% vs CAPM hurdle 10.8%. Uptrend +10% vs 200-day avg; 12-1 mom +74%; RSI 53. Quality z +0.24 (ROE 30%).

??? failure "QCOM (QCOM) — 🔴 Sell, score -0.49"
    Avoid: not owned. Analyst target 194.13 USD vs 169.01 USD (+15%, 30 analysts); de-biased α -11.4% vs CAPM hurdle 11.9%. Downtrend -1% vs 200-day avg; 12-1 mom +1%; RSI 50. Quality z +0.70 (ROE 23%).

??? failure "INTC (INTC) — 🔴 Sell, score -0.51"
    Avoid: not owned. Analyst target 116.37 USD vs 63.09 USD (+84%, 43 analysts); de-biased α +5.0% vs CAPM hurdle 14.0%. Downtrend -28% vs 200-day avg; 12-1 mom +33%; RSI 47. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? failure "AVGO (AVGO) — 🔴 Sell, score -0.65"
    Avoid: not owned. Analyst target 531.31 USD vs 344.07 USD (+54%, 47 analysts); de-biased α -1.6% vs CAPM hurdle 11.2%. Downtrend -6% vs 200-day avg; 12-1 mom -14%; RSI 54. Quality z +0.26 (ROE 31%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -0.94"
    Avoid: not owned. Analyst target 569.78 USD vs 425.92 USD (+34%, 26 analysts); de-biased α -6.7% vs CAPM hurdle 10.3%. Downtrend -3% vs 200-day avg; 12-1 mom -1%; RSI 46. Quality z +0.14 (ROE 7%).

??? failure "TER (TER) — 🔴🔴 Strong Sell, score -0.96"
    Avoid: not owned. Analyst target 446.47 USD vs 255.03 USD (+75%, 15 analysts); de-biased α +3.1% vs CAPM hurdle 12.3%. Downtrend -26% vs 200-day avg; 12-1 mom +29%; RSI 50. Quality z -0.31 (ROE 20%).

??? failure "ENTG (ENTG) — 🔴🔴 Strong Sell, score -1.03"
    Avoid: not owned. Analyst target 173.36 USD vs 170.79 USD (+2%, 11 analysts); de-biased α -14.9% vs CAPM hurdle 11.0%. Uptrend +21% vs 200-day avg; 12-1 mom +66%; RSI 63. Quality z -0.02 (ROE 6%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -1.07"
    Avoid: not owned. Analyst target 76.40 USD vs 36.24 USD (+111%, 10 analysts); de-biased α +11.8% vs CAPM hurdle 14.0%. Downtrend -35% vs 200-day avg; 12-1 mom -7%; RSI 49. Quality z -1.00 (ROE 9%).

??? failure "SMIC (0981.HK) — 🔴🔴 Strong Sell, score -1.10"
    Avoid: not owned. Analyst target 95.99 HKD vs 50.85 HKD (+89%, 21 analysts); de-biased α +7.8% vs CAPM hurdle 7.3%. Downtrend -21% vs 200-day avg; 12-1 mom -31%; RSI 51. Quality z -0.99 (ROE 3%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -1.16"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,950 JPY (+30%, 17 analysts); de-biased α -7.2% vs CAPM hurdle 10.8%. Downtrend -7% vs 200-day avg; 12-1 mom +32%; RSI 55. Quality z -0.20 (ROE 10%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -1.19"
    Avoid: not owned. Analyst target 405.47 USD vs 306.26 USD (+32%, 26 analysts); de-biased α -7.0% vs CAPM hurdle 10.0%. Downtrend -7% vs 200-day avg; 12-1 mom -2%; RSI 46. Quality z +0.31 (ROE 22%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 111 | 761.25 USD | $84,499 | 10.1% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 188,800 KRW | $65,390 | 7.8% | Hold |
| TSM | TSMC | 127 | 375.75 USD | $47,720 | 5.7% | Hold |
| 000660.KS | SK hynix | 41 | 1,249,000 KRW | $38,725 | 4.6% | Strong Buy |
| NVDA | NVIDIA | 257 | 150.47 USD | $38,671 | 4.6% | Strong Buy |
| LRCX | Lam Research | 136 | 211.06 USD | $28,704 | 3.4% | Hold |
| AMAT | Applied Materials | 77 | 344.05 USD | $26,492 | 3.2% | Strong Buy |
| KLAC | KLA Corp | 150 | 154.52 USD | $23,178 | 2.8% | Hold |
| IFX.DE | Infineon Technologies | 383 | 46.25 EUR | $19,144 | 2.3% | Buy |
| 6857.T | Advantest | 100 | 27,965 JPY | $17,366 | 2.1% | Buy |
| ASX | ASE Technology | 470 | 35.67 USD | $16,767 | 2.0% | Buy |
| ASML | ASML Holding | 12 | 1,369.12 USD | $16,429 | 2.0% | Hold |
| MRVL | Marvell Technology | 100 | 161.45 USD | $16,145 | 1.9% | Strong Buy |

## Recent paper trades

| Time | Action | Ticker | Qty | Price (local) | Value (USD) |
|---|---|---|---|---|---|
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
| 2026-11-20 20:22 UTC | ADD | LRCX | 78 | 183.03 | $14,277 |
| 2026-11-20 20:22 UTC | ADD | AMAT | 62 | 303.82 | $18,837 |
| 2026-11-20 20:22 UTC | TRIM | MU | -52 | 596.09 | $30,997 |
| 2026-11-20 20:22 UTC | TRIM | KLAC | -118 | 126.94 | $14,979 |
| 2026-11-20 20:22 UTC | SELL (exit) | NVDA | -268 | 128.30 | $34,384 |
| 2026-11-20 11:54 UTC | ADD | IFX.DE | 144 | 46.65 | $7,364 |

## How the signals are built

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 50.3%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
