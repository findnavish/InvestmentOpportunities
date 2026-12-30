---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-30 15:12 UTC (Wed Dec 30, 10:12 AM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🟢 open (Wed 10:12) · Tokyo 🔴 closed (Thu 00:12) · Korea 🔴 closed (Thu 00:12) · Hong Kong 🔴 closed (Wed 23:12) · Xetra 🟢 open (Wed 16:12) · Euronext Amsterdam 🟢 open (Wed 16:12)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$807,669** | $321,711 (40%) | $485,958 (60%) | -19.23% | -75.24% | 🔴 Risk-off (-14.4%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $807,669), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| ADD | **NVDA**<br><small>NVIDIA</small> | 147 | 138.36 USD | $20,339 | Executed (paper) | analyst α +0.85 · momentum -0.53 |
| TRIM | **SK hynix**<br><small>000660.KS</small> | 12 | 1,120,000 KRW | $10,075 | Queued · Korea closed | momentum +0.41 · quality +0.33 · ⚠️ cycle-peak P/E, high σ(e) |
| TRIM | **MRVL**<br><small>Marvell Technology</small> | 30 | 159.99 USD | $4,800 | Executed (paper) | momentum +0.20 · analyst α +0.19 · ⚠️ rich valuation |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +3.01 | **MU**<br><small>Micron Technology</small> | 711.39 USD | +114% | +10.2% | +135% | -13% | 45 | +0.12 | 8.1% → 10.0% | – | momentum +0.53 · analyst α +0.48 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.77 | **SK hynix**<br><small>000660.KS</small> | 1,120,000 KRW | – | +0.0% | +129% | -27% | 42 | +0.62 | 7.2% → 5.9% | TRIM 12 | momentum +0.41 · quality +0.33 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +1.15 | **AMAT**<br><small>Applied Materials</small> | 294.25 USD | +117% | +11.8% | +27% | -33% | 41 | +0.03 | 5.2% → 5.4% | – | analyst α +0.55 · trend -0.16 |
| 🟢🟢 Strong Buy | +1.08 | **NVDA**<br><small>NVIDIA</small> | 138.36 USD | +137% | +16.1% | -19% | -30% | 45 | +0.47 | 5.9% → 5.9% | ADD 147 | analyst α +0.85 · momentum -0.53 |
| 🟢🟢 Strong Buy | +0.83 | **MRVL**<br><small>Marvell Technology</small> | 159.99 USD | +84% | +2.7% | +69% | -19% | 49 | -0.12 | 3.0% → 3.0% | TRIM 30 | momentum +0.20 · analyst α +0.19 · ⚠️ rich valuation |
| 🟢 Buy | +0.57 | **Advantest**<br><small>6857.T</small> | 27,255 JPY | +57% | -3.9% | +47% | -8% | 48 | +0.33 | 2.1% → 2.1% | – | quality +0.16 · analyst α -0.15 · ⚠️ rich valuation |
| 🟢 Buy | +0.51 | **TSM**<br><small>TSMC</small> | 345.73 USD | +60% | -2.3% | +22% | -14% | 47 | +0.58 | 3.8% → 3.4% | – | quality +0.28 · analyst α -0.12 |
| 🟢 Buy | +0.31 | **Tokyo Electron**<br><small>8035.T</small> | 8,117 JPY | +88% | +4.4% | +41% | -22% | 45 | -0.28 | 1.9% → 1.5% | – | analyst α +0.23 · quality -0.18 |
| 🟢 Buy | +0.27 | **KLAC**<br><small>KLA Corp</small> | 138.66 USD | +69% | -0.2% | +16% | -23% | 46 | +0.51 | 1.6% → 1.4% | – | quality +0.24 · momentum -0.05 |
| ⚪ Hold | +0.23 | **LRCX**<br><small>Lam Research</small> | 177.88 USD | +111% | +9.9% | +13% | -36% | 42 | +0.02 | 2.0% → 2.0% | – | analyst α +0.41 · trend -0.25 |
| ⚪ Hold | +0.19 | **ASX**<br><small>ASE Technology</small> | 31.03 USD | +64% | -0.7% | +110% | -13% | 45 | -0.68 | 1.3% → 1.3% | – | momentum +0.35 · quality -0.28 · ⚠️ rich valuation |
| ⚪ Hold | +0.13 | **Samsung**<br><small>005930.KS</small> | 175,800 KRW | – | +0.0% | +82% | -26% | 43 | -0.26 | 7.5% → 7.5% | – | momentum +0.26 · quality -0.16 · ⚠️ cycle-peak P/E |
| ⚪ Hold | +0.05 | **ASML**<br><small>ASML Holding</small> | 1,378.44 USD | +52% | -4.6% | +24% | -13% | 50 | +0.42 | 1.9% → 1.9% | – | analyst α -0.23 · quality +0.18 |
| ⚪ Hold | +0.03 | **INTC**<br><small>Intel</small> | 57.85 USD | +101% | +7.1% | +61% | -35% | 48 | -0.62 | 2.0% → 2.0% | – | analyst α +0.31 · quality -0.24 · ⚠️ rich valuation, high σ(e) |
| ⚪ Hold | -0.06 | **Infineon**<br><small>IFX.DE</small> | 49.44 EUR | +75% | +0.8% | +10% | -15% | 56 | -0.04 | 4.6% → 4.6% | – | momentum -0.10 · analyst α +0.08 |
| ⚪ Hold | -0.15 | **TER**<br><small>Teradyne</small> | 220.63 USD | +102% | +7.9% | +20% | -35% | 44 | -0.31 | 0.0% → 0.0% | – | analyst α +0.36 · quality -0.21 |
| ⚪ Hold | -0.18 | **AMD**<br><small>Advanced Micro Devices</small> | 483.90 USD | +28% | -11.4% | +98% | +5% | 52 | -0.15 | 2.2% → 2.2% | – | analyst α -0.48 · momentum +0.30 |
| ⚪ Hold | -0.18 | **ASMI**<br><small>ASM.AS</small> | 623.00 EUR | +81% | +2.4% | +2% | -22% | 45 | -0.10 | 0.0% → 0.0% | – | analyst α +0.15 · momentum -0.14 |
| ⚪ Hold | -0.21 | **Disco**<br><small>6146.T</small> | 46,500 JPY | +76% | +1.6% | -2% | -24% | 52 | +0.06 | 0.0% → 0.0% | – | momentum -0.20 · analyst α +0.12 |
| ⚪ Hold | -0.23 | **GFS**<br><small>GlobalFoundries</small> | 38.25 USD | +99% | +6.9% | +7% | -29% | 49 | -0.21 | 0.0% → 0.0% | – | analyst α +0.27 · quality -0.13 |
| 🔴 Sell | -0.28 | **ARM**<br><small>Arm Holdings</small> | 178.90 USD | +61% | -4.3% | +55% | -26% | 49 | +0.04 | 0.0% → 0.0% | – | analyst α -0.19 · momentum +0.12 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.42 | **QCOM**<br><small>Qualcomm</small> | 162.39 USD | +20% | -12.3% | -0% | -6% | 49 | +0.70 | 0.0% → 0.0% | – | analyst α -0.55 · quality +0.43 |
| 🔴 Sell | -0.57 | **SMIC**<br><small>0981.HK</small> | 42.56 HKD | +126% | +14.9% | -14% | -32% | 32 | -0.99 | 0.0% → 0.0% | – | analyst α +0.66 · momentum -0.41 |
| 🔴 Sell | -0.63 | **AVGO**<br><small>Broadcom</small> | 399.14 USD | +33% | -9.0% | -7% | +8% | 65 | +0.26 | 0.0% → 0.0% | – | analyst α -0.41 · trend +0.32 |
| 🔴 Sell | -0.72 | **Shin-Etsu**<br><small>4063.T</small> | 5,591 JPY | +39% | -7.3% | +29% | -12% | 49 | -0.20 | 0.0% → 0.0% | – | analyst α -0.31 · quality -0.11 |
| 🔴 Sell | -0.74 | **ENTG**<br><small>Entegris</small> | 144.34 USD | +20% | -12.4% | +71% | +1% | 49 | -0.02 | 0.0% → 0.0% | – | analyst α -0.66 · momentum +0.23 |
| 🔴🔴 Strong Sell | -0.90 | **TXN**<br><small>Texas Instruments</small> | 290.64 USD | +12% | -14.0% | +65% | +6% | 52 | +0.24 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.25 |
| 🔴🔴 Strong Sell | -0.90 | **CDNS**<br><small>Cadence Design Systems</small> | 275.11 USD | +47% | -5.3% | -3% | -16% | 37 | +0.31 | 0.0% → 0.0% | – | analyst α -0.27 · momentum -0.23 |
| 🔴🔴 Strong Sell | -1.25 | **SNPS**<br><small>Synopsys</small> | 417.72 USD | +36% | -8.2% | -11% | -5% | 43 | +0.14 | 0.0% → 0.0% | – | analyst α -0.36 · momentum -0.35 |
| 🔴🔴 Strong Sell | -2.71 | **AMKR**<br><small>Amkor Technology</small> | 30.22 USD | – | +0.0% | -11% | -44% | 43 | -1.00 | 0.0% → 0.0% | – | quality -0.43 · trend -0.32 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +3.01"
    Within rebalance band of target 10.0%: no trade. Analyst target 1,520.02 USD vs 711.39 USD (+114%, 46 analysts); de-biased α +10.2% vs CAPM hurdle 14.0%. Downtrend -13% vs 200-day avg; 12-1 mom +135%; RSI 45. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +1.77"
    **TRIM 12 sh** → target 5.9% of NAV (sized ∝ score ÷ σ(e), cap 10%). No reliable analyst target: α set to 0. Downtrend -27% vs 200-day avg; 12-1 mom +129%; RSI 42. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +1.15"
    Within rebalance band of target 5.4%: no trade. Analyst target 638.94 USD vs 294.25 USD (+117%, 36 analysts); de-biased α +11.8% vs CAPM hurdle 11.6%. Downtrend -33% vs 200-day avg; 12-1 mom +27%; RSI 41. Quality z +0.03 (ROE 36%).

??? success "NVDA (NVDA) — 🟢🟢 Strong Buy, score +1.08"
    **ADD 147 sh** → target 5.9% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 327.70 USD vs 138.36 USD (+137%, 59 analysts); de-biased α +16.1% vs CAPM hurdle 13.9%. Downtrend -30% vs 200-day avg; 12-1 mom -19%; RSI 45. Quality z +0.47 (ROE 101%).

??? success "MRVL (MRVL) — 🟢🟢 Strong Buy, score +0.83"
    **TRIM 30 sh** → target 3.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 293.88 USD vs 159.99 USD (+84%, 43 analysts); de-biased α +2.7% vs CAPM hurdle 14.1%. Downtrend -19% vs 200-day avg; 12-1 mom +69%; RSI 49. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "Advantest (6857.T) — 🟢 Buy, score +0.57"
    Within rebalance band of target 2.1%: no trade. Analyst target 42,686 JPY vs 27,255 JPY (+57%, 21 analysts); de-biased α -3.9% vs CAPM hurdle 13.4%. Downtrend -8% vs 200-day avg; 12-1 mom +47%; RSI 48. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? success "TSM (TSM) — 🟢 Buy, score +0.51"
    Within rebalance band of target 3.4%: no trade. Analyst target 552.26 USD vs 345.73 USD (+60%, 20 analysts); de-biased α -2.3% vs CAPM hurdle 10.8%. Downtrend -14% vs 200-day avg; 12-1 mom +22%; RSI 47. Quality z +0.58 (ROE 35%).

??? success "Tokyo Electron (8035.T) — 🟢 Buy, score +0.31"
    Within rebalance band of target 1.5%: no trade. Analyst target 15,275 JPY vs 8,117 JPY (+88%, 23 analysts); de-biased α +4.4% vs CAPM hurdle 12.8%. Downtrend -22% vs 200-day avg; 12-1 mom +41%; RSI 45. Quality z -0.28 (ROE 29%).

??? success "KLAC (KLAC) — 🟢 Buy, score +0.27"
    Within rebalance band of target 1.4%: no trade. Analyst target 233.77 USD vs 138.66 USD (+69%, 26 analysts); de-biased α -0.2% vs CAPM hurdle 11.1%. Downtrend -23% vs 200-day avg; 12-1 mom +16%; RSI 46. Quality z +0.51 (ROE 87%).

??? note "LRCX (LRCX) — ⚪ Hold, score +0.23"
    Hold zone: keep any existing position, no new money. Analyst target 375.06 USD vs 177.88 USD (+111%, 31 analysts); de-biased α +9.9% vs CAPM hurdle 12.6%. Downtrend -36% vs 200-day avg; 12-1 mom +13%; RSI 42. Quality z +0.02 (ROE 65%).

??? note "ASX (ASX) — ⚪ Hold, score +0.19"
    Hold zone: keep any existing position, no new money. Analyst target 51.00 USD vs 31.03 USD (+64%, 1 analysts); de-biased α -0.7% vs CAPM hurdle 11.9%. Downtrend -13% vs 200-day avg; 12-1 mom +110%; RSI 45. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? note "Samsung (005930.KS) — ⚪ Hold, score +0.13"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -26% vs 200-day avg; 12-1 mom +82%; RSI 43. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? note "ASML (ASML) — ⚪ Hold, score +0.05"
    Hold zone: keep any existing position, no new money. Analyst target 2,096.77 USD vs 1,378.44 USD (+52%, 16 analysts); de-biased α -4.6% vs CAPM hurdle 12.3%. Downtrend -13% vs 200-day avg; 12-1 mom +24%; RSI 50. Quality z +0.42 (ROE 50%).

??? note "INTC (INTC) — ⚪ Hold, score +0.03"
    Hold zone: keep any existing position, no new money. Analyst target 116.37 USD vs 57.85 USD (+101%, 43 analysts); de-biased α +7.1% vs CAPM hurdle 14.0%. Downtrend -35% vs 200-day avg; 12-1 mom +61%; RSI 48. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? note "Infineon (IFX.DE) — ⚪ Hold, score -0.06"
    Hold zone: keep any existing position, no new money. Analyst target 86.74 EUR vs 49.44 EUR (+75%, 23 analysts); de-biased α +0.8% vs CAPM hurdle 14.1%. Downtrend -15% vs 200-day avg; 12-1 mom +10%; RSI 56. Quality z -0.04 (ROE 6%).

??? note "TER (TER) — ⚪ Hold, score -0.15"
    Hold zone: not owned, no entry. Analyst target 446.47 USD vs 220.63 USD (+102%, 15 analysts); de-biased α +7.9% vs CAPM hurdle 12.3%. Downtrend -35% vs 200-day avg; 12-1 mom +20%; RSI 44. Quality z -0.31 (ROE 20%).

??? note "AMD (AMD) — ⚪ Hold, score -0.18"
    Hold zone: keep any existing position, no new money. Analyst target 619.51 USD vs 483.90 USD (+28%, 50 analysts); de-biased α -11.4% vs CAPM hurdle 14.9%. Uptrend +5% vs 200-day avg; 12-1 mom +98%; RSI 52. Quality z -0.15 (ROE 7%).

??? note "ASMI (ASM.AS) — ⚪ Hold, score -0.18"
    Hold zone: not owned, no entry. Analyst target 1,128.53 EUR vs 623.00 EUR (+81%, 19 analysts); de-biased α +2.4% vs CAPM hurdle 13.2%. Downtrend -22% vs 200-day avg; 12-1 mom +2%; RSI 45. Quality z -0.10 (ROE 19%).

??? note "Disco (6146.T) — ⚪ Hold, score -0.21"
    Hold zone: not owned, no entry. Analyst target 81,730 JPY vs 46,500 JPY (+76%, 20 analysts); de-biased α +1.6% vs CAPM hurdle 11.5%. Downtrend -24% vs 200-day avg; 12-1 mom -2%; RSI 52. Quality z +0.06 (ROE 25%).

??? note "GFS (GFS) — ⚪ Hold, score -0.23"
    Hold zone: not owned, no entry. Analyst target 76.00 USD vs 38.25 USD (+99%, 22 analysts); de-biased α +6.9% vs CAPM hurdle 12.4%. Downtrend -29% vs 200-day avg; 12-1 mom +7%; RSI 49. Quality z -0.21 (ROE 8%).

??? failure "ARM (ARM) — 🔴 Sell, score -0.28"
    Avoid: not owned. Analyst target 288.70 USD vs 178.90 USD (+61%, 40 analysts); de-biased α -4.3% vs CAPM hurdle 19.6%. Downtrend -26% vs 200-day avg; 12-1 mom +55%; RSI 49. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "QCOM (QCOM) — 🔴 Sell, score -0.42"
    Avoid: not owned. Analyst target 194.13 USD vs 162.39 USD (+20%, 30 analysts); de-biased α -12.3% vs CAPM hurdle 11.9%. Downtrend -6% vs 200-day avg; 12-1 mom -0%; RSI 49. Quality z +0.70 (ROE 23%).

??? failure "SMIC (0981.HK) — 🔴 Sell, score -0.57"
    Avoid: not owned. Analyst target 95.99 HKD vs 42.56 HKD (+126%, 21 analysts); de-biased α +14.9% vs CAPM hurdle 7.3%. Downtrend -32% vs 200-day avg; 12-1 mom -14%; RSI 32. Quality z -0.99 (ROE 3%).

??? failure "AVGO (AVGO) — 🔴 Sell, score -0.63"
    Avoid: not owned. Analyst target 531.31 USD vs 399.14 USD (+33%, 47 analysts); de-biased α -9.0% vs CAPM hurdle 11.2%. Uptrend +8% vs 200-day avg; 12-1 mom -7%; RSI 65. Quality z +0.26 (ROE 31%).

??? failure "Shin-Etsu (4063.T) — 🔴 Sell, score -0.72"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,591 JPY (+39%, 17 analysts); de-biased α -7.3% vs CAPM hurdle 10.8%. Downtrend -12% vs 200-day avg; 12-1 mom +29%; RSI 49. Quality z -0.20 (ROE 10%).

??? failure "ENTG (ENTG) — 🔴 Sell, score -0.74"
    Avoid: not owned. Analyst target 173.36 USD vs 144.34 USD (+20%, 11 analysts); de-biased α -12.4% vs CAPM hurdle 11.0%. Uptrend +1% vs 200-day avg; 12-1 mom +71%; RSI 49. Quality z -0.02 (ROE 6%).

??? failure "TXN (TXN) — 🔴🔴 Strong Sell, score -0.90"
    Avoid: not owned. Analyst target 324.71 USD vs 290.64 USD (+12%, 31 analysts); de-biased α -14.0% vs CAPM hurdle 10.8%. Uptrend +6% vs 200-day avg; 12-1 mom +65%; RSI 52. Quality z +0.24 (ROE 30%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -0.90"
    Avoid: not owned. Analyst target 405.47 USD vs 275.11 USD (+47%, 26 analysts); de-biased α -5.3% vs CAPM hurdle 10.0%. Downtrend -16% vs 200-day avg; 12-1 mom -3%; RSI 37. Quality z +0.31 (ROE 22%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -1.25"
    Avoid: not owned. Analyst target 569.78 USD vs 417.72 USD (+36%, 26 analysts); de-biased α -8.2% vs CAPM hurdle 10.3%. Downtrend -5% vs 200-day avg; 12-1 mom -11%; RSI 43. Quality z +0.14 (ROE 7%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -2.71"
    Avoid: not owned. No reliable analyst target: α set to 0. Downtrend -44% vs 200-day avg; 12-1 mom -11%; RSI 43. Quality z -1.00 (ROE 9%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 92 | 711.39 USD | $65,448 | 8.1% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 175,800 KRW | $60,354 | 7.5% | Hold |
| 000660.KS | SK hynix | 69 | 1,120,000 KRW | $57,928 | 7.2% | Strong Buy |
| NVDA | NVIDIA | 346 | 138.36 USD | $47,873 | 5.9% | Strong Buy |
| AMAT | Applied Materials | 142 | 294.25 USD | $41,784 | 5.2% | Strong Buy |
| IFX.DE | Infineon Technologies | 706 | 49.44 EUR | $37,046 | 4.6% | Hold |
| TSM | TSMC | 89 | 345.73 USD | $30,770 | 3.8% | Buy |
| MRVL | Marvell Technology | 150 | 159.99 USD | $23,999 | 3.0% | Strong Buy |
| AMD | Advanced Micro Devices | 37 | 483.90 USD | $17,904 | 2.2% | Hold |
| 6857.T | Advantest | 100 | 27,255 JPY | $16,787 | 2.1% | Buy |
| LRCX | Lam Research | 93 | 177.88 USD | $16,543 | 2.0% | Hold |
| INTC | Intel | 285 | 57.85 USD | $16,487 | 2.0% | Hold |
| ASML | ASML Holding | 11 | 1,378.44 USD | $15,163 | 1.9% | Hold |
| 8035.T | Tokyo Electron | 300 | 8,117 JPY | $14,998 | 1.9% | Buy |
| KLAC | KLA Corp | 92 | 138.66 USD | $12,757 | 1.6% | Buy |
| ASX | ASE Technology | 326 | 31.03 USD | $10,117 | 1.3% | Hold |

## Recent paper trades

| Time | Action | Ticker | Qty | Price (local) | Value (USD) |
|---|---|---|---|---|---|
| 2026-12-30 15:12 UTC | ADD | NVDA | 147 | 138.36 | $20,339 |
| 2026-12-30 15:12 UTC | TRIM | MRVL | -30 | 160.00 | $4,800 |
| 2026-12-29 18:03 UTC | ADD | MRVL | 37 | 159.59 | $5,905 |
| 2026-12-29 18:03 UTC | TRIM | ASML | -4 | 1,380.64 | $5,523 |
| 2026-12-29 18:03 UTC | TRIM | NVDA | -188 | 140.05 | $26,329 |
| 2026-12-29 01:55 UTC | ADD | 000660.KS | 21 | 1,165,000.00 | $18,347 |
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

## How the signals are built

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 58.8%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
