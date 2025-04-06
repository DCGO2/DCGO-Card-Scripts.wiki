Card Effect Commons contains many commonly used functions and classes for card effects. This class will be the most used class when creating card effects.

# Can Use Effects
Commonly used functions to determine if certain effects can be used. Most of these return True/False if the parameters meet the appropriate conditions to carry out the effect. These effects are used most of the time within the CanUseCondition functions of card effects find them all [Here](https://github.com/DCGO2/DCGO-Card-Scripts/wiki/Card-Effect-Commons-‐-Can-Use-Effects).

# Give Effect
These classes/functions are meant to give an effect to a player/permanent (stack). There are commonly given effects or custom effects. 
* These are NOT for status changes like DP reduction, Security Attack changes. But for entire effects like "Give opponents digimon '[On Deletion] Lose 1 memory.'".
* These are NOT for lasting effects, these are meant for effects that DO expire.

Find them all [Here](https://github.com/DCGO2/DCGO-Card-Scripts/wiki/Card-Effect-Commons-‐-Give-Effects).

# Keyword Effects
Methods to give a permanent or a player a specific keyword. Each keyword has specific conditions for activation and timing you can find details on each [Here](https://github.com/DCGO2/DCGO-Card-Scripts/wiki/Card-Effect-Commons-‐-Keyword-Effects).

# Min/Max DP/Cost/Level
Methods to determine the Digimon with the lowest/highest DP, Cost, Level [Here](https://github.com/DCGO2/DCGO-Card-Scripts/wiki/Card-Effect-Commons-‐-Min-Max-Level,-DP,-Cost)

# Other
These classes are general functions used in various situations the main ones you may need to know about are:
* GetFromHashtable
* HashtableSetting
* RevealLibrary
* TrashDigivolutionCards
* TrashLinkCards

### Game Context Determination
Helpful functions to determine the current game state including what is on board, trash, hand, Etc. Examples of each can be found [Here](https://github.com/DCGO2/DCGO-Card-Scripts/wiki/Card-Effect-Commons-‐-Game-Context-Determination)

### Reveal Library
Helpful functions to reveal cards from the deck and perform various actions with them (add to hand, trash, place back on top/bottom). Examples of each can be found [Here](https://github.com/DCGO2/DCGO-Card-Scripts/wiki/Card-Effect-Commons-‐-Reveal-Library)