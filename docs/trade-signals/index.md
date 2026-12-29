---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-29 18:03 UTC (Tue Dec 29, 01:03 PM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🟢 open (Tue 13:03) · Tokyo 🔴 closed (Wed 03:03) · Korea 🔴 closed (Wed 03:03) · Hong Kong 🔴 closed (Wed 02:03) · Xetra 🔴 closed (Tue 19:03) · Euronext Amsterdam 🔴 closed (Tue 19:03)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$812,977** | $337,263 (41%) | $475,715 (59%) | -18.70% | -75.16% | 🔴 Risk-off (-14.0%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $812,977), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| TRIM | **NVDA**<br><small>NVIDIA</small> | 188 | 140.05 USD | $26,329 | Executed (paper) | analyst α +0.66 · momentum -0.53 |
| ADD | **MRVL**<br><small>Marvell Technology</small> | 37 | 159.60 USD | $5,905 | Executed (paper) | momentum +0.23 · analyst α +0.19 · ⚠️ rich valuation |
| TRIM | **ASML**<br><small>ASML Holding</small> | 4 | 1,380.64 USD | $5,523 | Executed (paper) | analyst α -0.19 · quality +0.18 |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +3.06 | **MU**<br><small>Micron Technology</small> | 720.05 USD | +111% | +9.7% | +127% | -11% | 46 | +0.12 | 8.1% → 10.0% | – | momentum +0.53 · analyst α +0.48 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.75 | **SK hynix**<br><small>000660.KS</small> | 1,155,000 KRW | – | +0.0% | +114% | -25% | 45 | +0.62 | 7.4% → 6.4% | – | momentum +0.41 · quality +0.33 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +1.20 | **AMAT**<br><small>Applied Materials</small> | 298.68 USD | +114% | +11.1% | +24% | -32% | 42 | +0.03 | 5.2% → 6.2% | – | analyst α +0.55 · trend -0.14 |
| 🟢🟢 Strong Buy | +0.90 | **MRVL**<br><small>Marvell Technology</small> | 159.60 USD | +84% | +3.0% | +63% | -19% | 49 | -0.12 | 3.5% → 3.5% | ADD 37 | momentum +0.23 · analyst α +0.19 · ⚠️ rich valuation |
| 🟢 Buy | +0.57 | **Advantest**<br><small>6857.T</small> | 27,200 JPY | +57% | -3.6% | +45% | -8% | 48 | +0.33 | 2.1% → 2.3% | – | quality +0.16 · analyst α -0.15 · ⚠️ rich valuation |
| 🟢 Buy | +0.56 | **NVDA**<br><small>NVIDIA</small> | 140.05 USD | +134% | +15.5% | -21% | -29% | 46 | +0.47 | 3.4% → 3.4% | TRIM 188 | analyst α +0.66 · momentum -0.53 |
| 🟢 Buy | +0.50 | **TSM**<br><small>TSMC</small> | 344.04 USD | +61% | -2.0% | +18% | -14% | 46 | +0.58 | 3.8% → 3.7% | – | quality +0.28 · analyst α -0.12 |
| 🟢 Buy | +0.34 | **LRCX**<br><small>Lam Research</small> | 181.52 USD | +107% | +9.0% | +9% | -35% | 43 | +0.02 | 2.1% → 1.9% | – | analyst α +0.41 · trend -0.18 |
| 🟢 Buy | +0.30 | **Tokyo Electron**<br><small>8035.T</small> | 8,193 JPY | +86% | +4.1% | +42% | -21% | 46 | -0.28 | 1.9% → 1.6% | – | analyst α +0.23 · quality -0.18 |
| 🟢 Buy | +0.26 | **ASML**<br><small>ASML Holding</small> | 1,380.64 USD | +52% | -4.6% | +24% | -13% | 51 | +0.42 | 1.9% → 1.8% | TRIM 4 | analyst α -0.19 · quality +0.18 |
| ⚪ Hold | +0.22 | **KLAC**<br><small>KLA Corp</small> | 139.84 USD | +67% | -0.5% | +11% | -23% | 47 | +0.51 | 1.6% → 1.6% | – | quality +0.24 · momentum -0.07 |
| ⚪ Hold | +0.15 | **ASX**<br><small>ASE Technology</small> | 30.91 USD | +65% | -0.5% | +101% | -13% | 45 | -0.68 | 1.2% → 1.2% | – | momentum +0.35 · quality -0.28 · ⚠️ rich valuation |
| ⚪ Hold | +0.12 | **Samsung**<br><small>005930.KS</small> | 180,400 KRW | – | +0.0% | +79% | -25% | 46 | -0.26 | 7.6% → 7.6% | – | momentum +0.26 · quality -0.16 · ⚠️ cycle-peak P/E |
| ⚪ Hold | +0.06 | **Infineon**<br><small>IFX.DE</small> | 49.31 EUR | +76% | +1.0% | +12% | -15% | 56 | -0.04 | 4.6% → 4.6% | – | analyst α +0.08 · momentum -0.05 |
| ⚪ Hold | -0.01 | **INTC**<br><small>Intel</small> | 57.67 USD | +102% | +7.4% | +59% | -35% | 48 | -0.62 | 2.0% → 2.0% | – | analyst α +0.31 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| ⚪ Hold | -0.11 | **ASMI**<br><small>ASM.AS</small> | 626.80 EUR | +80% | +2.2% | +8% | -22% | 46 | -0.10 | 0.0% → 0.0% | – | analyst α +0.15 · momentum -0.12 |
| ⚪ Hold | -0.12 | **SMIC**<br><small>0981.HK</small> | 42.12 HKD | +128% | +15.6% | -17% | -33% | 30 | -0.99 | 0.0% → 0.0% | – | analyst α +0.85 · momentum -0.41 |
| ⚪ Hold | -0.17 | **AMD**<br><small>Advanced Micro Devices</small> | 478.66 USD | +29% | -10.9% | +97% | +4% | 51 | -0.15 | 2.2% → 2.2% | – | analyst α -0.48 · momentum +0.30 |
| ⚪ Hold | -0.21 | **Disco**<br><small>6146.T</small> | 46,660 JPY | +75% | +1.6% | -5% | -24% | 52 | +0.06 | 0.0% → 0.0% | – | momentum -0.20 · analyst α +0.12 |
| ⚪ Hold | -0.22 | **TER**<br><small>Teradyne</small> | 220.88 USD | +102% | +7.9% | +12% | -35% | 44 | -0.31 | 0.0% → 0.0% | – | analyst α +0.36 · trend -0.21 |
| 🔴 Sell | -0.29 | **GFS**<br><small>GlobalFoundries</small> | 38.19 USD | +99% | +7.1% | +6% | -29% | 48 | -0.21 | 0.0% → 0.0% | – | analyst α +0.27 · momentum -0.14 |
| 🔴 Sell | -0.37 | **ARM**<br><small>Arm Holdings</small> | 182.05 USD | +59% | -4.8% | +56% | -24% | 51 | +0.04 | 0.0% → 0.0% | – | analyst α -0.23 · momentum +0.12 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.63 | **AVGO**<br><small>Broadcom</small> | 400.77 USD | +33% | -9.0% | -11% | +9% | 66 | +0.26 | 0.0% → 0.0% | – | analyst α -0.41 · trend +0.32 |
| 🔴 Sell | -0.64 | **QCOM**<br><small>Qualcomm</small> | 162.90 USD | +19% | -12.3% | +4% | -5% | 50 | +0.70 | 0.0% → 0.0% | – | analyst α -0.66 · quality +0.43 |
| 🔴 Sell | -0.67 | **ENTG**<br><small>Entegris</small> | 143.78 USD | +21% | -12.1% | +58% | +1% | 48 | -0.02 | 0.0% → 0.0% | – | analyst α -0.55 · trend +0.18 |
| 🔴🔴 Strong Sell | -0.82 | **TXN**<br><small>Texas Instruments</small> | 293.46 USD | +11% | -14.1% | +63% | +7% | 54 | +0.24 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.25 |
| 🔴🔴 Strong Sell | -0.87 | **Shin-Etsu**<br><small>4063.T</small> | 5,579 JPY | +39% | -7.0% | +21% | -12% | 48 | -0.20 | 0.0% → 0.0% | – | analyst α -0.31 · quality -0.11 |
| 🔴🔴 Strong Sell | -0.89 | **CDNS**<br><small>Cadence Design Systems</small> | 275.68 USD | +47% | -5.3% | -5% | -16% | 37 | +0.31 | 0.0% → 0.0% | – | analyst α -0.27 · momentum -0.23 |
| 🔴🔴 Strong Sell | -1.17 | **SNPS**<br><small>Synopsys</small> | 417.00 USD | +37% | -8.0% | -12% | -5% | 43 | +0.14 | 0.0% → 0.0% | – | analyst α -0.36 · momentum -0.30 |
| 🔴🔴 Strong Sell | -2.81 | **AMKR**<br><small>Amkor Technology</small> | 30.26 USD | – | +0.0% | -15% | -44% | 43 | -1.00 | 0.0% → 0.0% | – | quality -0.43 · momentum -0.35 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +3.06"
    Within rebalance band of target 10.0%: no trade. Analyst target 1,520.02 USD vs 720.05 USD (+111%, 46 analysts); de-biased α +9.7% vs CAPM hurdle 14.0%. Downtrend -11% vs 200-day avg; 12-1 mom +127%; RSI 46. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +1.75"
    Within rebalance band of target 6.4%: no trade. No reliable analyst target: α set to 0. Downtrend -25% vs 200-day avg; 12-1 mom +114%; RSI 45. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +1.20"
    Within rebalance band of target 6.2%: no trade. Analyst target 638.94 USD vs 298.68 USD (+114%, 36 analysts); de-biased α +11.1% vs CAPM hurdle 11.6%. Downtrend -32% vs 200-day avg; 12-1 mom +24%; RSI 42. Quality z +0.03 (ROE 36%).

??? success "MRVL (MRVL) — 🟢🟢 Strong Buy, score +0.90"
    **ADD 37 sh** → target 3.5% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 293.88 USD vs 159.60 USD (+84%, 43 analysts); de-biased α +3.0% vs CAPM hurdle 14.1%. Downtrend -19% vs 200-day avg; 12-1 mom +63%; RSI 49. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "Advantest (6857.T) — 🟢 Buy, score +0.57"
    Within rebalance band of target 2.3%: no trade. Analyst target 42,686 JPY vs 27,200 JPY (+57%, 21 analysts); de-biased α -3.6% vs CAPM hurdle 13.4%. Downtrend -8% vs 200-day avg; 12-1 mom +45%; RSI 48. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? success "NVDA (NVDA) — 🟢 Buy, score +0.56"
    **TRIM 188 sh** → target 3.4% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 327.70 USD vs 140.05 USD (+134%, 59 analysts); de-biased α +15.5% vs CAPM hurdle 13.9%. Downtrend -29% vs 200-day avg; 12-1 mom -21%; RSI 46. Quality z +0.47 (ROE 101%).

??? success "TSM (TSM) — 🟢 Buy, score +0.50"
    Within rebalance band of target 3.7%: no trade. Analyst target 552.26 USD vs 344.04 USD (+61%, 20 analysts); de-biased α -2.0% vs CAPM hurdle 10.8%. Downtrend -14% vs 200-day avg; 12-1 mom +18%; RSI 46. Quality z +0.58 (ROE 35%).

??? success "LRCX (LRCX) — 🟢 Buy, score +0.34"
    Within rebalance band of target 1.9%: no trade. Analyst target 375.06 USD vs 181.52 USD (+107%, 31 analysts); de-biased α +9.0% vs CAPM hurdle 12.6%. Downtrend -35% vs 200-day avg; 12-1 mom +9%; RSI 43. Quality z +0.02 (ROE 65%).

??? success "Tokyo Electron (8035.T) — 🟢 Buy, score +0.30"
    Within rebalance band of target 1.6%: no trade. Analyst target 15,275 JPY vs 8,193 JPY (+86%, 23 analysts); de-biased α +4.1% vs CAPM hurdle 12.8%. Downtrend -21% vs 200-day avg; 12-1 mom +42%; RSI 46. Quality z -0.28 (ROE 29%).

??? success "ASML (ASML) — 🟢 Buy, score +0.26"
    **TRIM 4 sh** → target 1.8% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 2,096.77 USD vs 1,380.64 USD (+52%, 16 analysts); de-biased α -4.6% vs CAPM hurdle 12.3%. Downtrend -13% vs 200-day avg; 12-1 mom +24%; RSI 51. Quality z +0.42 (ROE 50%).

??? note "KLAC (KLAC) — ⚪ Hold, score +0.22"
    Hold zone: keep any existing position, no new money. Analyst target 233.77 USD vs 139.84 USD (+67%, 26 analysts); de-biased α -0.5% vs CAPM hurdle 11.1%. Downtrend -23% vs 200-day avg; 12-1 mom +11%; RSI 47. Quality z +0.51 (ROE 87%).

??? note "ASX (ASX) — ⚪ Hold, score +0.15"
    Hold zone: keep any existing position, no new money. Analyst target 51.00 USD vs 30.91 USD (+65%, 1 analysts); de-biased α -0.5% vs CAPM hurdle 11.9%. Downtrend -13% vs 200-day avg; 12-1 mom +101%; RSI 45. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? note "Samsung (005930.KS) — ⚪ Hold, score +0.12"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -25% vs 200-day avg; 12-1 mom +79%; RSI 46. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? note "Infineon (IFX.DE) — ⚪ Hold, score +0.06"
    Hold zone: keep any existing position, no new money. Analyst target 86.74 EUR vs 49.31 EUR (+76%, 23 analysts); de-biased α +1.0% vs CAPM hurdle 14.1%. Downtrend -15% vs 200-day avg; 12-1 mom +12%; RSI 56. Quality z -0.04 (ROE 6%).

??? note "INTC (INTC) — ⚪ Hold, score -0.01"
    Hold zone: keep any existing position, no new money. Analyst target 116.37 USD vs 57.67 USD (+102%, 43 analysts); de-biased α +7.4% vs CAPM hurdle 14.0%. Downtrend -35% vs 200-day avg; 12-1 mom +59%; RSI 48. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? note "ASMI (ASM.AS) — ⚪ Hold, score -0.11"
    Hold zone: not owned, no entry. Analyst target 1,128.53 EUR vs 626.80 EUR (+80%, 19 analysts); de-biased α +2.2% vs CAPM hurdle 13.2%. Downtrend -22% vs 200-day avg; 12-1 mom +8%; RSI 46. Quality z -0.10 (ROE 19%).

??? note "SMIC (0981.HK) — ⚪ Hold, score -0.12"
    Hold zone: not owned, no entry. Analyst target 95.99 HKD vs 42.12 HKD (+128%, 21 analysts); de-biased α +15.6% vs CAPM hurdle 7.3%. Downtrend -33% vs 200-day avg; 12-1 mom -17%; RSI 30. Quality z -0.99 (ROE 3%).

??? note "AMD (AMD) — ⚪ Hold, score -0.17"
    Hold zone: keep any existing position, no new money. Analyst target 619.51 USD vs 478.66 USD (+29%, 50 analysts); de-biased α -10.9% vs CAPM hurdle 14.9%. Uptrend +4% vs 200-day avg; 12-1 mom +97%; RSI 51. Quality z -0.15 (ROE 7%).

??? note "Disco (6146.T) — ⚪ Hold, score -0.21"
    Hold zone: not owned, no entry. Analyst target 81,730 JPY vs 46,660 JPY (+75%, 20 analysts); de-biased α +1.6% vs CAPM hurdle 11.5%. Downtrend -24% vs 200-day avg; 12-1 mom -5%; RSI 52. Quality z +0.06 (ROE 25%).

??? note "TER (TER) — ⚪ Hold, score -0.22"
    Hold zone: not owned, no entry. Analyst target 446.47 USD vs 220.88 USD (+102%, 15 analysts); de-biased α +7.9% vs CAPM hurdle 12.3%. Downtrend -35% vs 200-day avg; 12-1 mom +12%; RSI 44. Quality z -0.31 (ROE 20%).

??? failure "GFS (GFS) — 🔴 Sell, score -0.29"
    Avoid: not owned. Analyst target 76.00 USD vs 38.19 USD (+99%, 22 analysts); de-biased α +7.1% vs CAPM hurdle 12.4%. Downtrend -29% vs 200-day avg; 12-1 mom +6%; RSI 48. Quality z -0.21 (ROE 8%).

??? failure "ARM (ARM) — 🔴 Sell, score -0.37"
    Avoid: not owned. Analyst target 288.70 USD vs 182.05 USD (+59%, 40 analysts); de-biased α -4.8% vs CAPM hurdle 19.6%. Downtrend -24% vs 200-day avg; 12-1 mom +56%; RSI 51. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "AVGO (AVGO) — 🔴 Sell, score -0.63"
    Avoid: not owned. Analyst target 531.31 USD vs 400.77 USD (+33%, 47 analysts); de-biased α -9.0% vs CAPM hurdle 11.2%. Uptrend +9% vs 200-day avg; 12-1 mom -11%; RSI 66. Quality z +0.26 (ROE 31%).

??? failure "QCOM (QCOM) — 🔴 Sell, score -0.64"
    Avoid: not owned. Analyst target 194.13 USD vs 162.90 USD (+19%, 30 analysts); de-biased α -12.3% vs CAPM hurdle 11.9%. Downtrend -5% vs 200-day avg; 12-1 mom +4%; RSI 50. Quality z +0.70 (ROE 23%).

??? failure "ENTG (ENTG) — 🔴 Sell, score -0.67"
    Avoid: not owned. Analyst target 173.36 USD vs 143.78 USD (+21%, 11 analysts); de-biased α -12.1% vs CAPM hurdle 11.0%. Uptrend +1% vs 200-day avg; 12-1 mom +58%; RSI 48. Quality z -0.02 (ROE 6%).

??? failure "TXN (TXN) — 🔴🔴 Strong Sell, score -0.82"
    Avoid: not owned. Analyst target 324.71 USD vs 293.46 USD (+11%, 31 analysts); de-biased α -14.1% vs CAPM hurdle 10.8%. Uptrend +7% vs 200-day avg; 12-1 mom +63%; RSI 54. Quality z +0.24 (ROE 30%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -0.87"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,579 JPY (+39%, 17 analysts); de-biased α -7.0% vs CAPM hurdle 10.8%. Downtrend -12% vs 200-day avg; 12-1 mom +21%; RSI 48. Quality z -0.20 (ROE 10%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -0.89"
    Avoid: not owned. Analyst target 405.47 USD vs 275.68 USD (+47%, 26 analysts); de-biased α -5.3% vs CAPM hurdle 10.0%. Downtrend -16% vs 200-day avg; 12-1 mom -5%; RSI 37. Quality z +0.31 (ROE 22%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -1.17"
    Avoid: not owned. Analyst target 569.78 USD vs 417.00 USD (+37%, 26 analysts); de-biased α -8.0% vs CAPM hurdle 10.3%. Downtrend -5% vs 200-day avg; 12-1 mom -12%; RSI 43. Quality z +0.14 (ROE 7%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -2.81"
    Avoid: not owned. No reliable analyst target: α set to 0. Downtrend -44% vs 200-day avg; 12-1 mom -15%; RSI 43. Quality z -1.00 (ROE 9%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 92 | 720.05 USD | $66,245 | 8.1% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 180,400 KRW | $62,018 | 7.6% | Hold |
| 000660.KS | SK hynix | 69 | 1,155,000 KRW | $59,820 | 7.4% | Strong Buy |
| AMAT | Applied Materials | 142 | 298.68 USD | $42,413 | 5.2% | Strong Buy |
| IFX.DE | Infineon Technologies | 706 | 49.31 EUR | $37,027 | 4.6% | Hold |
| TSM | TSMC | 89 | 344.04 USD | $30,620 | 3.8% | Buy |
| MRVL | Marvell Technology | 180 | 159.60 USD | $28,727 | 3.5% | Strong Buy |
| NVDA | NVIDIA | 199 | 140.05 USD | $27,870 | 3.4% | Buy |
| AMD | Advanced Micro Devices | 37 | 478.66 USD | $17,710 | 2.2% | Hold |
| LRCX | Lam Research | 93 | 181.52 USD | $16,882 | 2.1% | Buy |
| 6857.T | Advantest | 100 | 27,200 JPY | $16,716 | 2.1% | Buy |
| INTC | Intel | 285 | 57.67 USD | $16,435 | 2.0% | Hold |
| ASML | ASML Holding | 11 | 1,380.64 USD | $15,187 | 1.9% | Buy |
| 8035.T | Tokyo Electron | 300 | 8,193 JPY | $15,106 | 1.9% | Buy |
| KLAC | KLA Corp | 92 | 139.84 USD | $12,865 | 1.6% | Hold |
| ASX | ASE Technology | 326 | 30.91 USD | $10,075 | 1.2% | Hold |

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

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 58.3%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
