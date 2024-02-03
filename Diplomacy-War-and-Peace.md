- [Introduction](#introduction)
- [Basics on the native algorithm](#basics-on-the-native-algorithm)
  - [Declaration of War](#declaration-of-war)
  - [Declaration of Peace](#declaration-of-peace)
  - [Reasons texts](#reasons-texts)
    - [War](#war)
    - [Peace](#peace)
- [What TOR has added to the basic algorithm](#what-tor-has-added-to-the-basic-algorithm)
  - [Aggression Score](#aggression-score)
- [Configuration values in tor\_config.xml](#configuration-values-in-tor_configxml)
  - [Declaration of War](#declaration-of-war-1)
    - [Formula:](#formula)
  - [Declaration of Peace](#declaration-of-peace-1)
    - [Formula:](#formula-1)

# Introduction
The purpose of this page is to explain the TOR modifications we made to the algorithm to declare war and also to declare peace.

# Basics on the native algorithm
This section explains some of the logic we have seen in the decompiled code as of January 2024 and gives a basic understanding of how the native algorithm works. There is likely a lot more to it than what we list here but these are the key factors that make a lot of sense.

The declaration of war and peace are both triggered on either a daily basis or when the player opens the Kingdom tab. The calculation will apply to both peace and war once for every clan between all factions with the faction in question (I think that's how this works).

## Declaration of War
Declaration of war is the key element that both triggers and also affects the way that peace is made, hence it is the value that the entire section is based on. Here are some of the basic pieces of information about how the algorithm works:

Declaration of War score input parameters:
* Faction 1 to compare
* Faction 2 to compare
* The clan to evaluate it with (the TOR algorithm ignores this)
* Output: text explaining the reason for war

The main factors that we were able to infer from the decompiled code that generates the war score are:
* Faction strength
* Culture of the two factions
* Distance between the two factions evaluated
* Potential plunder of the opposing faction
* War fatigue
  * From existing wars
  * Recovery from past wars
* Leader trait (Mercy vs. Valor)
* How many heroes from both factions are MIA (from being either prisoners or recovering from defeat)
* Length of time elapsed since the last conflict between both factions
* Faction attribute "Aggressiveness"

Some minor factors for declaring war:
* Tribute paid by a faction for previous wars

## Declaration of Peace
Declaration of Peace is based on the Declaration of War score with a few additions to it. The Declaration of Peace score starts by taking the negative value of the declaration of war (as it is the inverse of war) and then adds its values to it.

Factors in the Declaration of War score that specifically applies to Peace:
* If the player is declaring peace as the faction leader
* "Envy Score" or "Top Dog Score", as in how prosperous the two sides are compared to the rest of the world
* War fatigue

## Reasons texts
### War
* We are paying too much tribute to the {ENEMY_KINGDOM_INFORMAL_NAME}.
* It is a disgrace to keep paying tribute to the  {ENEMY_KINGDOM_INFORMAL_NAME}.
* {ENEMY_RULER.NAME} of the {ENEMY_KINGDOM_INFORMAL_NAME} is vile and dangerous. We must deal with {?ENEMY_RULER.GENDER}her{?}him{\\?} before it is too late.
* The  {ENEMY_KINGDOM_INFORMAL_NAME} may be strong but their lands are rich and ripe for the taking.
* Right now we are stronger than the {ENEMY_KINGDOM_INFORMAL_NAME}. We should strike while we can.
* We have been at peace too long. Our men grow restless.
* The {ENEMY_KINGDOM_INFORMAL_NAME} have occupied our ancestral lands and they oppress our kinfolk.
  * **NOTE:** The math doesn't actually know the history of ownership for these "ancestral lands"
* The {ENEMY_KINGDOM_INFORMAL_NAME} have been acting aggressively. We should teach them a lesson.
* The {ENEMY_KINGDOM_INFORMAL_NAME} will devour all of Calradia if we do not stop them.
### Peace
* The {ENEMY_KINGDOM_INFORMAL_NAME} are willing to pay considerable tribute
* Our clan's lands are vulnerable. I owe it to those under my protection to seek peace.
* Too many of our nobles are in captivity. We should make peace to free them.
* We need time to recover from the hardships of war.
* This war has gone on too long
* We have too many enemies. We need to make peace with at least some of them.
* {ENEMY_KINGDOM_INFORMAL_NAME} is currently more powerful than us. We need time to build up our strength.
* Our realm is currently doing well, but we stand to lose this wealth if we go on fighting.
* On balance, the gains we stand to make are not worth the costs and risks.
* Our borders are far from those of the enemy. It is too arduous to pursue this war.

# What TOR has added to the basic algorithm
Code for War and Peace modifications can be found in `TOR_Core\CSharpSourceCode\Models\TORDiplomacyModel.cs`

What TOR has added to both declaration of war and peace, alike but not equally, is the TOR Aggression Score.  Currently, the TOR Aggression Score only takes all heroes' religions into account.  We also apply some of the math we decompiled from the native formula and applied it to the TOR Aggression Score so that when it is added to the native score it doesn't end up either overwhelming the native score or get overwhelmed.

## Aggression Score
* Current TOR Aggression Score = Normalize(Religion Score) * Faction Strength * Faction Distance
  * Normalize(x) = normalize score to 0.0 to 1.0. In the case of religion it's an average religious aggression of all heroes in an empire with 1.0 as the most zealous.

# Configuration values in tor_config.xml
The content of tor_config.xml can be found in `{bannerlord_dir}\Modules\TOR_Core\ModuleData\tor_custom_xmls`.  It currently looks like:
```xml
<?xml version="1.0"?>
<TORConfiguration 
    FakeBannerFrequency="10"
    NumberOfTroopsPerFormationWithStandard="1"
    MaximumCustomResourceValue="5000"
    NumberOfMaximumLooterPartiesEarly="200"
    NumberOfMaximumLooterParties="400"
    NumberOfMaximumLooterPartiesLate="600"
    NumberOfMaximumBanditPartiesAroundEachHideout="24"
    NumberOfMaximumBanditPartiesInEachHideout="3"
    NumberOfInitialHideoutsAtEachBanditFaction="40"
    NumberOfMaximumHideoutsAtEachBanditFaction="80"
    MaximumNumberOfCareerPerkPoints="30"
    DeclareWarScoreMultiplierTor="8"
    DeclareWarScoreMultiplierNative="2"
    DeclarePeaceMultiplier="3"
/>
```
## Declaration of War
The values used for the declaration of war are:
* DeclareWarScoreMultiplierTor = a float multiplier to increase the value of TOR aggression for war
* DeclareWarScoreMultiplierNative = a float multiplier to increase the value of the native war score

### Formula:
Final War Score = (DeclareWarScoreMultiplierTor * TOR Aggression Score) + (DeclareWarScoreMultiplierNative * Native War Score)

## Declaration of Peace
The values used for the declaration of war are:
* (The above 2 scores for war)
* DeclarePeaceMultiplier = a float divider to decrease the DeclareWarScoreMultiplierTor value that is applied to the TOR Aggression score

**NOTE:** Since the native code intertwines the score of the Declaration of War and Peace, the formula reflects that relationship by reusing the same war multipliers in the peace formula. To help factions from running a holy crusade to the death, a divider is added to the TOR war multiplier to increase the likelihood of a declaration of peace.

### Formula:
Final Peace Score = (DeclareWarScoreMultiplierNative * Native Peace Score) - (TOR Aggression Score * DeclareWarScoreMultiplierTor / DeclarePeaceMultiplier)