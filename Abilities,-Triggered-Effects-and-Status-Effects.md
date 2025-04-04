#### Introduction 

The Old Realms has a spellcasting system in place, which can be used for executing (magical) abilities by the player and AI. In the following the concepts are delineated 



#### Template instantiation
Abilities, TriggeredEffects and StatusEffects, all of these are templated with a separated Template class. 
for example : 
AbilityTemplate -> create instance -> Ability

An AbilityTemplate is a serializable class to/from xml that defines the properties of an Ability. AbilityFactory loads and caches these templates, then creates instances of them.

#### Abilities and Ability Templates 
Ability is the base abstract class for anything that can be cast. It is the parent class for Spells, Prayers and CareerAbilities.
AbilityTemplates are loaded from xml (at game start), created by the Factory and attached to AbilityComponents (which is an AgentComponent) on mission load
AbilityManager and Abilitycomponents are responsible for lifecycle management, resource usage, crosshairs etc. for casting.

When cast, the ability fires and creates a game entity with an AbilityScript attached. Game entities and abilityscripts have a lifetime, can be instant, can live for a preset amount of seconds. They can move in the game world and have a visual representation (usually with a particle system, for example fireball traveling in a straight line). 

#### Triggered Effects
The AbilityScript is responsible for triggering the predefined TriggeredEffect from the AbilityTemplate, can be timer based or on collision for example
TriggeredEffect defines what happens when the condition is met depending on triggertype (time elapsed when on timer, or collision happening). It also has a visual representation (for example fireball explosion when colliding with something) it can deal damage or apply statuseffects

#### Status Effects
The StatusEffect lives on the agents and may change their behavior. It can deal damage over time (for example a poisoned status is applied to agent that deals damage over 10 seconds), alter the agent properties (slow down speed for example) or apply temporary attributes to the character.

#### Overview
```
AbilityFactory 
      └─Loads AbilityTemplates
          └─ Creates Ability instances
              └─ Attached to AbilityComponent (on agents)
AbilityComponent
     └─ Selects and casts Ability (either by player input or AI decisioning)
         └─ Ability creates entity with AbilityScript
             └─ Executes effects
                 └─ Applies to targets 
AbilityScript
     └─ Creates TriggeredEffects
         └─ Applies to targets
             └─ May create StatusEffects
```