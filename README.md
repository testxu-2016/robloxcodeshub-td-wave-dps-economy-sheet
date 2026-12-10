# RobloxCodesHub — Tower Defense Early-Wave Economy & DPS Efficiency Math

In modern [tower defense](https://en.wikipedia.org/wiki/Tower_defense) wave modes, losing on Wave 15 rarely comes from weak endgame units—it happens because players misjudge upgrade efficiency between Waves 1 and 8.

## 1. Two Core Quantitative Metrics

Evaluating every placement and upgrade step through two simple ratios removes guesswork:

1. **Farm Payback Waves ([ROI](https://en.wikipedia.org/wiki/Return_on_investment)):**
   ```text
   PaybackWaves = UpgradeCost / AddedIncomePerWave
   ```
   Any economy upgrade whose payback exceeds the remaining waves in the match yields negative net gold and should be skipped.
2. **Marginal Cost Efficiency (`ΔDPS / Gold`):**
   ```text
   Efficiency = (DPS_next - DPS_curr) / UpgradeCost
   ```
   Early waves reward cheap AoE or Hill anti-air breakpoints with high `ΔDPS / Gold`, whereas late boss waves shift priority to raw peak DPS per placement slot.

## 2. Unit Role & Wave Wiki Reference

Players planning wave-by-wave upgrade paths and unit roles across air, bleed, and support slots can consult the [Anime Crusaders X Wiki](https://robloxshirtmaker.online/anime-crusaders-x-wiki) on **RobloxCodesHub**.
