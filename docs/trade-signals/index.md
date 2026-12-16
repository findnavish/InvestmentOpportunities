---
hide:
  - navigation
---

# Hourly Trade Signals — Silicon Supply Chain Model Portfolio

!!! danger "Model output, not investment advice"
    These are **rule-based signals for a paper (simulated) portfolio**, generated automatically from public, possibly delayed data. They do not account for your objectives, taxes, liquidity or risk tolerance, and they can be wrong. Nothing here is a recommendation to buy or sell securities. Consult a licensed adviser before investing.

**Last updated:** 2026-12-16 01:13 UTC (Tue Dec 15, 08:13 PM ET) · refreshes hourly · weekly model inputs as of 2026-10-02
**Markets:** NYSE/Nasdaq 🔴 closed (Tue 20:13) · Tokyo 🟢 open (Wed 10:13) · Korea 🟢 open (Wed 10:13) · Hong Kong 🔴 closed (Wed 09:13) · Xetra 🔴 closed (Wed 02:13) · Euronext Amsterdam 🔴 closed (Wed 02:13)

## Portfolio snapshot

| NAV | Cash | Invested | Return since inception | SOXX since inception | Regime (SOXX vs 200-day) | Equity budget |
|---|---|---|---|---|---|---|
| **$788,284** | $375,085 (48%) | $413,199 (52%) | -21.17% | -77.30% | 🔴 Risk-off (-20.8%) | 60% |

Inception 2026-09-24 08:59 UTC with $1,000,000 of paper cash. **Scaling quantities:** multiply by (your capital ÷ $788,284), then round to board lots (Tokyo 100 shares, Hong Kong/SMIC 500).

<canvas id="navChart" height="90"></canvas>

## This hour's orders

<div class="compact-table" markdown>

| Action | Name | Qty (shares) | Price (local) | Value (USD) | Status | Key drivers |
|---|---|--:|--:|--:|---|---|
| ADD | **LRCX**<br><small>Lam Research</small> | 156 | 171.26 USD | $26,717 | Queued · NYSE/Nasdaq closed | analyst α +0.55 · trend -0.18 |
| ADD | **AMAT**<br><small>Applied Materials</small> | 78 | 290.09 USD | $22,627 | Queued · NYSE/Nasdaq closed | analyst α +0.66 · trend -0.14 |
| ADD | **INTC**<br><small>Intel</small> | 385 | 51.31 USD | $19,756 | Queued · NYSE/Nasdaq closed | analyst α +0.85 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| TRIM | **TSM**<br><small>TSMC</small> | 39 | 317.38 USD | $12,378 | Queued · NYSE/Nasdaq closed | quality +0.28 · analyst α -0.15 |
| ADD | **ASX**<br><small>ASE Technology</small> | 209 | 28.83 USD | $6,024 | Queued · NYSE/Nasdaq closed | momentum +0.35 · quality -0.28 · ⚠️ rich valuation |

</div>

Orders execute in the paper portfolio only while the listing's home market is open, with 5 bp cost. Otherwise they are queued and re-evaluated next hour.

## Signals for all 30 names

