# Table of Content
- [Table of Content](#table-of-content)
- [Introduction](#introduction)
- [`NumberOfMaximumLooterParties` Logic](#numberofmaximumlooterparties-logic)

# Introduction
Code for Bandit Density modification for TOR could be found in `TOR_Core\CSharpSourceCode\Models\TORBanditDensityModel.cs`

Currently, the development branch only offers modifications to:
* \*\*`NumberOfMaximumLooterParties`
* `NumberOfMaximumBanditPartiesAroundEachHideout`
* `NumberOfMaximumBanditPartiesInEachHideout`
* `NumberOfInitialHideoutsAtEachBanditFaction`
* `NumberOfMaximumHideoutsAtEachBanditFaction`

\*\* special logic applies

The only one of these that has any logic behind the values is `NumberOfMaximumLooterParties`. All other values map directly to the variable of that name in the native model.

# `NumberOfMaximumLooterParties` Logic
The TOR model determines the maximum number of looter parties based on three "phases" of a campaign:
* Early Campaign: up to day 9 of the campaign
  * Return Value = `NumberOfMaximumLooterPartiesEarly`
* Mid Campaign: from day 10 to day 19 of the campaign
  * Return Value = `NumberOfMaximumLooterParties`
* Late Campaign: starting at day 20 of the campaign
  * Return Value = `NumberOfMaximumLooterPartiesLate`