---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-29 23:40 UTC (Tue Dec 29, 06:40 PM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🔴 closed (Tue 18:40) · Tokyo 🔴 closed (Wed 08:40) · Korea 🔴 closed (Wed 08:40) · Hong Kong 🔴 closed (Wed 07:40) · Xetra 🔴 closed (Wed 00:40) · Euronext Amsterdam 🔴 closed (Wed 00:40)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$811,942** | $337,263 (42%) | $474,680 (58%) | -18.81% | -75.25% | 🔴 Risk-off (-14.3%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $811,942), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| – | No trades this hour | | | | | All positions are within their rebalance bands. |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +2.75 | **MU**<br><small>Micron Technology</small> | 712.35 USD | +113% | +10.2% | +127% | -12% | 45 | +0.12 | 8.1% → 9.8% | – | analyst α +0.48 · momentum +0.41 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +2.15 | **SK hynix**<br><small>000660.KS</small> | 1,155,000 KRW | – | +0.0% | +129% | -25% | 45 | +0.62 | 7.4% → 7.4% | – | momentum +0.53 · quality +0.33 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +1.16 | **AMAT**<br><small>Applied Materials</small> | 298.03 USD | +114% | +11.1% | +24% | -32% | 42 | +0.03 | 5.2% → 5.7% | – | analyst α +0.55 · trend -0.14 |
| 🟢🟢 Strong Buy | +0.92 | **MRVL**<br><small>Marvell Technology</small> | 159.68 USD | +84% | +2.9% | +63% | -19% | 49 | -0.12 | 3.5% → 3.4% | – | momentum +0.23 · analyst α +0.19 · ⚠️ rich valuation |
| 🟢 Buy | +0.62 | **NVDA**<br><small>NVIDIA</small> | 140.10 USD | +134% | +15.4% | -21% | -29% | 46 | +0.47 | 3.4% → 3.5% | – | analyst α +0.66 · momentum -0.53 |
| 🟢 Buy | +0.58 | **Advantest**<br><small>6857.T</small> | 27,200 JPY | +57% | -3.7% | +45% | -8% | 48 | +0.33 | 2.1% → 2.2% | – | quality +0.16 · analyst α -0.15 · ⚠️ rich valuation |
| 🟢 Buy | +0.51 | **TSM**<br><small>TSMC</small> | 342.54 USD | +61% | -1.9% | +18% | -14% | 45 | +0.58 | 3.8% → 3.5% | – | quality +0.28 · analyst α -0.12 |
| 🟢 Buy | +0.35 | **LRCX**<br><small>Lam Research</small> | 181.32 USD | +107% | +9.0% | +9% | -35% | 43 | +0.02 | 2.1% → 1.9% | – | analyst α +0.41 · trend -0.18 |
| 🟢 Buy | +0.31 | **Tokyo Electron**<br><small>8035.T</small> | 8,193 JPY | +86% | +4.0% | +41% | -21% | 47 | -0.28 | 1.9% → 1.5% | – | analyst α +0.23 · quality -0.18 |
| ⚪ Hold | +0.22 | **KLAC**<br><small>KLA Corp</small> | 139.49 USD | +68% | -0.4% | +11% | -23% | 47 | +0.51 | 1.6% → 1.6% | – | quality +0.24 · momentum -0.07 |
| ⚪ Hold | +0.16 | **Samsung**<br><small>005930.KS</small> | 180,400 KRW | – | +0.0% | +82% | -25% | 46 | -0.26 | 7.6% → 7.6% | – | momentum +0.26 · quality -0.16 · ⚠️ cycle-peak P/E |
| ⚪ Hold | +0.15 | **ASX**<br><small>ASE Technology</small> | 30.83 USD | +65% | -0.5% | +101% | -13% | 45 | -0.68 | 1.2% → 1.2% | – | momentum +0.35 · quality -0.28 · ⚠️ rich valuation |
| ⚪ Hold | +0.11 | **ASML**<br><small>ASML Holding</small> | 1,376.25 USD | +52% | -4.5% | +24% | -13% | 50 | +0.42 | 1.9% → 1.9% | – | analyst α -0.23 · quality +0.18 |
| ⚪ Hold | +0.06 | **Infineon**<br><small>IFX.DE</small> | 49.31 EUR | +76% | +0.9% | +12% | -15% | 56 | -0.04 | 4.6% → 4.6% | – | analyst α +0.08 · momentum -0.05 |
| ⚪ Hold | -0.01 | **INTC**<br><small>Intel</small> | 57.53 USD | +102% | +7.4% | +59% | -35% | 47 | -0.62 | 2.0% → 2.0% | – | analyst α +0.31 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| ⚪ Hold | -0.12 | **ASMI**<br><small>ASM.AS</small> | 626.80 EUR | +80% | +2.1% | +8% | -22% | 46 | -0.10 | 0.0% → 0.0% | – | analyst α +0.15 · momentum -0.12 |
| ⚪ Hold | -0.12 | **SMIC**<br><small>0981.HK</small> | 42.12 HKD | +128% | +15.5% | -17% | -33% | 30 | -0.99 | 0.0% → 0.0% | – | analyst α +0.85 · momentum -0.41 |
| ⚪ Hold | -0.18 | **AMD**<br><small>Advanced Micro Devices</small> | 477.06 USD | +30% | -10.9% | +97% | +3% | 51 | -0.15 | 2.2% → 2.2% | – | analyst α -0.48 · momentum +0.30 |
| ⚪ Hold | -0.21 | **Disco**<br><small>6146.T</small> | 46,660 JPY | +75% | +1.5% | -5% | -24% | 52 | +0.06 | 0.0% → 0.0% | – | momentum -0.20 · analyst α +0.12 |
| ⚪ Hold | -0.23 | **TER**<br><small>Teradyne</small> | 220.38 USD | +103% | +8.0% | +12% | -35% | 44 | -0.31 | 0.0% → 0.0% | – | analyst α +0.36 · trend -0.21 |
| 🔴 Sell | -0.34 | **GFS**<br><small>GlobalFoundries</small> | 37.99 USD | +100% | +7.3% | +6% | -29% | 48 | -0.21 | 0.0% → 0.0% | – | analyst α +0.27 · momentum -0.14 |
| 🔴 Sell | -0.35 | **ARM**<br><small>Arm Holdings</small> | 179.76 USD | +61% | -4.4% | +56% | -25% | 50 | +0.04 | 0.0% → 0.0% | – | analyst α -0.19 · momentum +0.12 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.64 | **AVGO**<br><small>Broadcom</small> | 398.09 USD | +33% | -8.9% | -11% | +8% | 65 | +0.26 | 0.0% → 0.0% | – | analyst α -0.41 · trend +0.32 |
| 🔴 Sell | -0.68 | **ENTG**<br><small>Entegris</small> | 143.66 USD | +21% | -12.1% | +58% | +1% | 48 | -0.02 | 0.0% → 0.0% | – | analyst α -0.55 · trend +0.18 |
| 🔴 Sell | -0.71 | **QCOM**<br><small>Qualcomm</small> | 163.09 USD | +19% | -12.4% | +4% | -5% | 50 | +0.70 | 0.0% → 0.0% | – | analyst α -0.66 · quality +0.43 |
| 🔴 Sell | -0.73 | **Shin-Etsu**<br><small>4063.T</small> | 5,579 JPY | +39% | -7.1% | +29% | -12% | 48 | -0.20 | 0.0% → 0.0% | – | analyst α -0.31 · quality -0.11 |
| 🔴🔴 Strong Sell | -0.83 | **TXN**<br><small>Texas Instruments</small> | 292.00 USD | +11% | -14.1% | +63% | +7% | 53 | +0.24 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.25 |
| 🔴🔴 Strong Sell | -0.91 | **CDNS**<br><small>Cadence Design Systems</small> | 279.03 USD | +45% | -5.8% | -5% | -15% | 39 | +0.31 | 0.0% → 0.0% | – | analyst α -0.27 · momentum -0.23 |
| 🔴🔴 Strong Sell | -1.14 | **SNPS**<br><small>Synopsys</small> | 419.48 USD | +36% | -8.3% | -12% | -5% | 44 | +0.14 | 0.0% → 0.0% | – | analyst α -0.36 · momentum -0.30 |
| 🔴🔴 Strong Sell | -2.86 | **AMKR**<br><small>Amkor Technology</small> | 30.23 USD | – | +0.0% | -15% | -44% | 43 | -1.00 | 0.0% → 0.0% | – | quality -0.43 · momentum -0.35 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +2.75"
    Within rebalance band of target 9.8%: no trade. Analyst target 1,520.02 USD vs 712.35 USD (+113%, 46 analysts); de-biased α +10.2% vs CAPM hurdle 14.0%. Downtrend -12% vs 200-day avg; 12-1 mom +127%; RSI 45. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +2.15"
    Within rebalance band of target 7.4%: no trade. No reliable analyst target: α set to 0. Downtrend -25% vs 200-day avg; 12-1 mom +129%; RSI 45. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +1.16"
    Within rebalance band of target 5.7%: no trade. Analyst target 638.94 USD vs 298.03 USD (+114%, 36 analysts); de-biased α +11.1% vs CAPM hurdle 11.6%. Downtrend -32% vs 200-day avg; 12-1 mom +24%; RSI 42. Quality z +0.03 (ROE 36%).

??? success "MRVL (MRVL) — 🟢🟢 Strong Buy, score +0.92"
    Within rebalance band of target 3.4%: no trade. Analyst target 293.88 USD vs 159.68 USD (+84%, 43 analysts); de-biased α +2.9% vs CAPM hurdle 14.1%. Downtrend -19% vs 200-day avg; 12-1 mom +63%; RSI 49. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "NVDA (NVDA) — 🟢 Buy, score +0.62"
    Within rebalance band of target 3.5%: no trade. Analyst target 327.70 USD vs 140.10 USD (+134%, 59 analysts); de-biased α +15.4% vs CAPM hurdle 13.9%. Downtrend -29% vs 200-day avg; 12-1 mom -21%; RSI 46. Quality z +0.47 (ROE 101%).

??? success "Advantest (6857.T) — 🟢 Buy, score +0.58"
    Within rebalance band of target 2.2%: no trade. Analyst target 42,686 JPY vs 27,200 JPY (+57%, 21 analysts); de-biased α -3.7% vs CAPM hurdle 13.4%. Downtrend -8% vs 200-day avg; 12-1 mom +45%; RSI 48. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? success "TSM (TSM) — 🟢 Buy, score +0.51"
    Within rebalance band of target 3.5%: no trade. Analyst target 552.26 USD vs 342.54 USD (+61%, 20 analysts); de-biased α -1.9% vs CAPM hurdle 10.8%. Downtrend -14% vs 200-day avg; 12-1 mom +18%; RSI 45. Quality z +0.58 (ROE 35%).

??? success "LRCX (LRCX) — 🟢 Buy, score +0.35"
    Within rebalance band of target 1.9%: no trade. Analyst target 375.06 USD vs 181.32 USD (+107%, 31 analysts); de-biased α +9.0% vs CAPM hurdle 12.6%. Downtrend -35% vs 200-day avg; 12-1 mom +9%; RSI 43. Quality z +0.02 (ROE 65%).

??? success "Tokyo Electron (8035.T) — 🟢 Buy, score +0.31"
    Within rebalance band of target 1.5%: no trade. Analyst target 15,275 JPY vs 8,193 JPY (+86%, 23 analysts); de-biased α +4.0% vs CAPM hurdle 12.8%. Downtrend -21% vs 200-day avg; 12-1 mom +41%; RSI 47. Quality z -0.28 (ROE 29%).

??? note "KLAC (KLAC) — ⚪ Hold, score +0.22"
    Hold zone: keep any existing position, no new money. Analyst target 233.77 USD vs 139.49 USD (+68%, 26 analysts); de-biased α -0.4% vs CAPM hurdle 11.1%. Downtrend -23% vs 200-day avg; 12-1 mom +11%; RSI 47. Quality z +0.51 (ROE 87%).

??? note "Samsung (005930.KS) — ⚪ Hold, score +0.16"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -25% vs 200-day avg; 12-1 mom +82%; RSI 46. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? note "ASX (ASX) — ⚪ Hold, score +0.15"
    Hold zone: keep any existing position, no new money. Analyst target 51.00 USD vs 30.83 USD (+65%, 1 analysts); de-biased α -0.5% vs CAPM hurdle 11.9%. Downtrend -13% vs 200-day avg; 12-1 mom +101%; RSI 45. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? note "ASML (ASML) — ⚪ Hold, score +0.11"
    Hold zone: keep any existing position, no new money. Analyst target 2,096.77 USD vs 1,376.25 USD (+52%, 16 analysts); de-biased α -4.5% vs CAPM hurdle 12.3%. Downtrend -13% vs 200-day avg; 12-1 mom +24%; RSI 50. Quality z +0.42 (ROE 50%).

??? note "Infineon (IFX.DE) — ⚪ Hold, score +0.06"
    Hold zone: keep any existing position, no new money. Analyst target 86.74 EUR vs 49.31 EUR (+76%, 23 analysts); de-biased α +0.9% vs CAPM hurdle 14.1%. Downtrend -15% vs 200-day avg; 12-1 mom +12%; RSI 56. Quality z -0.04 (ROE 6%).

??? note "INTC (INTC) — ⚪ Hold, score -0.01"
    Hold zone: keep any existing position, no new money. Analyst target 116.37 USD vs 57.53 USD (+102%, 43 analysts); de-biased α +7.4% vs CAPM hurdle 14.0%. Downtrend -35% vs 200-day avg; 12-1 mom +59%; RSI 47. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? note "ASMI (ASM.AS) — ⚪ Hold, score -0.12"
    Hold zone: not owned, no entry. Analyst target 1,128.53 EUR vs 626.80 EUR (+80%, 19 analysts); de-biased α +2.1% vs CAPM hurdle 13.2%. Downtrend -22% vs 200-day avg; 12-1 mom +8%; RSI 46. Quality z -0.10 (ROE 19%).

??? note "SMIC (0981.HK) — ⚪ Hold, score -0.12"
    Hold zone: not owned, no entry. Analyst target 95.99 HKD vs 42.12 HKD (+128%, 21 analysts); de-biased α +15.5% vs CAPM hurdle 7.3%. Downtrend -33% vs 200-day avg; 12-1 mom -17%; RSI 30. Quality z -0.99 (ROE 3%).

??? note "AMD (AMD) — ⚪ Hold, score -0.18"
    Hold zone: keep any existing position, no new money. Analyst target 619.51 USD vs 477.06 USD (+30%, 50 analysts); de-biased α -10.9% vs CAPM hurdle 14.9%. Uptrend +3% vs 200-day avg; 12-1 mom +97%; RSI 51. Quality z -0.15 (ROE 7%).

??? note "Disco (6146.T) — ⚪ Hold, score -0.21"
    Hold zone: not owned, no entry. Analyst target 81,730 JPY vs 46,660 JPY (+75%, 20 analysts); de-biased α +1.5% vs CAPM hurdle 11.5%. Downtrend -24% vs 200-day avg; 12-1 mom -5%; RSI 52. Quality z +0.06 (ROE 25%).

??? note "TER (TER) — ⚪ Hold, score -0.23"
    Hold zone: not owned, no entry. Analyst target 446.47 USD vs 220.38 USD (+103%, 15 analysts); de-biased α +8.0% vs CAPM hurdle 12.3%. Downtrend -35% vs 200-day avg; 12-1 mom +12%; RSI 44. Quality z -0.31 (ROE 20%).

??? failure "GFS (GFS) — 🔴 Sell, score -0.34"
    Avoid: not owned. Analyst target 76.00 USD vs 37.99 USD (+100%, 22 analysts); de-biased α +7.3% vs CAPM hurdle 12.4%. Downtrend -29% vs 200-day avg; 12-1 mom +6%; RSI 48. Quality z -0.21 (ROE 8%).

??? failure "ARM (ARM) — 🔴 Sell, score -0.35"
    Avoid: not owned. Analyst target 288.70 USD vs 179.76 USD (+61%, 40 analysts); de-biased α -4.4% vs CAPM hurdle 19.6%. Downtrend -25% vs 200-day avg; 12-1 mom +56%; RSI 50. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "AVGO (AVGO) — 🔴 Sell, score -0.64"
    Avoid: not owned. Analyst target 531.31 USD vs 398.09 USD (+33%, 47 analysts); de-biased α -8.9% vs CAPM hurdle 11.2%. Uptrend +8% vs 200-day avg; 12-1 mom -11%; RSI 65. Quality z +0.26 (ROE 31%).

??? failure "ENTG (ENTG) — 🔴 Sell, score -0.68"
    Avoid: not owned. Analyst target 173.36 USD vs 143.66 USD (+21%, 11 analysts); de-biased α -12.1% vs CAPM hurdle 11.0%. Uptrend +1% vs 200-day avg; 12-1 mom +58%; RSI 48. Quality z -0.02 (ROE 6%).

??? failure "QCOM (QCOM) — 🔴 Sell, score -0.71"
    Avoid: not owned. Analyst target 194.13 USD vs 163.09 USD (+19%, 30 analysts); de-biased α -12.4% vs CAPM hurdle 11.9%. Downtrend -5% vs 200-day avg; 12-1 mom +4%; RSI 50. Quality z +0.70 (ROE 23%).

??? failure "Shin-Etsu (4063.T) — 🔴 Sell, score -0.73"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,579 JPY (+39%, 17 analysts); de-biased α -7.1% vs CAPM hurdle 10.8%. Downtrend -12% vs 200-day avg; 12-1 mom +29%; RSI 48. Quality z -0.20 (ROE 10%).

??? failure "TXN (TXN) — 🔴🔴 Strong Sell, score -0.83"
    Avoid: not owned. Analyst target 324.71 USD vs 292.00 USD (+11%, 31 analysts); de-biased α -14.1% vs CAPM hurdle 10.8%. Uptrend +7% vs 200-day avg; 12-1 mom +63%; RSI 53. Quality z +0.24 (ROE 30%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -0.91"
    Avoid: not owned. Analyst target 405.47 USD vs 279.03 USD (+45%, 26 analysts); de-biased α -5.8% vs CAPM hurdle 10.0%. Downtrend -15% vs 200-day avg; 12-1 mom -5%; RSI 39. Quality z +0.31 (ROE 22%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -1.14"
    Avoid: not owned. Analyst target 569.78 USD vs 419.48 USD (+36%, 26 analysts); de-biased α -8.3% vs CAPM hurdle 10.3%. Downtrend -5% vs 200-day avg; 12-1 mom -12%; RSI 44. Quality z +0.14 (ROE 7%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -2.86"
    Avoid: not owned. No reliable analyst target: α set to 0. Downtrend -44% vs 200-day avg; 12-1 mom -15%; RSI 43. Quality z -1.00 (ROE 9%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 92 | 712.35 USD | $65,536 | 8.1% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 180,400 KRW | $62,076 | 7.6% | Hold |
| 000660.KS | SK hynix | 69 | 1,155,000 KRW | $59,876 | 7.4% | Strong Buy |
| AMAT | Applied Materials | 142 | 298.03 USD | $42,320 | 5.2% | Strong Buy |
| IFX.DE | Infineon Technologies | 706 | 49.31 EUR | $37,011 | 4.6% | Hold |
| TSM | TSMC | 89 | 342.54 USD | $30,486 | 3.8% | Buy |
| MRVL | Marvell Technology | 180 | 159.68 USD | $28,742 | 3.5% | Strong Buy |
| NVDA | NVIDIA | 199 | 140.10 USD | $27,880 | 3.4% | Buy |
| AMD | Advanced Micro Devices | 37 | 477.06 USD | $17,651 | 2.2% | Hold |
| LRCX | Lam Research | 93 | 181.32 USD | $16,863 | 2.1% | Buy |
| 6857.T | Advantest | 100 | 27,200 JPY | $16,716 | 2.1% | Buy |
| INTC | Intel | 285 | 57.53 USD | $16,396 | 2.0% | Hold |
| ASML | ASML Holding | 11 | 1,376.25 USD | $15,139 | 1.9% | Hold |
| 8035.T | Tokyo Electron | 300 | 8,193 JPY | $15,105 | 1.9% | Buy |
| KLAC | KLA Corp | 92 | 139.49 USD | $12,833 | 1.6% | Hold |
| ASX | ASE Technology | 326 | 30.83 USD | $10,049 | 1.2% | Hold |

## Recent paper trades

| Time | Action | Ticker | Qty | Price (local) | Value (USD) |
|---|---|---|---|---|---|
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
| 2026-12-15 05:10 UTC | BUY (new) | 8035.T | 300 | 7,723.00 | $14,317 |
| 2026-12-15 05:10 UTC | TRIM | 000660.KS | -16 | 1,118,000.00 | $13,352 |

## How the signals are built

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 58.6%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
