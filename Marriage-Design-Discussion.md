# Table of Content
1. [Introduction](#introduction)
2. [References](#references)
2. [Basic assumptions](#basic-assumptions)
3. [Marriage considerations](#marriage-considerations)
4. [Death considerations](#death-considerations)

# Introduction
This page is for an open academic discussion about designing marriage (and by default death/birth) mechanics regarding the world of TOR in Bannerlord. This currently has no targeted release as it is a very complex topic that can have game-breaking consequences with the introduction of new content. 

Here is the current branch it is in: [wip_marriageMechanics](https://github.com/TheOldRealms/TOR_Core/tree/wip_marriageMechanics)

# References
* [Marry Anyone](https://www.nexusmods.com/mountandblade2bannerlord/mods/1483)
  * [GitHub code repository](https://github.com/RoGreat/MarryAnyone)
* [Default marriage mechanics of Bannerlord](https://gamerempire.net/mount-and-blade-2-bannerlord-marriage-system-guide/)

# Basic assumptions
Due to the complexity of the entire mechanics, the base mechanics should be recycled and have extra rules built on top of them. The main mechanics are so complicated that consequences will be missed if we start from scratch.

Assuming that we can accept all the base marriage ruleset from TaleWorlds, we can start with the following marriage model:
```csharp
    public class TORMarriageModel : DefaultMarriageModel
    {
        public override bool IsCoupleSuitableForMarriage(Hero firstHero, Hero secondHero)
        {
            var baseDecision = base.IsCoupleSuitableForMarriage(firstHero, secondHero);

            var finalDecision = baseDecision && 
                GeneralTorMarriageRuleSet(firstHero, secondHero);

            return finalDecision;
        }

        public override bool IsSuitableForMarriage(Hero maidenOrSuitor)
        {
            var baseDecision = base.IsSuitableForMarriage(maidenOrSuitor);

            var finalDecision = baseDecision && 
                GeneralTorMarriageRuleSet(CharacterObject.PlayerCharacter.HeroObject, maidenOrSuitor) &&
                HeroSpecificTorMarriageRuleSet(maidenOrSuitor);

            return finalDecision;
        }

        protected bool GeneralTorMarriageRuleSet(Hero firstHero, Hero secondHero)
        {
            // New Rules
            return true;
        }

        protected bool HeroSpecificTorMarriageRuleSet(Hero maidenOrSuitor)
        {
            // New Rules
            return true;
        }
    }
```

# Marriage considerations
There are some very interesting design choices to keep in mind while doing things. Some mods already exist that explore a lot of these and can be used as case studies of what should be avoided.

## Existing Mod to learn from:
* [Marry Anyone](https://www.nexusmods.com/mountandblade2bannerlord/mods/1483)
  * [GitHub code repository](https://github.com/RoGreat/MarryAnyone)

## General points to consider
* Allowing faction leaders to marry is a bad idea
  * I tried this once and that person just straight up disappeared from the world...
  * This might be due to the fact that my hero doesn't belong to a clan and marrying a female automatically takes the maid to the hero's faction
  * This might force the leader to abdicate their rule
* Allowing clan leaders to marry will create power problems
  * Clan leaders can approve their own marriage and force hero to pay them... which sounds like almost selling oneself as slave?
  * Clan leader will likely have to leave clan when married... should the player be asked to join maiden or suitor's clan when marrying?

## TOR specific considerations
* Not all races should be compatible
  * Bretonnians should be allowed to only cross marry culture of Empire
* Undeads like Vampires shouldn't have children
  * Should they be allowed to marry at all?
  * If they can marry, can they marry within their faction?

# Death considerations
* Certain characters should be marked as immortal as their death will at very minimum break immersion, if not break game mechanics
* Some races have a VERY long lifespan, like wood elves, how are we going to handle life, death, and heir?