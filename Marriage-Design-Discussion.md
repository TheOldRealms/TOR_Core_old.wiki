# Table of Content
1. [Introduction](#introduction)
2. [Basic assumptions](#basic-assumptions)

# Introduction
This page is for an open academic discussion about designing marriage (and by default death/birth) mechanics regarding the world of TOR in Bannerlord. This currently has no targeted release as it is a very complex topic that can have game-breaking consequences with the introduction of new content. 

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