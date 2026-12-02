---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-02 13:53 UTC (Wed Dec 02, 08:53 AM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🔴 closed (Wed 08:53) · Tokyo 🔴 closed (Wed 22:53) · Korea 🔴 closed (Wed 22:53) · Hong Kong 🔴 closed (Wed 21:53) · Xetra 🟢 open (Wed 14:53) · Euronext Amsterdam 🟢 open (Wed 14:53)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$836,727** | $382,698 (46%) | $454,029 (54%) | -16.33% | -74.38% | 🔴 Risk-off (-10.2%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $836,727), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| ADD | **SK hynix**<br><small>000660.KS</small> | 44 | 1,283,000 KRW | $42,499 | Queued · Korea closed | analyst α +0.66 · momentum +0.35 · ⚠️ cycle-peak P/E, high σ(e) |
| ADD | **NVDA**<br><small>NVIDIA</small> | 68 | 156.63 USD | $10,651 | Queued · NYSE/Nasdaq closed | analyst α +0.55 · quality +0.21 |
| ADD | **Infineon**<br><small>IFX.DE</small> | 143 | 45.51 EUR | $7,068 | Executed (paper) | analyst α +0.36 · trend -0.07 |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +2.81 | **SK hynix**<br><small>000660.KS</small> | 1,283,000 KRW | +145% | +18.6% | +146% | -15% | 54 | +0.62 | 4.7% → 9.9% | ADD 44 | analyst α +0.66 · momentum +0.35 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +2.32 | **MU**<br><small>Micron Technology</small> | 732.00 USD | +108% | +9.4% | +247% | -6% | 48 | +0.12 | 9.7% → 8.4% | – | momentum +0.53 · analyst α +0.48 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.98 | **Samsung**<br><small>005930.KS</small> | 195,000 KRW | +145% | +19.5% | +124% | -18% | 48 | -0.26 | 8.0% → 10.0% | – | analyst α +0.85 · momentum +0.30 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.04 | **NVDA**<br><small>NVIDIA</small> | 156.63 USD | +109% | +9.8% | +13% | -22% | 42 | +0.47 | 4.8% → 6.1% | ADD 68 | analyst α +0.55 · quality +0.21 |
| 🟢🟢 Strong Buy | +0.80 | **MRVL**<br><small>Marvell Technology</small> | 153.83 USD | +91% | +5.2% | +88% | -19% | 45 | -0.12 | 3.1% → 3.0% | – | analyst α +0.31 · momentum +0.20 · ⚠️ rich valuation |
| 🟢 Buy | +0.49 | **Infineon**<br><small>IFX.DE</small> | 45.51 EUR | +91% | +5.2% | +44% | -21% | 44 | -0.04 | 2.8% → 2.8% | ADD 143 | analyst α +0.36 · trend -0.07 |
| 🟢 Buy | +0.47 | **ASX**<br><small>ASE Technology</small> | 35.31 USD | +44% | -2.9% | +167% | +2% | 51 | -0.68 | 2.8% → 2.6% | – | momentum +0.41 · quality -0.28 · ⚠️ rich valuation |
| 🟢 Buy | +0.43 | **AMAT**<br><small>Applied Materials</small> | 345.55 USD | +85% | +4.3% | +48% | -22% | 46 | +0.03 | 2.4% → 2.2% | – | analyst α +0.23 · trend -0.10 |
| 🟢 Buy | +0.32 | **Advantest**<br><small>6857.T</small> | 27,725 JPY | +54% | -3.9% | +75% | -6% | 46 | +0.33 | 2.1% → 1.3% | – | analyst α -0.23 · quality +0.16 · ⚠️ rich valuation |
| ⚪ Hold | +0.16 | **ASML**<br><small>ASML Holding</small> | 1,332.04 USD | +57% | -2.7% | +41% | -16% | 40 | +0.42 | 1.9% → 1.9% | – | quality +0.18 · analyst α -0.05 |
| ⚪ Hold | +0.11 | **LRCX**<br><small>Lam Research</small> | 207.19 USD | +81% | +3.1% | +48% | -26% | 45 | +0.02 | 3.4% → 3.4% | – | trend -0.16 · analyst α +0.12 |
| ⚪ Hold | +0.05 | **TSM**<br><small>TSMC</small> | 378.01 USD | +46% | -5.1% | +40% | -6% | 49 | +0.58 | 5.7% → 5.7% | – | quality +0.28 · analyst α -0.27 |
| ⚪ Hold | -0.01 | **KLAC**<br><small>KLA Corp</small> | 152.68 USD | +53% | -3.5% | +33% | -16% | 52 | +0.51 | 2.7% → 2.7% | – | quality +0.24 · analyst α -0.15 |
| ⚪ Hold | -0.15 | **TXN**<br><small>Texas Instruments</small> | 294.99 USD | +10% | -13.8% | +84% | +11% | 53 | +0.24 | 0.0% → 0.0% | – | analyst α -0.66 · trend +0.32 |
| ⚪ Hold | -0.22 | **AMD**<br><small>Advanced Micro Devices</small> | 463.79 USD | +34% | -9.4% | +112% | +6% | 47 | -0.15 | 0.0% → 0.0% | – | analyst α -0.48 · momentum +0.26 |
| 🔴 Sell | -0.30 | **GFS**<br><small>GlobalFoundries</small> | 40.47 USD | +88% | +4.8% | +17% | -26% | 50 | -0.21 | 0.0% → 0.0% | – | analyst α +0.27 · momentum -0.14 |
| 🔴 Sell | -0.35 | **Tokyo Electron**<br><small>8035.T</small> | 8,791 JPY | +74% | +1.4% | +45% | -15% | 47 | -0.28 | 0.0% → 0.0% | – | quality -0.18 · trend +0.02 |
| 🔴 Sell | -0.36 | **ASMI**<br><small>ASM.AS</small> | 639.20 EUR | +77% | +1.8% | +40% | -21% | 44 | -0.10 | 0.0% → 0.0% | – | momentum -0.07 · quality -0.06 |
| 🔴 Sell | -0.36 | **INTC**<br><small>Intel</small> | 62.51 USD | +86% | +4.0% | +50% | -29% | 46 | -0.62 | 0.0% → 0.0% | – | trend -0.25 · quality -0.24 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.48 | **ARM**<br><small>Arm Holdings</small> | 179.49 USD | +61% | -3.8% | +46% | -24% | 45 | +0.04 | 0.0% → 0.0% | – | analyst α -0.19 · trend -0.12 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.62 | **TER**<br><small>Teradyne</small> | 248.82 USD | +79% | +2.8% | +45% | -28% | 48 | -0.31 | 0.0% → 0.0% | – | trend -0.21 · quality -0.21 |
| 🔴 Sell | -0.65 | **QCOM**<br><small>Qualcomm</small> | 170.59 USD | +14% | -13.1% | -2% | -0% | 50 | +0.70 | 0.0% → 0.0% | – | analyst α -0.55 · quality +0.43 |
| 🔴 Sell | -0.66 | **CDNS**<br><small>Cadence Design Systems</small> | 311.96 USD | +30% | -9.1% | +6% | -5% | 49 | +0.31 | 0.0% → 0.0% | – | analyst α -0.36 · momentum -0.20 |
| 🔴 Sell | -0.67 | **SNPS**<br><small>Synopsys</small> | 435.93 USD | +31% | -9.0% | +6% | -1% | 49 | +0.14 | 0.0% → 0.0% | – | analyst α -0.31 · momentum -0.23 |
| 🔴 Sell | -0.71 | **Disco**<br><small>6146.T</small> | 46,370 JPY | +76% | +2.3% | +4% | -27% | 50 | +0.06 | 0.0% → 0.0% | – | momentum -0.26 · trend -0.18 |
| 🔴🔴 Strong Sell | -0.76 | **AVGO**<br><small>Broadcom</small> | 342.35 USD | +55% | -2.9% | -16% | -7% | 54 | +0.26 | 0.0% → 0.0% | – | momentum -0.41 · analyst α -0.12 |
| 🔴🔴 Strong Sell | -0.83 | **ENTG**<br><small>Entegris</small> | 155.21 USD | +12% | -13.8% | +99% | +11% | 57 | -0.02 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.25 |
| 🔴🔴 Strong Sell | -1.09 | **Shin-Etsu**<br><small>4063.T</small> | 6,048 JPY | +28% | -9.3% | +30% | -5% | 61 | -0.20 | 0.0% → 0.0% | – | analyst α -0.41 · momentum -0.12 |
| 🔴🔴 Strong Sell | -1.29 | **AMKR**<br><small>Amkor Technology</small> | 36.96 USD | +107% | +9.3% | -1% | -33% | 51 | -1.00 | 0.0% → 0.0% | – | quality -0.43 · analyst α +0.41 |
| 🔴🔴 Strong Sell | -1.47 | **SMIC**<br><small>0981.HK</small> | 54.10 HKD | +77% | +3.5% | -37% | -16% | 58 | -0.99 | 0.0% → 0.0% | – | momentum -0.53 · quality -0.33 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +2.81"
    **ADD 44 sh** → target 9.9% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 3,141,025 KRW vs 1,283,000 KRW (+145%, 38 analysts); de-biased α +18.6% vs CAPM hurdle 14.3%. Downtrend -15% vs 200-day avg; 12-1 mom +146%; RSI 54. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +2.32"
    Within rebalance band of target 8.4%: no trade. Analyst target 1,520.02 USD vs 732.00 USD (+108%, 46 analysts); de-biased α +9.4% vs CAPM hurdle 14.0%. Downtrend -6% vs 200-day avg; 12-1 mom +247%; RSI 48. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "Samsung (005930.KS) — 🟢🟢 Strong Buy, score +1.98"
    Within rebalance band of target 10.0%: no trade. Analyst target 477,517 KRW vs 195,000 KRW (+145%, 36 analysts); de-biased α +19.5% vs CAPM hurdle 11.3%. Downtrend -18% vs 200-day avg; 12-1 mom +124%; RSI 48. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? success "NVDA (NVDA) — 🟢🟢 Strong Buy, score +1.04"
    **ADD 68 sh** → target 6.1% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 327.70 USD vs 156.63 USD (+109%, 59 analysts); de-biased α +9.8% vs CAPM hurdle 13.9%. Downtrend -22% vs 200-day avg; 12-1 mom +13%; RSI 42. Quality z +0.47 (ROE 101%).

??? success "MRVL (MRVL) — 🟢🟢 Strong Buy, score +0.80"
    Within rebalance band of target 3.0%: no trade. Analyst target 293.88 USD vs 153.83 USD (+91%, 43 analysts); de-biased α +5.2% vs CAPM hurdle 14.1%. Downtrend -19% vs 200-day avg; 12-1 mom +88%; RSI 45. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "Infineon (IFX.DE) — 🟢 Buy, score +0.49"
    **ADD 143 sh** → target 2.8% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 86.74 EUR vs 45.51 EUR (+91%, 23 analysts); de-biased α +5.2% vs CAPM hurdle 14.1%. Downtrend -21% vs 200-day avg; 12-1 mom +44%; RSI 44. Quality z -0.04 (ROE 6%).

??? success "ASX (ASX) — 🟢 Buy, score +0.47"
    Within rebalance band of target 2.6%: no trade. Analyst target 51.00 USD vs 35.31 USD (+44%, 1 analysts); de-biased α -2.9% vs CAPM hurdle 11.9%. Uptrend +2% vs 200-day avg; 12-1 mom +167%; RSI 51. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? success "AMAT (AMAT) — 🟢 Buy, score +0.43"
    Within rebalance band of target 2.2%: no trade. Analyst target 638.94 USD vs 345.55 USD (+85%, 36 analysts); de-biased α +4.3% vs CAPM hurdle 11.6%. Downtrend -22% vs 200-day avg; 12-1 mom +48%; RSI 46. Quality z +0.03 (ROE 36%).

??? success "Advantest (6857.T) — 🟢 Buy, score +0.32"
    Within rebalance band of target 1.3%: no trade. Analyst target 42,686 JPY vs 27,725 JPY (+54%, 21 analysts); de-biased α -3.9% vs CAPM hurdle 13.4%. Downtrend -6% vs 200-day avg; 12-1 mom +75%; RSI 46. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? note "ASML (ASML) — ⚪ Hold, score +0.16"
    Hold zone: keep any existing position, no new money. Analyst target 2,096.77 USD vs 1,332.04 USD (+57%, 16 analysts); de-biased α -2.7% vs CAPM hurdle 12.3%. Downtrend -16% vs 200-day avg; 12-1 mom +41%; RSI 40. Quality z +0.42 (ROE 50%).

??? note "LRCX (LRCX) — ⚪ Hold, score +0.11"
    Hold zone: keep any existing position, no new money. Analyst target 375.06 USD vs 207.19 USD (+81%, 31 analysts); de-biased α +3.1% vs CAPM hurdle 12.6%. Downtrend -26% vs 200-day avg; 12-1 mom +48%; RSI 45. Quality z +0.02 (ROE 65%).

??? note "TSM (TSM) — ⚪ Hold, score +0.05"
    Hold zone: keep any existing position, no new money. Analyst target 552.26 USD vs 378.01 USD (+46%, 20 analysts); de-biased α -5.1% vs CAPM hurdle 10.8%. Downtrend -6% vs 200-day avg; 12-1 mom +40%; RSI 49. Quality z +0.58 (ROE 35%).

??? note "KLAC (KLAC) — ⚪ Hold, score -0.01"
    Hold zone: keep any existing position, no new money. Analyst target 233.77 USD vs 152.68 USD (+53%, 26 analysts); de-biased α -3.5% vs CAPM hurdle 11.1%. Downtrend -16% vs 200-day avg; 12-1 mom +33%; RSI 52. Quality z +0.51 (ROE 87%).

??? note "TXN (TXN) — ⚪ Hold, score -0.15"
    Hold zone: not owned, no entry. Analyst target 324.71 USD vs 294.99 USD (+10%, 31 analysts); de-biased α -13.8% vs CAPM hurdle 10.8%. Uptrend +11% vs 200-day avg; 12-1 mom +84%; RSI 53. Quality z +0.24 (ROE 30%).

??? note "AMD (AMD) — ⚪ Hold, score -0.22"
    Hold zone: not owned, no entry. Analyst target 619.51 USD vs 463.79 USD (+34%, 50 analysts); de-biased α -9.4% vs CAPM hurdle 14.9%. Uptrend +6% vs 200-day avg; 12-1 mom +112%; RSI 47. Quality z -0.15 (ROE 7%).

??? failure "GFS (GFS) — 🔴 Sell, score -0.30"
    Avoid: not owned. Analyst target 76.00 USD vs 40.47 USD (+88%, 22 analysts); de-biased α +4.8% vs CAPM hurdle 12.4%. Downtrend -26% vs 200-day avg; 12-1 mom +17%; RSI 50. Quality z -0.21 (ROE 8%).

??? failure "Tokyo Electron (8035.T) — 🔴 Sell, score -0.35"
    Avoid: not owned. Analyst target 15,275 JPY vs 8,791 JPY (+74%, 23 analysts); de-biased α +1.4% vs CAPM hurdle 12.8%. Downtrend -15% vs 200-day avg; 12-1 mom +45%; RSI 47. Quality z -0.28 (ROE 29%).

??? failure "ASMI (ASM.AS) — 🔴 Sell, score -0.36"
    Avoid: not owned. Analyst target 1,128.53 EUR vs 639.20 EUR (+77%, 19 analysts); de-biased α +1.8% vs CAPM hurdle 13.2%. Downtrend -21% vs 200-day avg; 12-1 mom +40%; RSI 44. Quality z -0.10 (ROE 19%).

??? failure "INTC (INTC) — 🔴 Sell, score -0.36"
    Avoid: not owned. Analyst target 116.37 USD vs 62.51 USD (+86%, 43 analysts); de-biased α +4.0% vs CAPM hurdle 14.0%. Downtrend -29% vs 200-day avg; 12-1 mom +50%; RSI 46. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? failure "ARM (ARM) — 🔴 Sell, score -0.48"
    Avoid: not owned. Analyst target 288.70 USD vs 179.49 USD (+61%, 40 analysts); de-biased α -3.8% vs CAPM hurdle 19.6%. Downtrend -24% vs 200-day avg; 12-1 mom +46%; RSI 45. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "TER (TER) — 🔴 Sell, score -0.62"
    Avoid: not owned. Analyst target 446.47 USD vs 248.82 USD (+79%, 15 analysts); de-biased α +2.8% vs CAPM hurdle 12.3%. Downtrend -28% vs 200-day avg; 12-1 mom +45%; RSI 48. Quality z -0.31 (ROE 20%).

??? failure "QCOM (QCOM) — 🔴 Sell, score -0.65"
    Avoid: not owned. Analyst target 194.13 USD vs 170.59 USD (+14%, 30 analysts); de-biased α -13.1% vs CAPM hurdle 11.9%. Downtrend -0% vs 200-day avg; 12-1 mom -2%; RSI 50. Quality z +0.70 (ROE 23%).

??? failure "CDNS (CDNS) — 🔴 Sell, score -0.66"
    Avoid: not owned. Analyst target 405.47 USD vs 311.96 USD (+30%, 26 analysts); de-biased α -9.1% vs CAPM hurdle 10.0%. Downtrend -5% vs 200-day avg; 12-1 mom +6%; RSI 49. Quality z +0.31 (ROE 22%).

??? failure "SNPS (SNPS) — 🔴 Sell, score -0.67"
    Avoid: not owned. Analyst target 569.78 USD vs 435.93 USD (+31%, 26 analysts); de-biased α -9.0% vs CAPM hurdle 10.3%. Downtrend -1% vs 200-day avg; 12-1 mom +6%; RSI 49. Quality z +0.14 (ROE 7%).

??? failure "Disco (6146.T) — 🔴 Sell, score -0.71"
    Avoid: not owned. Analyst target 81,730 JPY vs 46,370 JPY (+76%, 20 analysts); de-biased α +2.3% vs CAPM hurdle 11.5%. Downtrend -27% vs 200-day avg; 12-1 mom +4%; RSI 50. Quality z +0.06 (ROE 25%).

??? failure "AVGO (AVGO) — 🔴🔴 Strong Sell, score -0.76"
    Avoid: not owned. Analyst target 531.31 USD vs 342.35 USD (+55%, 47 analysts); de-biased α -2.9% vs CAPM hurdle 11.2%. Downtrend -7% vs 200-day avg; 12-1 mom -16%; RSI 54. Quality z +0.26 (ROE 31%).

??? failure "ENTG (ENTG) — 🔴🔴 Strong Sell, score -0.83"
    Avoid: not owned. Analyst target 173.36 USD vs 155.21 USD (+12%, 11 analysts); de-biased α -13.8% vs CAPM hurdle 11.0%. Uptrend +11% vs 200-day avg; 12-1 mom +99%; RSI 57. Quality z -0.02 (ROE 6%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -1.09"
    Avoid: not owned. Analyst target 7,763 JPY vs 6,048 JPY (+28%, 17 analysts); de-biased α -9.3% vs CAPM hurdle 10.8%. Downtrend -5% vs 200-day avg; 12-1 mom +30%; RSI 61. Quality z -0.20 (ROE 10%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -1.29"
    Avoid: not owned. Analyst target 76.40 USD vs 36.96 USD (+107%, 10 analysts); de-biased α +9.3% vs CAPM hurdle 14.0%. Downtrend -33% vs 200-day avg; 12-1 mom -1%; RSI 51. Quality z -1.00 (ROE 9%).

??? failure "SMIC (0981.HK) — 🔴🔴 Strong Sell, score -1.47"
    Avoid: not owned. Analyst target 95.99 HKD vs 54.10 HKD (+77%, 21 analysts); de-biased α +3.5% vs CAPM hurdle 7.3%. Downtrend -16% vs 200-day avg; 12-1 mom -37%; RSI 58. Quality z -0.99 (ROE 3%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 111 | 732.00 USD | $81,252 | 9.7% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 195,000 KRW | $67,236 | 8.0% | Strong Buy |
| TSM | TSMC | 127 | 378.01 USD | $48,007 | 5.7% | Hold |
| NVDA | NVIDIA | 257 | 156.63 USD | $40,255 | 4.8% | Strong Buy |
| 000660.KS | SK hynix | 41 | 1,283,000 KRW | $39,602 | 4.7% | Strong Buy |
| LRCX | Lam Research | 136 | 207.19 USD | $28,178 | 3.4% | Hold |
| MRVL | Marvell Technology | 171 | 153.83 USD | $26,305 | 3.1% | Strong Buy |
| IFX.DE | Infineon Technologies | 478 | 45.51 EUR | $23,625 | 2.8% | Buy |
| ASX | ASE Technology | 664 | 35.31 USD | $23,443 | 2.8% | Buy |
| KLAC | KLA Corp | 150 | 152.68 USD | $22,902 | 2.7% | Hold |
| AMAT | Applied Materials | 58 | 345.55 USD | $20,042 | 2.4% | Buy |
| 6857.T | Advantest | 100 | 27,725 JPY | $17,198 | 2.1% | Buy |
| ASML | ASML Holding | 12 | 1,332.04 USD | $15,984 | 1.9% | Hold |

## Recent paper trades

| Time | Action | Ticker | Qty | Price (local) | Value (USD) |
|---|---|---|---|---|---|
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
| 2026-11-16 20:30 UTC | ADD | ASX | 231 | 32.86 | $7,591 |
| 2026-11-16 20:30 UTC | ADD | INTC | 78 | 55.61 | $4,338 |
| 2026-11-16 20:30 UTC | TRIM | NVDA | -69 | 155.52 | $10,731 |

## How the signals are built

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 56.3%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
