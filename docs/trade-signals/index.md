---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2027-01-02 14:29 UTC (Sat Jan 02, 09:29 AM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🔴 closed (Sat 09:29) · Tokyo 🔴 closed (Sat 23:29) · Korea 🔴 closed (Sat 23:29) · Hong Kong 🔴 closed (Sat 22:29) · Xetra 🔴 closed (Sat 15:29) · Euronext Amsterdam 🔴 closed (Sat 15:29)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$798,884** | $321,711 (40%) | $477,173 (60%) | -20.11% | -76.02% | 🔴 Risk-off (-17.1%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $798,884), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| SELL (exit) | **Infineon**<br><small>IFX.DE</small> | 706 | 49.44 EUR | $36,800 | Queued · Xetra closed | momentum -0.12 · trend +0.06 |
| ADD | **MU**<br><small>Micron Technology</small> | 25 | 680.21 USD | $17,005 | Queued · NYSE/Nasdaq closed | momentum +0.53 · analyst α +0.48 · ⚠️ cycle-peak P/E |
| ADD | **NVDA**<br><small>NVIDIA</small> | 123 | 134.84 USD | $16,585 | Queued · NYSE/Nasdaq closed | analyst α +0.85 · momentum -0.41 |
| ADD | **KLAC**<br><small>KLA Corp</small> | 92 | 134.18 USD | $12,345 | Queued · NYSE/Nasdaq closed | quality +0.24 · analyst α +0.08 |
| TRIM | **TSM**<br><small>TSMC</small> | 16 | 339.25 USD | $5,428 | Queued · NYSE/Nasdaq closed | quality +0.28 · analyst α -0.12 |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +2.81 | **MU**<br><small>Micron Technology</small> | 680.21 USD | +123% | +11.8% | +152% | -17% | 42 | +0.12 | 7.8% → 10.0% | ADD 25 | momentum +0.53 · analyst α +0.48 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.75 | **SK hynix**<br><small>000660.KS</small> | 1,120,000 KRW | – | +0.0% | +133% | -27% | 42 | +0.62 | 7.3% → 6.2% | – | momentum +0.41 · quality +0.33 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +1.35 | **NVDA**<br><small>NVIDIA</small> | 134.84 USD | +143% | +16.7% | -18% | -31% | 43 | +0.47 | 5.8% → 7.9% | ADD 123 | analyst α +0.85 · momentum -0.41 |
| 🟢🟢 Strong Buy | +1.17 | **AMAT**<br><small>Applied Materials</small> | 286.31 USD | +123% | +12.4% | +30% | -35% | 39 | +0.03 | 5.1% → 5.8% | – | analyst α +0.55 · trend -0.16 |
| 🟢🟢 Strong Buy | +0.88 | **MRVL**<br><small>Marvell Technology</small> | 155.48 USD | +89% | +3.1% | +81% | -22% | 46 | -0.12 | 2.9% → 3.3% | – | momentum +0.23 · analyst α +0.19 · ⚠️ rich valuation |
| 🟢 Buy | +0.58 | **KLAC**<br><small>KLA Corp</small> | 134.18 USD | +74% | +0.3% | +22% | -26% | 43 | +0.51 | 1.5% → 3.1% | ADD 92 | quality +0.24 · analyst α +0.08 |
| 🟢 Buy | +0.56 | **Advantest**<br><small>6857.T</small> | 27,255 JPY | +57% | -4.8% | +44% | -8% | 48 | +0.33 | 2.1% → 2.2% | – | analyst α -0.19 · quality +0.16 · ⚠️ rich valuation |
| 🟢 Buy | +0.44 | **TSM**<br><small>TSMC</small> | 339.25 USD | +63% | -2.4% | +23% | -15% | 44 | +0.58 | 3.8% → 3.1% | TRIM 16 | quality +0.28 · analyst α -0.12 |
| 🟢 Buy | +0.30 | **Tokyo Electron**<br><small>8035.T</small> | 8,117 JPY | +88% | +3.5% | +42% | -22% | 45 | -0.28 | 1.9% → 1.5% | – | analyst α +0.23 · quality -0.18 |
| ⚪ Hold | +0.22 | **LRCX**<br><small>Lam Research</small> | 172.28 USD | +118% | +10.7% | +17% | -38% | 40 | +0.02 | 2.0% → 2.0% | – | analyst α +0.41 · trend -0.25 |
| ⚪ Hold | +0.16 | **Samsung**<br><small>005930.KS</small> | 175,800 KRW | – | +0.0% | +84% | -26% | 43 | -0.26 | 7.6% → 7.6% | – | momentum +0.26 · quality -0.16 · ⚠️ cycle-peak P/E |
| ⚪ Hold | +0.15 | **INTC**<br><small>Intel</small> | 55.51 USD | +110% | +8.3% | +64% | -38% | 44 | -0.62 | 2.0% → 2.0% | – | analyst α +0.36 · quality -0.24 · ⚠️ rich valuation, high σ(e) |
| ⚪ Hold | +0.06 | **ASX**<br><small>ASE Technology</small> | 30.52 USD | +67% | -0.8% | +113% | -14% | 44 | -0.68 | 1.2% → 1.2% | – | momentum +0.30 · quality -0.28 · ⚠️ rich valuation |
| ⚪ Hold | +0.03 | **ASML**<br><small>ASML Holding</small> | 1,354.56 USD | +55% | -4.9% | +23% | -15% | 48 | +0.42 | 1.9% → 1.9% | – | analyst α -0.23 · quality +0.18 |
| ⚪ Hold | -0.05 | **AMD**<br><small>Advanced Micro Devices</small> | 466.25 USD | +33% | -11.1% | +114% | +0% | 49 | -0.15 | 2.2% → 2.2% | – | analyst α -0.48 · momentum +0.35 |
| ⚪ Hold | -0.16 | **TER**<br><small>Teradyne</small> | 215.25 USD | +107% | +8.2% | +27% | -36% | 42 | -0.31 | 0.0% → 0.0% | – | analyst α +0.31 · quality -0.21 |
| ⚪ Hold | -0.16 | **GFS**<br><small>GlobalFoundries</small> | 37.55 USD | +102% | +6.9% | +15% | -30% | 46 | -0.21 | 0.0% → 0.0% | – | analyst α +0.27 · quality -0.13 |
| ⚪ Hold | -0.17 | **ASMI**<br><small>ASM.AS</small> | 625.00 EUR | +81% | +1.3% | +2% | -22% | 46 | -0.10 | 0.0% → 0.0% | – | analyst α +0.15 · momentum -0.14 |
| ⚪ Hold | -0.24 | **ARM**<br><small>Arm Holdings</small> | 171.57 USD | +68% | -3.4% | +59% | -29% | 46 | +0.04 | 0.0% → 0.0% | – | analyst α -0.15 · momentum +0.12 · ⚠️ rich valuation, high σ(e) |
| 🔴 Sell | -0.33 | **Disco**<br><small>6146.T</small> | 46,500 JPY | +76% | +0.7% | -2% | -24% | 52 | +0.06 | 0.0% → 0.0% | – | momentum -0.26 · analyst α +0.12 |
| 🔴 Sell | -0.39 | **Infineon**<br><small>IFX.DE</small> | 49.44 EUR | +75% | -0.1% | +10% | -15% | 56 | -0.04 | 4.6% → 0.0% | SELL 706 | momentum -0.12 · trend +0.06 |
| 🔴 Sell | -0.45 | **AVGO**<br><small>Broadcom</small> | 386.71 USD | +37% | -8.9% | -1% | +5% | 59 | +0.26 | 0.0% → 0.0% | – | analyst α -0.41 · trend +0.32 |
| 🔴 Sell | -0.52 | **ENTG**<br><small>Entegris</small> | 139.45 USD | +24% | -12.2% | +80% | -2% | 46 | -0.02 | 0.0% → 0.0% | – | analyst α -0.55 · momentum +0.20 |
| 🔴 Sell | -0.72 | **QCOM**<br><small>Qualcomm</small> | 158.29 USD | +23% | -12.4% | -1% | -8% | 46 | +0.70 | 0.0% → 0.0% | – | analyst α -0.66 · quality +0.43 |
| 🔴🔴 Strong Sell | -0.87 | **SMIC**<br><small>0981.HK</small> | 42.66 HKD | +125% | +13.8% | -21% | -32% | 33 | -0.99 | 0.0% → 0.0% | – | analyst α +0.66 · momentum -0.53 |
| 🔴🔴 Strong Sell | -0.87 | **TXN**<br><small>Texas Instruments</small> | 283.75 USD | +14% | -14.2% | +68% | +3% | 49 | +0.24 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.25 |
| 🔴🔴 Strong Sell | -0.87 | **CDNS**<br><small>Cadence Design Systems</small> | 268.16 USD | +51% | -5.3% | -2% | -18% | 35 | +0.31 | 0.0% → 0.0% | – | analyst α -0.27 · momentum -0.23 |
| 🔴🔴 Strong Sell | -0.88 | **Shin-Etsu**<br><small>4063.T</small> | 5,591 JPY | +39% | -8.2% | +29% | -12% | 49 | -0.20 | 0.0% → 0.0% | – | analyst α -0.36 · quality -0.11 |
| 🔴🔴 Strong Sell | -1.02 | **SNPS**<br><small>Synopsys</small> | 405.47 USD | +41% | -8.1% | -9% | -8% | 40 | +0.14 | 0.0% → 0.0% | – | analyst α -0.31 · momentum -0.30 |
| 🔴🔴 Strong Sell | -2.74 | **AMKR**<br><small>Amkor Technology</small> | 29.32 USD | – | +0.0% | -12% | -46% | 41 | -1.00 | 0.0% → 0.0% | – | quality -0.43 · momentum -0.35 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +2.81"
    **ADD 25 sh** → target 10.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 1,520.02 USD vs 680.21 USD (+123%, 46 analysts); de-biased α +11.8% vs CAPM hurdle 14.0%. Downtrend -17% vs 200-day avg; 12-1 mom +152%; RSI 42. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +1.75"
    Within rebalance band of target 6.2%: no trade. No reliable analyst target: α set to 0. Downtrend -27% vs 200-day avg; 12-1 mom +133%; RSI 42. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "NVDA (NVDA) — 🟢🟢 Strong Buy, score +1.35"
    **ADD 123 sh** → target 7.9% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 327.70 USD vs 134.84 USD (+143%, 59 analysts); de-biased α +16.7% vs CAPM hurdle 13.9%. Downtrend -31% vs 200-day avg; 12-1 mom -18%; RSI 43. Quality z +0.47 (ROE 101%).

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +1.17"
    Within rebalance band of target 5.8%: no trade. Analyst target 638.94 USD vs 286.31 USD (+123%, 36 analysts); de-biased α +12.4% vs CAPM hurdle 11.6%. Downtrend -35% vs 200-day avg; 12-1 mom +30%; RSI 39. Quality z +0.03 (ROE 36%).

??? success "MRVL (MRVL) — 🟢🟢 Strong Buy, score +0.88"
    Within rebalance band of target 3.3%: no trade. Analyst target 293.88 USD vs 155.48 USD (+89%, 43 analysts); de-biased α +3.1% vs CAPM hurdle 14.1%. Downtrend -22% vs 200-day avg; 12-1 mom +81%; RSI 46. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "KLAC (KLAC) — 🟢 Buy, score +0.58"
    **ADD 92 sh** → target 3.1% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 233.77 USD vs 134.18 USD (+74%, 26 analysts); de-biased α +0.3% vs CAPM hurdle 11.1%. Downtrend -26% vs 200-day avg; 12-1 mom +22%; RSI 43. Quality z +0.51 (ROE 87%).

??? success "Advantest (6857.T) — 🟢 Buy, score +0.56"
    Within rebalance band of target 2.2%: no trade. Analyst target 42,686 JPY vs 27,255 JPY (+57%, 21 analysts); de-biased α -4.8% vs CAPM hurdle 13.4%. Downtrend -8% vs 200-day avg; 12-1 mom +44%; RSI 48. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? success "TSM (TSM) — 🟢 Buy, score +0.44"
    **TRIM 16 sh** → target 3.1% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 552.26 USD vs 339.25 USD (+63%, 20 analysts); de-biased α -2.4% vs CAPM hurdle 10.8%. Downtrend -15% vs 200-day avg; 12-1 mom +23%; RSI 44. Quality z +0.58 (ROE 35%).

??? success "Tokyo Electron (8035.T) — 🟢 Buy, score +0.30"
    Within rebalance band of target 1.5%: no trade. Analyst target 15,275 JPY vs 8,117 JPY (+88%, 23 analysts); de-biased α +3.5% vs CAPM hurdle 12.8%. Downtrend -22% vs 200-day avg; 12-1 mom +42%; RSI 45. Quality z -0.28 (ROE 29%).

??? note "LRCX (LRCX) — ⚪ Hold, score +0.22"
    Hold zone: keep any existing position, no new money. Analyst target 375.06 USD vs 172.28 USD (+118%, 31 analysts); de-biased α +10.7% vs CAPM hurdle 12.6%. Downtrend -38% vs 200-day avg; 12-1 mom +17%; RSI 40. Quality z +0.02 (ROE 65%).

??? note "Samsung (005930.KS) — ⚪ Hold, score +0.16"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -26% vs 200-day avg; 12-1 mom +84%; RSI 43. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? note "INTC (INTC) — ⚪ Hold, score +0.15"
    Hold zone: keep any existing position, no new money. Analyst target 116.37 USD vs 55.51 USD (+110%, 43 analysts); de-biased α +8.3% vs CAPM hurdle 14.0%. Downtrend -38% vs 200-day avg; 12-1 mom +64%; RSI 44. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? note "ASX (ASX) — ⚪ Hold, score +0.06"
    Hold zone: keep any existing position, no new money. Analyst target 51.00 USD vs 30.52 USD (+67%, 1 analysts); de-biased α -0.8% vs CAPM hurdle 11.9%. Downtrend -14% vs 200-day avg; 12-1 mom +113%; RSI 44. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? note "ASML (ASML) — ⚪ Hold, score +0.03"
    Hold zone: keep any existing position, no new money. Analyst target 2,096.77 USD vs 1,354.56 USD (+55%, 16 analysts); de-biased α -4.9% vs CAPM hurdle 12.3%. Downtrend -15% vs 200-day avg; 12-1 mom +23%; RSI 48. Quality z +0.42 (ROE 50%).

??? note "AMD (AMD) — ⚪ Hold, score -0.05"
    Hold zone: keep any existing position, no new money. Analyst target 619.51 USD vs 466.25 USD (+33%, 50 analysts); de-biased α -11.1% vs CAPM hurdle 14.9%. Uptrend +0% vs 200-day avg; 12-1 mom +114%; RSI 49. Quality z -0.15 (ROE 7%).

??? note "TER (TER) — ⚪ Hold, score -0.16"
    Hold zone: not owned, no entry. Analyst target 446.47 USD vs 215.25 USD (+107%, 15 analysts); de-biased α +8.2% vs CAPM hurdle 12.3%. Downtrend -36% vs 200-day avg; 12-1 mom +27%; RSI 42. Quality z -0.31 (ROE 20%).

??? note "GFS (GFS) — ⚪ Hold, score -0.16"
    Hold zone: not owned, no entry. Analyst target 76.00 USD vs 37.55 USD (+102%, 22 analysts); de-biased α +6.9% vs CAPM hurdle 12.4%. Downtrend -30% vs 200-day avg; 12-1 mom +15%; RSI 46. Quality z -0.21 (ROE 8%).

??? note "ASMI (ASM.AS) — ⚪ Hold, score -0.17"
    Hold zone: not owned, no entry. Analyst target 1,128.53 EUR vs 625.00 EUR (+81%, 19 analysts); de-biased α +1.3% vs CAPM hurdle 13.2%. Downtrend -22% vs 200-day avg; 12-1 mom +2%; RSI 46. Quality z -0.10 (ROE 19%).

??? note "ARM (ARM) — ⚪ Hold, score -0.24"
    Hold zone: not owned, no entry. Analyst target 288.70 USD vs 171.57 USD (+68%, 40 analysts); de-biased α -3.4% vs CAPM hurdle 19.6%. Downtrend -29% vs 200-day avg; 12-1 mom +59%; RSI 46. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? failure "Disco (6146.T) — 🔴 Sell, score -0.33"
    Avoid: not owned. Analyst target 81,730 JPY vs 46,500 JPY (+76%, 20 analysts); de-biased α +0.7% vs CAPM hurdle 11.5%. Downtrend -24% vs 200-day avg; 12-1 mom -2%; RSI 52. Quality z +0.06 (ROE 25%).

??? failure "Infineon (IFX.DE) — 🔴 Sell, score -0.39"
    **SELL (exit) 706 sh** → target 0.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 86.74 EUR vs 49.44 EUR (+75%, 23 analysts); de-biased α -0.1% vs CAPM hurdle 14.1%. Downtrend -15% vs 200-day avg; 12-1 mom +10%; RSI 56. Quality z -0.04 (ROE 6%).

??? failure "AVGO (AVGO) — 🔴 Sell, score -0.45"
    Avoid: not owned. Analyst target 531.31 USD vs 386.71 USD (+37%, 47 analysts); de-biased α -8.9% vs CAPM hurdle 11.2%. Uptrend +5% vs 200-day avg; 12-1 mom -1%; RSI 59. Quality z +0.26 (ROE 31%).

??? failure "ENTG (ENTG) — 🔴 Sell, score -0.52"
    Avoid: not owned. Analyst target 173.36 USD vs 139.45 USD (+24%, 11 analysts); de-biased α -12.2% vs CAPM hurdle 11.0%. Downtrend -2% vs 200-day avg; 12-1 mom +80%; RSI 46. Quality z -0.02 (ROE 6%).

??? failure "QCOM (QCOM) — 🔴 Sell, score -0.72"
    Avoid: not owned. Analyst target 194.13 USD vs 158.29 USD (+23%, 30 analysts); de-biased α -12.4% vs CAPM hurdle 11.9%. Downtrend -8% vs 200-day avg; 12-1 mom -1%; RSI 46. Quality z +0.70 (ROE 23%).

??? failure "SMIC (0981.HK) — 🔴🔴 Strong Sell, score -0.87"
    Avoid: not owned. Analyst target 95.99 HKD vs 42.66 HKD (+125%, 21 analysts); de-biased α +13.8% vs CAPM hurdle 7.3%. Downtrend -32% vs 200-day avg; 12-1 mom -21%; RSI 33. Quality z -0.99 (ROE 3%).

??? failure "TXN (TXN) — 🔴🔴 Strong Sell, score -0.87"
    Avoid: not owned. Analyst target 324.71 USD vs 283.75 USD (+14%, 31 analysts); de-biased α -14.2% vs CAPM hurdle 10.8%. Uptrend +3% vs 200-day avg; 12-1 mom +68%; RSI 49. Quality z +0.24 (ROE 30%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -0.87"
    Avoid: not owned. Analyst target 405.47 USD vs 268.16 USD (+51%, 26 analysts); de-biased α -5.3% vs CAPM hurdle 10.0%. Downtrend -18% vs 200-day avg; 12-1 mom -2%; RSI 35. Quality z +0.31 (ROE 22%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -0.88"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,591 JPY (+39%, 17 analysts); de-biased α -8.2% vs CAPM hurdle 10.8%. Downtrend -12% vs 200-day avg; 12-1 mom +29%; RSI 49. Quality z -0.20 (ROE 10%).

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -1.02"
    Avoid: not owned. Analyst target 569.78 USD vs 405.47 USD (+41%, 26 analysts); de-biased α -8.1% vs CAPM hurdle 10.3%. Downtrend -8% vs 200-day avg; 12-1 mom -9%; RSI 40. Quality z +0.14 (ROE 7%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -2.74"
    Avoid: not owned. No reliable analyst target: α set to 0. Downtrend -46% vs 200-day avg; 12-1 mom -12%; RSI 41. Quality z -1.00 (ROE 9%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 92 | 680.21 USD | $62,579 | 7.8% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 175,800 KRW | $60,685 | 7.6% | Hold |
| 000660.KS | SK hynix | 69 | 1,120,000 KRW | $58,245 | 7.3% | Strong Buy |
| NVDA | NVIDIA | 346 | 134.84 USD | $46,655 | 5.8% | Strong Buy |
| AMAT | Applied Materials | 142 | 286.31 USD | $40,656 | 5.1% | Strong Buy |
| IFX.DE | Infineon Technologies | 706 | 49.44 EUR | $36,800 | 4.6% | Sell |
| TSM | TSMC | 89 | 339.25 USD | $30,193 | 3.8% | Buy |
| MRVL | Marvell Technology | 150 | 155.48 USD | $23,322 | 2.9% | Strong Buy |
| AMD | Advanced Micro Devices | 37 | 466.25 USD | $17,251 | 2.2% | Hold |
| 6857.T | Advantest | 100 | 27,255 JPY | $16,767 | 2.1% | Buy |
| LRCX | Lam Research | 93 | 172.28 USD | $16,022 | 2.0% | Hold |
| INTC | Intel | 285 | 55.51 USD | $15,820 | 2.0% | Hold |
| 8035.T | Tokyo Electron | 300 | 8,117 JPY | $14,981 | 1.9% | Buy |
| ASML | ASML Holding | 11 | 1,354.56 USD | $14,900 | 1.9% | Hold |
| KLAC | KLA Corp | 92 | 134.18 USD | $12,345 | 1.5% | Buy |
| ASX | ASE Technology | 326 | 30.52 USD | $9,951 | 1.2% | Hold |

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

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 62.5%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