Sorted by score. **Weight** = current → target share of NAV. **Key drivers** = the two largest contributions to the score. Full reasoning for each name is in [Rationale by name](#rationale-by-name).

<div class="compact-table" markdown>

| Rating | Score | Name | Price | Analyst upside | De-biased α | 12-1 mom | vs 200DMA | RSI | Quality z | Weight | Order | Key drivers |
|---|--:|---|--:|--:|--:|--:|--:|--:|--:|--:|---|---|
| 🟢🟢 Strong Buy | +2.53 | **MU**<br><small>Micron Technology</small> | 743.75 USD | +104% | +6.5% | +223% | -7% | 50 | +0.12 | 10.5% → 10.0% | – | momentum +0.53 · analyst α +0.36 · ⚠️ cycle-peak P/E |
| 🟢🟢 Strong Buy | +1.43 | **AMAT**<br><small>Applied Materials</small> | 290.09 USD | +120% | +11.2% | +43% | -35% | 38 | +0.03 | 5.1% → 8.0% | ADD 78 | analyst α +0.66 · trend -0.14 |
| 🟢🟢 Strong Buy | +1.18 | **SK hynix**<br><small>000660.KS</small> | 1,125,000 KRW | – | +0.0% | +103% | -26% | 43 | +0.62 | 5.1% → 4.6% | – | quality +0.33 · momentum +0.30 · ⚠️ cycle-peak P/E, high σ(e) |
| 🟢🟢 Strong Buy | +1.16 | **INTC**<br><small>Intel</small> | 51.31 USD | +127% | +12.1% | +58% | -42% | 37 | -0.62 | 1.9% → 4.4% | ADD 385 | analyst α +0.85 · trend -0.25 · ⚠️ rich valuation, high σ(e) |
| 🟢🟢 Strong Buy | +1.02 | **MRVL**<br><small>Marvell Technology</small> | 149.14 USD | +97% | +4.7% | +86% | -23% | 45 | -0.12 | 4.3% → 4.3% | – | analyst α +0.27 · momentum +0.26 · ⚠️ rich valuation |
| 🟢🟢 Strong Buy | +0.96 | **LRCX**<br><small>Lam Research</small> | 171.26 USD | +119% | +10.6% | +41% | -39% | 36 | +0.02 | 2.4% → 5.8% | ADD 156 | analyst α +0.55 · trend -0.18 |
| 🟢 Buy | +0.43 | **Tokyo Electron**<br><small>8035.T</small> | 7,822 JPY | +95% | +4.8% | +43% | -25% | 41 | -0.28 | 1.8% → 2.4% | – | analyst α +0.31 · quality -0.18 |
| 🟢 Buy | +0.40 | **ASX**<br><small>ASE Technology</small> | 28.83 USD | +77% | +0.2% | +128% | -18% | 39 | -0.68 | 1.7% → 2.5% | ADD 209 | momentum +0.35 · quality -0.28 · ⚠️ rich valuation |
| 🟢 Buy | +0.38 | **KLAC**<br><small>KLA Corp</small> | 132.66 USD | +76% | +0.3% | +28% | -27% | 42 | +0.51 | 2.5% → 2.3% | – | quality +0.24 · momentum -0.10 |
| 🟢 Buy | +0.38 | **Infineon**<br><small>IFX.DE</small> | 44.77 EUR | +94% | +4.0% | +38% | -22% | 43 | -0.04 | 2.3% → 2.4% | – | analyst α +0.19 · quality -0.04 |
| 🟢 Buy | +0.25 | **TSM**<br><small>TSMC</small> | 317.38 USD | +74% | -0.1% | +38% | -21% | 36 | +0.58 | 3.6% → 2.0% | TRIM 39 | quality +0.28 · analyst α -0.15 |
| ⚪ Hold | +0.22 | **GFS**<br><small>GlobalFoundries</small> | 35.95 USD | +111% | +8.7% | +7% | -34% | 42 | -0.21 | 0.0% → 0.0% | – | analyst α +0.48 · momentum -0.14 |
| ⚪ Hold | +0.21 | **AMD**<br><small>Advanced Micro Devices</small> | 415.59 USD | +49% | -7.5% | +153% | -7% | 43 | -0.15 | 0.0% → 0.0% | – | momentum +0.41 · analyst α -0.36 |
| ⚪ Hold | +0.10 | **ARM**<br><small>Arm Holdings</small> | 156.42 USD | +85% | +0.2% | +46% | -34% | 42 | +0.04 | 0.0% → 0.0% | – | momentum +0.12 · trend -0.12 · ⚠️ rich valuation, high σ(e) |
| ⚪ Hold | +0.09 | **Advantest**<br><small>6857.T</small> | 25,125 JPY | +70% | -1.9% | +38% | -15% | 41 | +0.33 | 2.0% → 2.0% | – | analyst α -0.19 · quality +0.16 · ⚠️ rich valuation |
| ⚪ Hold | +0.06 | **ASML**<br><small>ASML Holding</small> | 1,271.90 USD | +65% | -2.8% | +39% | -20% | 40 | +0.42 | 1.9% → 1.9% | – | analyst α -0.23 · quality +0.18 |
| ⚪ Hold | -0.05 | **TER**<br><small>Teradyne</small> | 217.88 USD | +105% | +7.1% | +29% | -36% | 42 | -0.31 | 0.0% → 0.0% | – | analyst α +0.41 · quality -0.21 |
| ⚪ Hold | -0.06 | **ASMI**<br><small>ASM.AS</small> | 600.80 EUR | +88% | +2.7% | +30% | -25% | 39 | -0.10 | 0.0% → 0.0% | – | analyst α +0.12 · quality -0.06 |
| ⚪ Hold | -0.13 | **Disco**<br><small>6146.T</small> | 43,760 JPY | +87% | +2.9% | +4% | -30% | 45 | +0.06 | 0.0% → 0.0% | – | momentum -0.17 · analyst α +0.15 |
| ⚪ Hold | -0.16 | **Samsung**<br><small>005930.KS</small> | 169,600 KRW | – | +0.0% | +86% | -29% | 37 | -0.26 | 7.3% → 7.3% | – | momentum +0.23 · quality -0.16 · ⚠️ cycle-peak P/E |
| 🔴 Sell | -0.46 | **ENTG**<br><small>Entegris</small> | 134.80 USD | +29% | -11.6% | +60% | -4% | 45 | -0.02 | 0.0% → 0.0% | – | analyst α -0.55 · trend +0.21 |
| 🔴 Sell | -0.48 | **QCOM**<br><small>Qualcomm</small> | 145.87 USD | +33% | -10.3% | -2% | -14% | 38 | +0.70 | 0.0% → 0.0% | – | analyst α -0.48 · quality +0.43 |
| 🔴 Sell | -0.63 | **AVGO**<br><small>Broadcom</small> | 349.88 USD | +52% | -5.7% | -3% | -5% | 57 | +0.26 | 0.0% → 0.0% | – | momentum -0.30 · analyst α -0.27 |
| 🔴 Sell | -0.72 | **TXN**<br><small>Texas Instruments</small> | 259.04 USD | +25% | -12.0% | +73% | -4% | 41 | +0.24 | 0.0% → 0.0% | – | analyst α -0.85 · trend +0.25 |
| 🔴🔴 Strong Sell | -0.89 | **CDNS**<br><small>Cadence Design Systems</small> | 302.16 USD | +34% | -10.0% | -0% | -8% | 47 | +0.31 | 0.0% → 0.0% | – | analyst α -0.41 · momentum -0.23 |
| 🔴🔴 Strong Sell | -0.94 | **NVDA**<br><small>NVIDIA</small> | 119.13 USD | – | +0.0% | -7% | -40% | 29 | +0.47 | 0.0% → 0.0% | – | momentum -0.35 · trend -0.21 · ⚠️ oversold |
| 🔴🔴 Strong Sell | -1.05 | **SNPS**<br><small>Synopsys</small> | 447.04 USD | +27% | -11.8% | +0% | +1% | 53 | +0.14 | 0.0% → 0.0% | – | analyst α -0.66 · trend +0.32 |
| 🔴🔴 Strong Sell | -1.09 | **Shin-Etsu**<br><small>4063.T</small> | 5,301 JPY | +46% | -6.7% | +20% | -17% | 36 | -0.20 | 0.0% → 0.0% | – | analyst α -0.31 · momentum -0.12 |
| 🔴🔴 Strong Sell | -1.37 | **SMIC**<br><small>0981.HK</small> | 50.85 HKD | +89% | +4.3% | -34% | -20% | 50 | -0.99 | 0.0% → 0.0% | – | momentum -0.53 · quality -0.33 |
| 🔴🔴 Strong Sell | -2.79 | **AMKR**<br><small>Amkor Technology</small> | 28.95 USD | – | +0.0% | -18% | -47% | 38 | -1.00 | 0.0% → 0.0% | – | quality -0.43 · momentum -0.41 |

</div>

## Rationale by name

Click a name to expand the full reasoning behind its rating and quantity.

??? success "MU (MU) — 🟢🟢 Strong Buy, score +2.53"
    Within rebalance band of target 10.0%: no trade. Analyst target 1,520.02 USD vs 743.75 USD (+104%, 46 analysts); de-biased α +6.5% vs CAPM hurdle 14.0%. Downtrend -7% vs 200-day avg; 12-1 mom +223%; RSI 50. Quality z +0.12 (ROE 17%). ⚠️ cyclical-peak risk: fwd P/E 5.2 (ch.17-18).

??? success "AMAT (AMAT) — 🟢🟢 Strong Buy, score +1.43"
    **ADD 78 sh** → target 8.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 638.94 USD vs 290.09 USD (+120%, 36 analysts); de-biased α +11.2% vs CAPM hurdle 11.6%. Downtrend -35% vs 200-day avg; 12-1 mom +43%; RSI 38. Quality z +0.03 (ROE 36%).

??? success "SK hynix (000660.KS) — 🟢🟢 Strong Buy, score +1.18"
    Within rebalance band of target 4.6%: no trade. No reliable analyst target: α set to 0. Downtrend -26% vs 200-day avg; 12-1 mom +103%; RSI 43. Quality z +0.62 (ROE 44%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18); high firm-specific risk σ(e) 60% → smaller size.

??? success "INTC (INTC) — 🟢🟢 Strong Buy, score +1.16"
    **ADD 385 sh** → target 4.4% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 116.37 USD vs 51.31 USD (+127%, 43 analysts); de-biased α +12.1% vs CAPM hurdle 14.0%. Downtrend -42% vs 200-day avg; 12-1 mom +58%; RSI 37. Quality z -0.62 (ROE -0%). ⚠️ price implies 86% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 63% → smaller size.

??? success "MRVL (MRVL) — 🟢🟢 Strong Buy, score +1.02"
    Within rebalance band of target 4.3%: no trade. Analyst target 293.88 USD vs 149.14 USD (+97%, 43 analysts); de-biased α +4.7% vs CAPM hurdle 14.1%. Downtrend -23% vs 200-day avg; 12-1 mom +86%; RSI 45. Quality z -0.12 (ROE 19%). ⚠️ price implies 78% stage-1 growth (reverse DCF).

??? success "LRCX (LRCX) — 🟢🟢 Strong Buy, score +0.96"
    **ADD 156 sh** → target 5.8% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 375.06 USD vs 171.26 USD (+119%, 31 analysts); de-biased α +10.6% vs CAPM hurdle 12.6%. Downtrend -39% vs 200-day avg; 12-1 mom +41%; RSI 36. Quality z +0.02 (ROE 65%).

??? success "Tokyo Electron (8035.T) — 🟢 Buy, score +0.43"
    Within rebalance band of target 2.4%: no trade. Analyst target 15,275 JPY vs 7,822 JPY (+95%, 23 analysts); de-biased α +4.8% vs CAPM hurdle 12.8%. Downtrend -25% vs 200-day avg; 12-1 mom +43%; RSI 41. Quality z -0.28 (ROE 29%).

??? success "ASX (ASX) — 🟢 Buy, score +0.40"
    **ADD 209 sh** → target 2.5% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 51.00 USD vs 28.83 USD (+77%, 1 analysts); de-biased α +0.2% vs CAPM hurdle 11.9%. Downtrend -18% vs 200-day avg; 12-1 mom +128%; RSI 39. Quality z -0.68 (ROE 12%). ⚠️ price implies 69% stage-1 growth (reverse DCF).

??? success "KLAC (KLAC) — 🟢 Buy, score +0.38"
    Within rebalance band of target 2.3%: no trade. Analyst target 233.77 USD vs 132.66 USD (+76%, 26 analysts); de-biased α +0.3% vs CAPM hurdle 11.1%. Downtrend -27% vs 200-day avg; 12-1 mom +28%; RSI 42. Quality z +0.51 (ROE 87%).

??? success "Infineon (IFX.DE) — 🟢 Buy, score +0.38"
    Within rebalance band of target 2.4%: no trade. Analyst target 86.74 EUR vs 44.77 EUR (+94%, 23 analysts); de-biased α +4.0% vs CAPM hurdle 14.1%. Downtrend -22% vs 200-day avg; 12-1 mom +38%; RSI 43. Quality z -0.04 (ROE 6%).

??? success "TSM (TSM) — 🟢 Buy, score +0.25"
    **TRIM 39 sh** → target 2.0% of NAV (sized ∝ score ÷ σ(e), cap 10%). Analyst target 552.26 USD vs 317.38 USD (+74%, 20 analysts); de-biased α -0.1% vs CAPM hurdle 10.8%. Downtrend -21% vs 200-day avg; 12-1 mom +38%; RSI 36. Quality z +0.58 (ROE 35%).

??? note "GFS (GFS) — ⚪ Hold, score +0.22"
    Hold zone: not owned, no entry. Analyst target 76.00 USD vs 35.95 USD (+111%, 22 analysts); de-biased α +8.7% vs CAPM hurdle 12.4%. Downtrend -34% vs 200-day avg; 12-1 mom +7%; RSI 42. Quality z -0.21 (ROE 8%).

??? note "AMD (AMD) — ⚪ Hold, score +0.21"
    Hold zone: not owned, no entry. Analyst target 619.51 USD vs 415.59 USD (+49%, 50 analysts); de-biased α -7.5% vs CAPM hurdle 14.9%. Downtrend -7% vs 200-day avg; 12-1 mom +153%; RSI 43. Quality z -0.15 (ROE 7%).

??? note "ARM (ARM) — ⚪ Hold, score +0.10"
    Hold zone: not owned, no entry. Analyst target 288.70 USD vs 156.42 USD (+85%, 40 analysts); de-biased α +0.2% vs CAPM hurdle 19.6%. Downtrend -34% vs 200-day avg; 12-1 mom +46%; RSI 42. Quality z +0.04 (ROE 12%). ⚠️ price implies 113% stage-1 growth (reverse DCF); high firm-specific risk σ(e) 78% → smaller size.

??? note "Advantest (6857.T) — ⚪ Hold, score +0.09"
    Hold zone: keep any existing position, no new money. Analyst target 42,686 JPY vs 25,125 JPY (+70%, 21 analysts); de-biased α -1.9% vs CAPM hurdle 13.4%. Downtrend -15% vs 200-day avg; 12-1 mom +38%; RSI 41. Quality z +0.33 (ROE 58%). ⚠️ price implies 82% stage-1 growth (reverse DCF).

??? note "ASML (ASML) — ⚪ Hold, score +0.06"
    Hold zone: keep any existing position, no new money. Analyst target 2,096.77 USD vs 1,271.90 USD (+65%, 16 analysts); de-biased α -2.8% vs CAPM hurdle 12.3%. Downtrend -20% vs 200-day avg; 12-1 mom +39%; RSI 40. Quality z +0.42 (ROE 50%).

??? note "TER (TER) — ⚪ Hold, score -0.05"
    Hold zone: not owned, no entry. Analyst target 446.47 USD vs 217.88 USD (+105%, 15 analysts); de-biased α +7.1% vs CAPM hurdle 12.3%. Downtrend -36% vs 200-day avg; 12-1 mom +29%; RSI 42. Quality z -0.31 (ROE 20%).

??? note "ASMI (ASM.AS) — ⚪ Hold, score -0.06"
    Hold zone: not owned, no entry. Analyst target 1,128.53 EUR vs 600.80 EUR (+88%, 19 analysts); de-biased α +2.7% vs CAPM hurdle 13.2%. Downtrend -25% vs 200-day avg; 12-1 mom +30%; RSI 39. Quality z -0.10 (ROE 19%).

??? note "Disco (6146.T) — ⚪ Hold, score -0.13"
    Hold zone: not owned, no entry. Analyst target 81,730 JPY vs 43,760 JPY (+87%, 20 analysts); de-biased α +2.9% vs CAPM hurdle 11.5%. Downtrend -30% vs 200-day avg; 12-1 mom +4%; RSI 45. Quality z +0.06 (ROE 25%).

??? note "Samsung (005930.KS) — ⚪ Hold, score -0.16"
    Hold zone: keep any existing position, no new money. No reliable analyst target: α set to 0. Downtrend -29% vs 200-day avg; 12-1 mom +86%; RSI 37. Quality z -0.26 (ROE 11%). ⚠️ cyclical-peak risk: fwd P/E 3.9 (ch.17-18).

??? failure "ENTG (ENTG) — 🔴 Sell, score -0.46"
    Avoid: not owned. Analyst target 173.36 USD vs 134.80 USD (+29%, 11 analysts); de-biased α -11.6% vs CAPM hurdle 11.0%. Downtrend -4% vs 200-day avg; 12-1 mom +60%; RSI 45. Quality z -0.02 (ROE 6%).

??? failure "QCOM (QCOM) — 🔴 Sell, score -0.48"
    Avoid: not owned. Analyst target 194.13 USD vs 145.87 USD (+33%, 30 analysts); de-biased α -10.3% vs CAPM hurdle 11.9%. Downtrend -14% vs 200-day avg; 12-1 mom -2%; RSI 38. Quality z +0.70 (ROE 23%).

??? failure "AVGO (AVGO) — 🔴 Sell, score -0.63"
    Avoid: not owned. Analyst target 531.31 USD vs 349.88 USD (+52%, 47 analysts); de-biased α -5.7% vs CAPM hurdle 11.2%. Downtrend -5% vs 200-day avg; 12-1 mom -3%; RSI 57. Quality z +0.26 (ROE 31%).

??? failure "TXN (TXN) — 🔴 Sell, score -0.72"
    Avoid: not owned. Analyst target 324.71 USD vs 259.04 USD (+25%, 31 analysts); de-biased α -12.0% vs CAPM hurdle 10.8%. Downtrend -4% vs 200-day avg; 12-1 mom +73%; RSI 41. Quality z +0.24 (ROE 30%).

??? failure "CDNS (CDNS) — 🔴🔴 Strong Sell, score -0.89"
    Avoid: not owned. Analyst target 405.47 USD vs 302.16 USD (+34%, 26 analysts); de-biased α -10.0% vs CAPM hurdle 10.0%. Downtrend -8% vs 200-day avg; 12-1 mom -0%; RSI 47. Quality z +0.31 (ROE 22%).

??? failure "NVDA (NVDA) — 🔴🔴 Strong Sell, score -0.94"
    Avoid: not owned. No reliable analyst target: α set to 0. Downtrend -40% vs 200-day avg; 12-1 mom -7%; RSI 29. Quality z +0.47 (ROE 101%). ⚠️ oversold.

??? failure "SNPS (SNPS) — 🔴🔴 Strong Sell, score -1.05"
    Avoid: not owned. Analyst target 569.78 USD vs 447.04 USD (+27%, 26 analysts); de-biased α -11.8% vs CAPM hurdle 10.3%. Uptrend +1% vs 200-day avg; 12-1 mom +0%; RSI 53. Quality z +0.14 (ROE 7%).

??? failure "Shin-Etsu (4063.T) — 🔴🔴 Strong Sell, score -1.09"
    Avoid: not owned. Analyst target 7,763 JPY vs 5,301 JPY (+46%, 17 analysts); de-biased α -6.7% vs CAPM hurdle 10.8%. Downtrend -17% vs 200-day avg; 12-1 mom +20%; RSI 36. Quality z -0.20 (ROE 10%).

??? failure "SMIC (0981.HK) — 🔴🔴 Strong Sell, score -1.37"
    Avoid: not owned. Analyst target 95.99 HKD vs 50.85 HKD (+89%, 21 analysts); de-biased α +4.3% vs CAPM hurdle 7.3%. Downtrend -20% vs 200-day avg; 12-1 mom -34%; RSI 50. Quality z -0.99 (ROE 3%).

??? failure "AMKR (AMKR) — 🔴🔴 Strong Sell, score -2.79"
    Avoid: not owned. No reliable analyst target: α set to 0. Downtrend -47% vs 200-day avg; 12-1 mom -18%; RSI 38. Quality z -1.00 (ROE 9%).

## Current holdings

| Ticker | Company | Shares | Price | Value (USD) | Weight | Rating |
|---|---|---|---|---|---|---|
| MU | Micron Technology | 111 | 743.75 USD | $82,556 | 10.5% | Strong Buy |
| 005930.KS | Samsung Electronics | 458 | 169,600 KRW | $57,514 | 7.3% | Hold |
| AMAT | Applied Materials | 139 | 290.09 USD | $40,323 | 5.1% | Strong Buy |
| 000660.KS | SK hynix | 48 | 1,125,000 KRW | $39,983 | 5.1% | Strong Buy |
| MRVL | Marvell Technology | 225 | 149.14 USD | $33,556 | 4.3% | Strong Buy |
| TSM | TSMC | 89 | 317.38 USD | $28,247 | 3.6% | Buy |
| KLAC | KLA Corp | 150 | 132.66 USD | $19,899 | 2.5% | Buy |
| LRCX | Lam Research | 112 | 171.26 USD | $19,181 | 2.4% | Strong Buy |
| IFX.DE | Infineon Technologies | 383 | 44.77 EUR | $18,459 | 2.3% | Buy |
| 6857.T | Advantest | 100 | 25,125 JPY | $15,536 | 2.0% | Hold |
| ASML | ASML Holding | 12 | 1,271.90 USD | $15,263 | 1.9% | Hold |
| INTC | Intel | 285 | 51.31 USD | $14,625 | 1.9% | Strong Buy |
| 8035.T | Tokyo Electron | 300 | 7,822 JPY | $14,510 | 1.8% | Buy |
| ASX | ASE Technology | 470 | 28.83 USD | $13,548 | 1.7% | Buy |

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

1. **Expected return vs hurdle (ch.9, 27).** Analyst-implied return $E(r) = \text{target}/P - 1 + \text{dividend yield}$ at the live price. The CAPM hurdle is $k = r_f + \beta_{adj} \times MRP$ ($r_f$ = 3.99%, MRP = 5.5%, Blume-adjusted β). The raw α is $E(r) - k$. The cross-sectional mean (the Street's average optimism, currently 64.3%) is subtracted, and the remainder is shrunk ×0.25 (×half again if fewer than 5 analysts).
2. **Momentum & trend (ch.11–12).** 12-1-month momentum and price vs the 200-day average (z-scored), plus a −0.25 penalty when RSI(14) > 75.
3. **Quality (ch.19).** Weekly quality z-score: EBIT margin, ROE, FCF conversion and low accruals.
4. **Score** = cross-sectionally standardized $(0.4\,z_\alpha + 0.25\,z_{mom} + 0.2\,z_{quality} + 0.15\,z_{trend})$, where each $z$ is a rank-based normal score (robust to outliers). The score is therefore relative to the other 29 names. Ratings: Strong Buy ≥ 0.75, Buy ≥ 0.25, Hold, Sell ≤ -0.25, Strong Sell ≤ -0.75.
5. **Sizing (ch.8, 27).** Buy-rated names get $w_i \propto \text{score}_i / \sigma(e_i)$. This is Treynor-Black $\alpha/\sigma^2(e)$ with Grinold's $\alpha = IC \cdot \sigma \cdot z$. Caps: 10% per name and 35% per segment. Hold-rated positions are kept (capped). Sell-rated positions are exited.
6. **Capital allocation (ch.6).** Total equity is 90% of NAV when SOXX is above its 200-day average and 60% when below. The rest is held in cash (T-bills).
7. **Trading discipline.** Positions trade only when they drift more than max(0.5% of NAV, 20% of target), which limits hourly churn and costs.

**Limitations:** data may be delayed 15+ minutes; analyst targets and fundamentals refresh weekly; exchange holidays outside the US are inferred from data; no slippage model beyond the flat cost; backtest-free, rule-based model. See the [full analysis](../silicon-supply-chain/index.md) for the underlying research.
