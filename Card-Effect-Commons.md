Card Effect Commons contains many commonly used functions and classes for card effects. This class will be the most used class when creating card effects.

## Can Use Effects

## Give Effect

## Keyword Effects

## Min/Max DP/Cost/Level
These classes are used to get the cards that meet the min/max requirements for DP/Cost/Level for certain effects.

    public static bool IsMaxCost(Permanent permanent, Player owner, bool IsDigimonOnly)

* used to check if the permanent is the has the highest play cost on owners field
> * permanent = the permanent (stack) being checked
> * owner = the player which board is being checked
> * IsDigimonOnly = determines if tamers will be checked as well

    public static bool IsMinCost(Permanent permanent, Player owner, bool IsDigimonOnly, Func<Permanent, bool> condition = null)

* used to check if the permanent is the has the lowest play cost on owners field
> * permanent = the permanent (stack) being checked
> * owner = the player which board is being checked
> * IsDigimonOnly = determines if tamers will be checked as well
> * condition = a permanent specific condition, OPTIONAL

### Cost


## Other
These classes are general functions used in various situations the main ones you may need to know about are:
* GameContextDetermination
* GetFromHashtable
* HashtableSetting
* RevealLibrary
* TrashDigivolutionCards
* TrashLinkCards

