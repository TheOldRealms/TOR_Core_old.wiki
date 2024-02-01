The purpose of this page is to explain the TOR modifications we made to the algorithm to declare war and also to declare peace.

# Basics on the native algorithm
This section explains some of the logic we have seen in the decompiled code as of January 2024 and gives a basic understanding of how the native algorithm works. There is likely a lot more to it than what we list here but these are the key factors that make a lot of sense.

## Declaration of War
Declaration of war is the key element that both triggers and also affects the way that peace is made, hence it is the value that the entire section is based on. Here are some of the basic pieces of information about how the algorithm works:

Declaration of War score input parameters:
* Faction 1 to compare
* Faction 2 to compare
* The clan to evaluate it with (the TOR algorithm ignores this)
Output: text explaining the reason for war

The main factors that we were able to infer from the decompiled code that generates the war score are:
* Faction strength
* Distance between the two factions evaluated
* Potential plunder of the opposing faction
* War fatigue
  * From existing wars
  * Recovery from past wars
* Leader trait (Mercy vs. Valor)
* How many heroes from both factions are MIA (from either being either prisoners or recovering from defeat)
* Length of time elapsed since the last conflict between both factions

Some minor factors for declaring war:
* Tribute paid by a faction for previous wars

# What TOR has added to the basic algorithm

# Configuration values in tor_config.xml