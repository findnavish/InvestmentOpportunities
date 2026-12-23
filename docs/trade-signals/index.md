---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-23 17:18 UTC (Wed Dec 23, 12:18 PM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🟢 open (Wed 12:18) · Tokyo 🔴 closed (Thu 02:18) · Korea 🔴 closed (Thu 02:18) · Hong Kong 🔴 closed (Thu 01:18) · Xetra 🔴 closed (Wed 18:18) · Euronext Amsterdam 🔴 closed (Wed 18:18)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$813,296** | $316,660 (39%) | $496,636 (61%) | -18.67% | -75.23% | 🔴 Risk-off (-13.9%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $813,296), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| TRIM | **Infineon**<br><small>IFX.DE</small> | 460 | 49.28 EUR | $24,203 | Queued · Xetra closed | analyst α +0.08 · trend +0.04 |
| ADD | **SK hynix**<br><small>000660.KS</small> | 14 | 1,179,000 KRW | $12,336 | Queued · Korea closed | momentum +0.41 · quality +0.33 · ⚠️ cycle-peak P/E, high σ(e) |
| ADD | **NVDA**<br><small>NVIDIA</small> | 83 | 135.88 USD | $11,278 | Executed (paper) | analyst α +0.85 · momentum -0.53 |
| ADD | **LRCX**<br><small>Lam Research</small> | 34 | 176.52 USD | $6,002 | Executed (paper) | analyst α +0.48 · trend -0.21 |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +2.60 | **MU**<br><small>Micron Technology</small> | 762.67 USD | +99% | +6.5% | +124% | -5% | 50 | +0.12 | 8.6% → 10.0% | – | momentum +0.53 · analyst α +0.27 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.80 | **SK hynix**<br><small>000660.KS</small> | 1,179,000 KRW | – | +0.0% | +105% | -23% | 47 | +0.62 | 5.2% → 6.7% | ADD 14 | momentum +0.41 · quality +0.33 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +1.05 | **AMAT**<br><small>Applied Materials</small> | 294.20 USD | +117% | +11.7% | +19% | -33% | 41 | +0.03 | 6.4% → 5.6% | – | analyst α +0.55 · trend -0.16 |
| 🟢🟢 Strong Buy | +1.04 | **NVDA**<br><small>NVIDIA</small> | 135.88 USD | +141% | +17.0% | -30% | -31% | 43 | +0.47 | 6.5% → 6.5% | ADD 83 | analyst α +0.85 · momentum -0.53 |
| 🟢 Buy | +0.67 | **MRVL**<br><small>Marvell Technology</small> | 159.74 USD | +84% | +2.7% | +46% | -19% | 49 | -0.12 | 2.8% → 2.7% | – | momentum +0.17 · analyst α +0.15 · ⚠️ rich valuation |
| 🟢 Buy | +0.50 | **LRCX**<br><small>Lam Research</small> | 176.52 USD | +112% | +10.2% | +7% | -37% | 41 | +0.02 | 2.9% → 2.9% | ADD 34 | analyst α +0.48 · trend -0.21 |
| 🟢 Buy | +0.43 | **Advantest**<br><small>6857.T</small> | 27,285 JPY | +56% | -4.0% | +35% | -8% | 47 | +0.33 | 2.1% → 1.8% | – | analyst α -0.19 · quality +0.16 · ⚠️ rich valuation |
| 🟢 Buy | +0.43 | **TSM**<br><small>TSMC</small> | 344.10 USD | +60% | -2.2% | +11% | -14% | 46 | +0.58 | 3.8% → 3.3% | – | quality +0.28 · analyst α -0.12 |
| 🟢 Buy | +0.43 | **Tokyo Electron**<br><small>8035.T</small> | 8,060 JPY | +90% | +4.6% | +35% | -22% | 44 | -0.28 | 1.8% → 2.3% | – | analyst α +0.23 · quality -0.18 |
| 🟢 Buy | +0.30 | **KLAC**<br><small>KLA Corp</small> | 136.99 USD | +71% | +0.2% | +2% | -24% | 45 | +0.51 | 1.5% → 1.7% | – | quality +0.24 · momentum -0.12 |
| 🟢 Buy | +0.26 | **Infineon**<br><small>IFX.DE</small> | 49.28 EUR | +76% | +0.8% | +20% | -15% | 56 | -0.04 | 4.6% → 1.6% | TRIM 460 | analyst α +0.08 · trend +0.04 |
| ⚪ Hold | +0.25 | **ASMI**<br><small>ASM.AS</small> | 617.60 EUR | +83% | +2.6% | +23% | -23% | 44 | -0.10 | 0.0% → 0.0% | – | analyst α +0.12 · quality -0.06 |
| ⚪ Hold | +0.24 | **ASML**<br><small>ASML Holding</small> | 1,344.73 USD | +56% | -3.8% | +21% | -15% | 47 | +0.42 | 2.0% → 2.0% | – | quality +0.18 · analyst α -0.15 |
| ⚪ Hold | +0.19 | **INTC**<br><small>Intel</small> | 56.15 USD | +107% | +8.5% | +39% | -37% | 45 | -0.62 | 2.0% → 2.0% | – | analyst α +0.41 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| ⚪ Hold | +0.14 | **Samsung**<br><small>005930.KS</small> | 180,600 KRW | – | +0.0% | +81% | -24% | 45 | -0.26 | 7.6% → 7.6% | – | momentum +0.30 · quality -0.16 · ⚠️ cycle-peak P/E |
| ⚪ Hold | -0.04 | **ASX**<br><small>ASE Technology</small> | 30.69 USD | +66% | -0.5% | +75% | -13% | 45 | -0.68 | 1.2% → 1.2% | – | quality -0.28 · momentum +0.26 · ⚠️ rich valuation |
| ⚪ Hold | -0.05 | **AMD**<br><small>Advanced Micro Devices</small> | 473.75 USD | +31% | -10.8% | +99% | +4% | 51 | -0.15 | 2.2% → 2.2% | – | analyst α -0.48 · momentum +0.35 |
| ⚪ Hold | -0.06 | **Disco**<br><small>6146.T</small> | 45,220 JPY | +81% | +2.7% | -9% | -27% | 48 | +0.06 | 0.0% → 0.0% | – | analyst α +0.19 · momentum -0.17 |
| ⚪ Hold | -0.09 | **GFS**<br><small>GlobalFoundries</small> | 37.28 USD | +104% | +8.1% | -3% | -31% | 45 | -0.21 | 0.0% → 0.0% | – | analyst α +0.36 · momentum -0.14 |
| 🔴 Sell | -0.31 | **SMIC**<br><small>0981.HK</small> | 44.48 HKD | +116% | +12.3% | -24% | -30% | 34 | -0.99 | 0.0% → 0.0% | – | analyst α +0.66 · momentum -0.35 |
| 🔴 Sell | -0.45 | **TER**<br><small>Teradyne</small> | 219.64 USD | +103% | +8.0% | +5% | -35% | 43 | -0.31 | 0.0% → 0.0% | – | analyst α +0.31 · quality -0.21 |
| 🔴 Sell | -0.47 | **AVGO**<br><small>Broadcom</small> | 395.27 USD | +34% | -8.8% | -10% | +8% | 67 | +0.26 | 0.0% → 0.0% | – | analyst α -0.41 · trend +0.32 |
| 🔴 Sell | -0.54 | **ARM**<br><small>Arm Holdings</small> | 183.88 USD | +57% | -5.5% | +33% | -23% | 52 | +0.04 | 0.0% → 0.0% | – | analyst α -0.27 · momentum +0.07 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.61 | **QCOM**<br><small>Qualcomm</small> | 162.32 USD | +20% | -12.4% | -13% | -5% | 50 | +0.70 | 0.0% → 0.0% | – | analyst α -0.55 · quality +0.43 |
| 🔴🔴 Strong Sell | -0.75 | **TXN**<br><small>Texas Instruments</small> | 290.11 USD | +12% | -14.1% | +53% | +7% | 52 | +0.24 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.25 |
| 🔴🔴 Strong Sell | -0.80 | **CDNS**<br><small>Cadence Design Systems</small> | 274.89 USD | +48% | -5.4% | -11% | -17% | 37 | +0.31 | 0.0% → 0.0% | – | analyst α -0.23 · momentum -0.23 |
| 🔴🔴 Strong Sell | -0.82 | **ENTG**<br><small>Entegris</small> | 144.65 USD | +20% | -12.5% | +49% | +2% | 49 | -0.02 | 0.0% → 0.0% | – | analyst α -0.66 · momentum +0.20 |
| 🔴🔴 Strong Sell | -1.03 | **Shin-Etsu**<br><small>4063.T</small> | 5,490 JPY | +41% | -6.7% | +15% | -14% | 44 | -0.20 | 0.0% → 0.0% | – | analyst α -0.31 · quality -0.11 |
| 🔴🔴 Strong Sell | -1.19 | **SNPS**<br><small>Synopsys</small> | 418.11 USD | +36% | -8.3% | -15% | -5% | 44 | +0.14 | 0.0% → 0.0% | – | analyst α -0.36 · momentum -0.30 |
| 🔴🔴 Strong Sell | -3.11 | **AMKR**<br><small>Amkor Technology</small> | 29.82 USD | – | +0.0% | -25% | -45% | 42 | -1.00 | 0.0% → 0.0% | – | quality -0.43 · momentum -0.41 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +2.60"
    Within rebalance band of target 10.0%: no trade. Analyst target 1,520.02 USD vs 762.67 USD (+99%, 46 analysts); de-biased α +6.5% vs CAPM hurdle 14.0%. Downtrend -5% vs 200-day avg; 12-1 mom +124%; RSI 50. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +1.80"
    **ADD 14 sh** → target 6.7% of NAV (sized ∝ score ÷ σ(e), cap 10%). No reliable analyst target: α set to 0. Downtrend -23% vs 200-day avg; 12-1 mom +105%; RSI 47. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +1.05"
    Within rebalance band of target 5.6%: no trade. Analyst target 638.94 USD vs 294.20 USD (+117%, 36 analysts); de-biased α +11.7% vs CAPM hurdle 11.6%. Downtrend -33% vs 200-day avg; 12-1 mom +19%; RSI 41. Quality z +0.03 (ROE 36%).

??? success "NVDA (NVDA) — 🟢🟢 Strong Buy, score +1.04"
    **ADD 83 sh** → target 6.5% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 327.70 USD vs 135.88 USD (+141%, 59 analysts); de-biased α +17.0% vs CAPM hurdle 13.9%. Downtrend -31% vs 200-day avg; 12-1 mom -30%; RSI 43. Quality z +0.47 (ROE 101%).

??? success "MRVL (MRVL) — 🟢 Buy, score +0.67"
    Within rebalance band of target 2.7%: no trade. Analyst target 293.88 USD vs 159.74 USD (+84%, 43 analysts); de-biased α +2.7% vs CAPM hurdle 14.1%. Downtrend -19% vs 200-day avg; 12-1 mom +46%; RSI 49. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "LRCX (LRCX) — 🟢 Buy, score +0.50"
    **ADD 34 sh** → target 2.9% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 375.06 USD vs 176.52 USD (+112%, 31 analysts); de-biased α +10.2% vs CAPM hurdle 12.6%. Downtrend -37% vs 200-day avg; 12-1 mom +7%; RSI 41. Quality z +0.02 (ROE 65%).

??? success "Advantest (6857.T) — 🟢 Buy, score +0.43"
    Within rebalance band of target 1.8%: no trade. Analyst target 42,686 JPY vs 27,285 JPY (+56%, 21 analysts); de-biased α -4.0% vs CAPM hurdle 13.4%. Downtrend -8% vs 200-day avg; 12-1 mom +35%; RSI 47. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? success "TSM (TSM) — 🟢 Buy, score +0.43"
    Within rebalance band of target 3.3%: no trade. Analyst target 552.26 USD vs 344.10 USD (+60%, 20 analysts); de-biased α -2.2% vs CAPM hurdle 10.8%. Downtrend -14% vs 200-day avg; 12-1 mom +11%; RSI 46. Quality z +0.58 (ROE 35%).

??? success "Tokyo Electron (8035.T) — 🟢 Buy, score +0.43"
    Within rebalance band of target 2.3%: no trade. Analyst target 15,275 JPY vs 8,060 JPY (+90%, 23 analysts); de-biased α +4.6% vs CAPM hurdle 12.8%. Downtrend -22% vs 200-day avg; 12-1 mom +35%; RSI 44. Quality z -0.28 (ROE 29%).

??? success "KLAC (KLAC) — 🟢 Buy, score +0.30"
    Within rebalance band of target 1.7%: no trade. Analyst target 233.77 USD vs 136.99 USD (+71%, 26 analysts); de-biased α +0.2% vs CAPM hurdle 11.1%. Downtrend -24% vs 200-day avg; 12-1 mom +2%; RSI 45. Quality z +0.51 (ROE 87%).

??? success "Infineon (IFX.DE) — 🟢 Buy, score +0.26"
    **TRIM 460 sh** → target 1.6% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 86.74 EUR vs 49.28 EUR (+76%, 23 analysts); de-biased α +0.8% vs CAPM hurdle 14.1%. Downtrend -15% vs 200-day avg; 12-1 mom +20%; RSI 56. Quality z -0.04 (ROE 6%).

??? note "ASMI (ASM.AS) — ⚪ Hold, score +0.25"
    Hold zone: not owned, no entry. Analyst target 1,128.53 EUR vs 617.60 EUR (+83%, 19 analysts); de-biased α +2.6% vs CAPM hurdle 13.2%. Downtrend -23% vs 200-day avg; 12-1 mom +23%; RSI 44. Quality z -0.10 (ROE 19%).

??? note "ASML (ASML) — ⚪ Hold, score +0.24"
    Hold zone: keep any existing position, no new money. Analyst target 2,096.77 USD vs 1,344.73 USD (+56%, 16 analysts); de-biased α -3.8% vs CAPM hurdle 12.3%. Downtrend -15% vs 200-day avg; 12-1 mom +21%; RSI 47. Quality z +0.42 (ROE 50%).

??? note "INTC (INTC) — ⚪ Hold, score +0.19"
    Hold zone: keep any existing position, no new money. Analyst target 116.37 USD vs 56.15 USD (+107%, 43 analysts); de-biased α +8.5% vs CAPM hurdle 14.0%. Downtrend -37% vs 200-day avg; 12-1 mom +39%; RSI 45. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? note "Samsung (005930.KS) — ⚪ Hold, score +0.14"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -24% vs 200-day avg; 12-1 mom +81%; RSI 45. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? note "ASX (ASX) — ⚪ Hold, score -0.04"
    Hold zone: keep any existing position, no new money. Analyst target 51.00 USD vs 30.69 USD (+66%, 1 analysts); de-biased α -0.5% vs CAPM hurdle 11.9%. Downtrend -13% vs 200-day avg; 12-1 mom +75%; RSI 45. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? note "AMD (AMD) — ⚪ Hold, score -0.05"
    Hold zone: keep any existing position, no new money. Analyst target 619.51 USD vs 473.75 USD (+31%, 50 analysts); de-biased α -10.8% vs CAPM hurdle 14.9%. Uptrend +4% vs 200-day avg; 12-1 mom +99%; RSI 51. Quality z -0.15 (ROE 7%).

??? note "Disco (6146.T) — ⚪ Hold, score -0.06"
    Hold zone: not owned, no entry. Analyst target 81,730 JPY vs 45,220 JPY (+81%, 20 analysts); de-biased α +2.7% vs CAPM hurdle 11.5%. Downtrend -27% vs 200-day avg; 12-1 mom -9%; RSI 48. Quality z +0.06 (ROE 25%).

??? note "GFS (GFS) — ⚪ Hold, score -0.09"
    Hold zone: not owned, no entry. Analyst target 76.00 USD vs 37.28 USD (+104%, 22 analysts); de-biased α +8.1% vs CAPM hurdle 12.4%. Downtrend -31% vs 200-day avg; 12-1 mom -3%; RSI 45. Quality z -0.21 (ROE 8%).

??? failure "SMIC (0981.HK) — 🔴 Sell, score -0.31"
    Avoid: not owned. Analyst target 95.99 HKD vs 44.48 HKD (+116%, 21 analysts); de-biased α +12.3% vs CAPM hurdle 7.3%. Downtrend -30% vs 200-day avg; 12-1 mom -24%; RSI 34. Quality z -0.99 (ROE 3%).

??? failure "TER (TER) — 🔴 Sell, score -0.45"
    Avoid: not owned. Analyst target 446.47 USD vs 219.64 USD (+103%, 15 analysts); de-biased α +8.0% vs CAPM hurdle 12.3%. Downtrend -35% vs 200-day avg; 12-1 mom +5%; RSI 43. Quality z -0.31 (ROE 20%).

??? failure "AVGO (AVGO) — 🔴 Sell, score -0.47"
    Avoid: not owned. Analyst target 531.31 USD vs 395.27 USD (+34%, 47 analysts); de-biased α -8.8% vs CAPM hurdle 11.2%. Uptrend +8% vs 200-day avg; 12-1 mom -10%; RSI 67. Quality z +0.26 (ROE 31%).

??? failure "ARM (ARM) — 🔴 Sell, score -0.54"
    Avoid: not owned. Analyst target 288.70 USD vs 183.88 USD (+57%, 40 analysts); de-biased α -5.5% vs CAPM hurdle 19.6%. Downtrend -23% vs 200-day avg; 12-1 mom +33%; RSI 52. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "QCOM (QCOM) — 🔴 Sell, score -0.61"
    Avoid: not owned. Analyst target 194.13 USD vs 162.32 USD (+20%, 30 analysts); de-biased α -12.4% vs CAPM hurdle 11.9%. Downtrend -5% vs 200-day avg; 12-1 mom -13%; RSI 50. Quality z +0.70 (ROE 23%).

??? failure "TXN (TXN) — 🔴🔴 Strong Sell, score -0.75"
    Avoid: not owned. Analyst target 324.71 USD vs 290.11 USD (+12%, 31 analysts); de-biased α -14.1% vs CAPM hurdle 10.8%. Uptrend +7% vs 200-day avg; 12-1 mom +53%; RSI 52. Quality z +0.24 (ROE 30%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -0.80"
    Avoid: not owned. Analyst target 405.47 USD vs 274.89 USD (+48%, 26 analysts); de-biased α -5.4% vs CAPM hurdle 10.0%. Downtrend -17% vs 200-day avg; 12-1 mom -11%; RSI 37. Quality z +0.31 (ROE 22%).

??? failure "ENTG (ENTG) — 🔴🔴 Strong Sell, score -0.82"
    Avoid: not owned. Analyst target 173.36 USD vs 144.65 USD (+20%, 11 analysts); de-biased α -12.5% vs CAPM hurdle 11.0%. Uptrend +2% vs 200-day avg; 12-1 mom +49%; RSI 49. Quality z -0.02 (ROE 6%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -1.03"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,490 JPY (+41%, 17 analysts); de-biased α -6.7% vs CAPM hurdle 10.8%. Downtrend -14% vs 200-day avg; 12-1 mom +15%; RSI 44. Quality z -0.20 (ROE 10%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -1.19"
    Avoid: not owned. Analyst target 569.78 USD vs 418.11 USD (+36%, 26 analysts); de-biased α -8.3% vs CAPM hurdle 10.3%. Downtrend -5% vs 200-day avg; 12-1 mom -15%; RSI 44. Quality z +0.14 (ROE 7%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -3.11"
    Avoid: not owned. No reliable analyst target: α set to 0. Downtrend -45% vs 200-day avg; 12-1 mom -25%; RSI 42. Quality z -1.00 (ROE 9%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 92 | 762.67 USD | $70,166 | 8.6% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 180,600 KRW | $61,820 | 7.6% | Hold |
| NVDA | NVIDIA | 387 | 135.88 USD | $52,587 | 6.5% | Strong Buy |
| AMAT | Applied Materials | 176 | 294.20 USD | $51,779 | 6.4% | Strong Buy |
| 000660.KS | SK hynix | 48 | 1,179,000 KRW | $42,296 | 5.2% | Strong Buy |
| IFX.DE | Infineon Technologies | 706 | 49.28 EUR | $37,147 | 4.6% | Buy |
| TSM | TSMC | 89 | 344.10 USD | $30,624 | 3.8% | Buy |
| LRCX | Lam Research | 132 | 176.52 USD | $23,301 | 2.9% | Buy |
| MRVL | Marvell Technology | 143 | 159.74 USD | $22,844 | 2.8% | Buy |
| AMD | Advanced Micro Devices | 37 | 473.75 USD | $17,529 | 2.2% | Hold |
| 6857.T | Advantest | 100 | 27,285 JPY | $16,857 | 2.1% | Buy |
| ASML | ASML Holding | 12 | 1,344.73 USD | $16,137 | 2.0% | Hold |
| INTC | Intel | 285 | 56.15 USD | $16,004 | 2.0% | Hold |
| 8035.T | Tokyo Electron | 300 | 8,060 JPY | $14,939 | 1.8% | Buy |
| KLAC | KLA Corp | 92 | 136.99 USD | $12,603 | 1.5% | Buy |
| ASX | ASE Technology | 326 | 30.69 USD | $10,005 | 1.2% | Hold |

## Recent paper trades

| Time | Action | Ticker | Qty | Price (local) | Value (USD) |
|---|---|---|---|---|---|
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
| 2026-12-11 03:30 UTC | ADD | 000660.KS | 23 | 1,174,000.00 | $20,275 |
| 2026-12-08 20:28 UTC | BUY (new) | INTC | 285 | 55.12 | $15,708 |
| 2026-12-08 20:28 UTC | ADD | MRVL | 125 | 147.33 | $18,416 |
| 2026-12-08 20:28 UTC | ADD | AMAT | 62 | 316.96 | $19,652 |
| 2026-12-08 20:28 UTC | TRIM | LRCX | -24 | 189.78 | $4,555 |
| 2026-12-08 20:28 UTC | TRIM | TSM | -38 | 338.96 | $12,880 |
| 2026-12-08 20:28 UTC | SELL (exit) | NVDA | -257 | 129.89 | $33,382 |

## How the signals are built

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 59.3%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
