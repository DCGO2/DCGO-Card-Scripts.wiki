Card Effect Commons contains many commonly used functions and classes for card effects. This class will be the most used class when creating card effects.

# Can Use Effects
Commonly used functions to determine if certain effects can be used. Most of these return True/False if the parameters meet the appropriate conditions to carry out the effect. These  effects are used most of the time within the CanUseCondition functions of card effects:

## Can Suspend for cost functions

    public static bool CanActivateSuspendCostEffect(CardSource card, bool includeBreeding = false)
    public static bool CanActivatePermanentSuspendCostEffect(Permanent permanent, bool includeBreeding = false)

> * card - reference to the card attempting to suspend (used on individual card effects to check if they can be suspended themselves)
> * permanent - reference to the permanent attempting to be suspended (used when target is not the card using the effect)
> * includeBreeding - determines if the breeding area should be included in the functions conditions

## Can Unsuspend for cost functions

    public static bool CanUnsuspend(Permanent permanent)

> * permanent - reference to the permanent attempting to be unsuspended

## Can Ignore Security battle

    public static bool CanUseIgnoreBattle(Hashtable hashtable, CardSource card)

> * hashtable - contains information about the security card
> * card - reference to the card attempting to use this function

## Was a card meeting conditions added as a digivolution source

    public static bool CanTriggerOnAddDigivolutionCard(
    Hashtable hashtable, 
    Func<Permanent, bool> permanentCondition, 
    Func<ICardEffect, bool> cardEffectCondition, 
    Func<CardSource, bool> cardCondition)

> * hashtable - contains information about the card added as a source (card added, card added to, effect used)
> * permanentCondition - conditions that need to be met for the permanent of the added source
> * cardEffectCondition - conditions that need to be met for the effect used to add the source
> * cardCondition - conditions that need to be met for the card that was added

## Can Trigger When Attacking effect functions

    public static bool CanTriggerOnAttack(Hashtable hashtable, CardSource card)
    public static bool CanTriggerOnPermanentAttack(Hashtable hashtable, Func<Permanent, bool> permanentCondition)

> * hashtable - contains information about the attack (attacking permanent, defending permanent)
> * card - reference to the card itself that is attacking
> * permanentConditions - conditions that need to be met for the attacking permanent

## Can trigger "when attack target switched" effect

    public static bool CanTriggerOnAttackTargetSwitch(Hashtable hashtable, CardSource card)
    public static bool CanTriggerOnPermanentAttackTargetSwitch(Hashtable hashtable, Func<Permanent, bool> permanentCondition)

> * hashtable - contains information about the attack
> * card - reference to the card itself that is attacking and was switched
> * permanentConditions - conditions that need to be met for the attacking permanent

## Can trigger "an effect adds a card to 1 player's hand" effect

    public static bool CanTriggerOnHandAdded(Hashtable hashtable, Player player, Func<ICardEffect, bool> cardEffectCondition)

> * hashtable - contains information about the card added
> * player - player in which the card was added
> * cardEffectCondition - conditions for the effect used to add the card

## Can trigger "When cards return to hand from trash" effects

    public static bool CanTriggerWhenOwnerCardsReturnToHandFromTrash(Hashtable hashtable, Func<CardSource, bool> cardCondition, CardSource card)
    public static bool CanTriggerWhenCardsReturnToHandFromTrash(Hashtable hashtable, Func<CardSource, bool> cardCondition, CardSource card)

> * hashtable - information about the card that was added from trash
> * cardCondtion - conditions for the card being returned to hand
> * card - reference to the card using the effect

## Can trigger "When cards return to library from trash" effects

    public static bool CanTriggerWhenOwnerCardsReturnToLibraryFromTrash(Hashtable hashtable, Func<CardSource, bool> cardCondition, CardSource card)
    public static bool CanTriggerWhenCardsReturnToLibraryFromTrash(Hashtable hashtable, Func<CardSource, bool> cardCondition, CardSource card)

> * hashtable - information about the card that was added from trash
> * cardCondtion - conditions for the card being returned to hand
> * card - reference to the card using the effect

## Trigger of On Deletion effects
There are many differences to on deletion effects based on how they are deleted or what you are checking for. You will find all the examples below.

### Can trigger [On Deletion] effect
    
    public static bool CanTriggerOnDeletion(Hashtable hashtable, CardSource card)

> * hashtable - contains information about the deletion (what and how)
> * card - reference to the card checking for the trigger of the on deletion

### Can trigger "when permanent is deleted" effect
    
    public static bool CanTriggerOnPermanentDeleted(Hashtable hashtable, Func<Permanent, bool> permanentCondition)

> * hashtable - contains information about the deletion (what and how)
> * permanentCondition - conditions for the permanent that was deleted

### Can trigger "when permanent is deleted by battle" effects
    
    public static bool IsByBattle(Hashtable hashtable)

> * hashtable - contains information about the deletion (what and how)

### Can trigger "when permanent is deleted by Effect" effects
    
    public static bool IsByEffect(Hashtable hashtable, Func<ICardEffect, bool> cardEffectCondition)

> * hashtable - contains information about the deletion (what and how)
> * cardEffectCondition - conditions for the permanent that was deleted

## Activation of On Deletion effects
There are many differences to on deletion effects based on how they are deleted or what you are checking for. You will find all the examples below.

### Can activate [On Deletion] effect(non ESS)
    
    public static bool CanActivateOnDeletion(CardSource card)

> * card - the card attempting to activate its On Deletion

### Can activate [On Deletion] effect(ESS)
    
    public static bool CanActivateOnDeletionInherited(Hashtable hashtable, CardSource card)

> * hashtable - contains information about the deletion (what and how)
> * card - the card attempting to activate its On Deletion

### Whether TopCard is in trash when check [On Deletion] effect
    
    public static bool IsTopCardInTrashOnDeletion(Hashtable hashtable)

> * hashtable - contains information about the deletion (what and how)

### Whether the card that uses the effect and the top card belonged to the same permanent
    
    public static bool IsTopCardSamePermanent(Hashtable hashtable, CardSource card)

> * hashtable - contains information about the deletion (what and how)
> * card - the card attempting to activate its On Deletion

### Can activate [On Deletion] effect that can activate if the permanent contains specific name
    
    public static bool CanActivateSelfOnDeletionWithContainingCardName(Hashtable hashtable, string name, CardSource card)

> * hashtable - contains information about the deletion (what and how)
> * name - name the card must contain to activate its On Deletion
> * card - the card attempting to activate its On Deletion

### Can activate [On Deletion] effect that can activate if the permanent contains specific trait
    
    public static bool CanActivateSelfOnDeletionWithContainingTrait(Hashtable hashtable, string name, CardSource card)

> * hashtable - contains information about the deletion (what and how)
> * name - trait the card must contain to activate its On Deletion
> * card - the card attempting to activate its On Deletion

### Can activate [On Deletion] effect that can activate if the permanent has specific colors
    
    public static bool CanActivateSelfOnDeletionWithCardColors(Hashtable hashtable, Func<List<CardColor>, bool> cardColorCondition, CardSource card)

> * hashtable - contains information about the deletion (what and how)
> * cardColorCondition - conditions for card color that must be met to activate its On Deletion
> * card - the card attempting to activate its On Deletion

### Can activate [On Deletion] effect that can activate if the permanent has Save text
    
    public static bool CanActivateSelefOnDeletionWithSaveText(Hashtable hashtable, CardSource card)

> * hashtable - contains information about the deletion (what and how)
> * card - the card attempting to activate its On Deletion

## Can trigger [On End Attack] effect

    public static bool CanTriggerOnEndAttack(Hashtable hashtable, CardSource card)

> * hashtable - contains information about the Attack
> * card - reference to the card attempting to use End of Attack

## Can trigger "when permanent moves" effect (moved refers to going from raising to battle area and visa versa)

    public static bool CanTriggerOnMove(Hashtable hashtable, Func<Permanent, bool> permanentCondition)

> * hashtable - contains information about the cards being moved
> * permanentCondition - conditions for the card being moved

## Can trigger "When card is returned to library bottom from this permanent due to effect" effect

    public static bool CanTriggerOnReturnToLibraryBottomDigivolutionCard(Hashtable hashtable, Func<CardSource, bool> cardCondition, CardSource card)

> * hashtable - contains information about the cards being moved
> * cardCondition - conditions for the card being returned
> * card - the specific card being returned

# Give Effect
These classes/functions are meant to give an effect to a player/permanent (stack). There are commonly given effects or custom effects. 
* These are NOT for status changes like DP reduction, Security Attack changes. But for entire effects like "Give opponents digimon '[On Deletion] Lose 1 memory.'".
* These are NOT for lasting effects, these are meant for effects that DO expire.

## Give Custom Effect
    public static void AddEffectToPermanent(Permanent targetPermanent, EffectDuration effectDuration, CardSource card, ICardEffect cardEffect, EffectTiming timing)
    public static void AddEffectToPlayer(EffectDuration effectDuration, CardSource card, ICardEffect cardEffect, EffectTiming timing, Func<EffectTiming, ICardEffect> getCardEffect = null)

These functions give a custom effect to a specific permanent or a blanket effect to a player. 

* AddEffectToPermanent (Gives effect to specified permanent)
> * targetPermanent - permanent selected to gain effect
> * effectDuration - an enum value indicating the duration the effect should maintain
> * card - reference to the card this effect came from
> * cardEffect - reference to the specific effect this given effect is granted from
> * timing - the timing of the given effect

* AddEffectToPlayer(Gives effect to specified player)
> * effectDuration - an enum value indicating the duration the effect should maintain
> * card - used to target the owner of the card
> * cardEffect - reference to the specific effect this given effect is granted from
> * timing - the timing of the given effect
> * getCardEffect - customizable specifics on what the effect does, OPTIONAL

## Give Effect To Player
Some commonly used effects to give to a player:

    public static IEnumerator GainCanNotReturnToDeckPlayerEffect(
    Func<Permanent, bool> permanentCondition,
    Func<ICardEffect, bool> cardEffectCondition,
    EffectDuration effectDuration,
    ICardEffect activateClass,
    string effectName)

> * permanentCondition - conditions that need met for permanent to gain the effect
> * cardEffectCondition - conditions for the effect used against the permanent
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function
> * effectName - name for the effect (used in log UI)

    public static IEnumerator GainCanNotAttackPlayerEffect(
    Func<Permanent, bool> attackerCondition, 
    Func<Permanent, bool> defenderCondition, 
    EffectDuration effectDuration, 
    ICardEffect activateClass, 
    string effectName)

> * attackerCondition - conditions that need to be met for attacking permanent
> * defenderCondition - conditions that need to be met for the defending permanent
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function
> * effectName - name for the effect (used in log UI)

    public static IEnumerator GainCanNotBeDeletedPlayerEffect(
    Func<Permanent, bool> permanentCondition, 
    Func<Permanent, Permanent, Permanent, CardSource, bool> canNotBeDestroyedByBattleCondition, 
    EffectDuration effectDuration, 
    ICardEffect activateClass, 
    string effectName)

> * permanentCondition - conditions that need met for permanent to gain the effect
> * canNotBeDestroyedByBattleCondition - conditions for the battle determining if the permanent can be deleted
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function
> * effectName - name for the effect (used in log UI)

    public static IEnumerator GainCanNotBlockPlayerEffect(
    Func<Permanent, bool> attackerCondition,
    Func<Permanent, bool> defenderCondition,
    EffectDuration effectDuration,
    ICardEffect activateClass,
    string effectName)

> * attackerCondition - conditions for the attacking permanent
> * defenderCondition - conditions for the defending permanent
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function
> * effectName - name for the effect (used in log UI)

    public static IEnumerator GainCanNotReturnToHandPlayerEffect(
    Func<Permanent, bool> permanentCondition, 
    Func<ICardEffect, bool> cardEffectCondition, 
    EffectDuration effectDuration, 
    ICardEffect activateClass, 
    string effectName)

> * permanentCondition - conditions that need met for permanent to gain the effect
> * cardEffectCondition - conditions for the effect used against the permanent
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function
> * effectName - name for the effect (used in log UI)

    public static IEnumerator GainCanNotSuspendPlayerEffect(
    Func<Permanent, bool> permanentCondition, 
    EffectDuration effectDuration, 
    ICardEffect activateClass, 
    bool isOnlyActivePhase, 
    string effectName)

> * permanentCondition - conditions that need met for permanent to gain the effect
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function
> * isOnlyActivePhase - whether or not it only works in the Active Phase
> * effectName - name for the effect (used in log UI)

    public static IEnumerator GainCanNotUnsuspendPlayerEffect(
    Func<Permanent, bool> permanentCondition, 
    EffectDuration effectDuration, 
    ICardEffect activateClass, 
    bool isOnlyActivePhase, 
    string effectName)

> * permanentCondition - conditions that need met for permanent to gain the effect
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function
> * isOnlyActivePhase - whether or not it only works in the Active Phase
> * effectName - name for the effect (used in log UI)

    public static IEnumerator ChangeSecurityDigimonCardDPPlayerEffect(
    Func<CardSource, bool> cardCondition, 
    int changeValue, 
    EffectDuration effectDuration, 
    ICardEffect activateClass)

> * cardCondition - conditions that need met for security card to be DP reduced
> * changeValue - amount of DP to change
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function

    public static Func<EffectTiming, ICardEffect> ChangeDigivolutionCostPlayerEffect(
    Func<Permanent, bool> permanentCondition,
    Func<CardSource, bool> cardCondition,
    Func<SelectCardEffect.Root, bool> rootCondition,
    int changeValue,
    bool setFixedCost,
    ICardEffect activateClass)

> * permanentCondition - conditions that need met for permanent to digivolve on
> * cardCondition - conditions that need met for card to digivolve into
> * rootCondition - conditions that need met for the root location of the digivolution (hand, trash, deck)
> * changeValue - cost of digivolution
> * setFixedCost - is digivolution cost fixed
> * activateClass - reference to the effect that gave it this function

    public static IEnumerator ChangeDigimonDPPlayerEffect(
    Func<Permanent, bool> permanentCondition, 
    int changeValue, 
    EffectDuration effectDuration, 
    ICardEffect activateClass)

> * permanentCondition - conditions that need met for permanent change DP
> * changeValue - value of DP change
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function

    public static IEnumerator ChangePlayCostPlayerEffect(
    Func<Permanent, bool> permanentCondition,
    int changeValue,
    bool setFixedCost,
    EffectDuration effectDuration,
    ICardEffect activateClass)

> * permanentCondition - conditions that need met for permanent change DP
> * changeValue - value of play cost change
> * setFixedCost - is cost fixed
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function

    public static IEnumerator ChangeDigimonSAttackPlayerEffect(
    Func<Permanent, bool> permanentCondition, 
    int changeValue, 
    EffectDuration effectDuration, 
    ICardEffect activateClass)

> * permanentCondition - conditions that need met for permanent change Security Attack
> * changeValue - value of security attack change
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function

    public static IEnumerator InvertDigimonSAttackPlayerEffect(
    Func<Permanent, bool> permanentCondition,
    int changeValue,
    EffectDuration effectDuration,
    ICardEffect activateClass)

> * permanentCondition - conditions that need met for permanent change Security Attack
> * changeValue - value of security attack invert change
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function

    public static Func<EffectTiming, ICardEffect> GainIgnoreDigivolutionRequirementPlayerEffect(
    Func<Permanent, bool> permanentCondition, 
    Func<CardSource, bool> cardCondition, 
    bool ignoreDigivolutionRequirement, 
    int digivolutionCost, 
    ICardEffect activateClass)

> * permanentCondition - conditions that need met for permanent to digivolve on
> * cardCondition - conditions that need met for card to digivolve into
> * ignoreDigivolutionRequirement - should digivolution requirements be ignored
> * digivolutionCost - cost of digivolution
> * activateClass - reference to the effect that gave it this function

    public static IEnumerator GainImmuneFromDPMinusPlayerEffect(
    Func<Permanent, bool> permanentCondition, 
    Func<ICardEffect, bool> cardEffectCondition, 
    EffectDuration effectDuration, 
    ICardEffect activateClass, 
    string effectName)

> * permanentCondition - conditions that need met for permanent to gain effect
> * cardCondition - conditions that need met for card to gain effect
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function
> * effectName - name for the effect (used in log UI)

## Give Effect To Permanent
Some commonly used effects to give to a specific Permanent (stack):

    public static IEnumerator GainCanNotReturnToDeck(
    Permanent targetPermanent, 
    Func<ICardEffect, bool> cardEffectCondition, 
    EffectDuration effectDuration, 
    ICardEffect activateClass, 
    string effectName)

> * targetPermanent - reference to the affected permanent
> * cardEffectCondition - conditions for the effect used against the permanent
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function
> * effectName - name for the effect (used in log UI)

    public static IEnumerator GainCanNotAttack(
    Permanent targetPermanent,
    Func<Permanent, bool> defenderCondition,
    EffectDuration effectDuration,
    ICardEffect activateClass,
    string effectName)

> * targetPermanent - reference to the affected permanent
> * defenderCondition - conditions that need to be met for the defending permanent
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function
> * effectName - name for the effect (used in log UI)

    public static IEnumerator GainCanNotBeAttacked(
    Permanent targetPermanent,
    Func<Permanent, bool> attackerCondition,
    EffectDuration effectDuration,
    ICardEffect activateClass,
    string effectName)

> * targetPermanent - reference to the affected permanent
> * attackerCondition - conditions that need to be met for the attacking permanent
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function
> * effectName - name for the effect (used in log UI)

    public static IEnumerator GainCanNotBeBlocked(
    Permanent targetPermanent,
    Func<Permanent, bool> defenderCondition,
    EffectDuration effectDuration,
    ICardEffect activateClass,
    string effectName)

> * targetPermanent - reference to the affected permanent
> * defenderCondition - conditions for the defending permanent
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function
> * effectName - name for the effect (used in log UI)

    public static IEnumerator GainCanNotBeDeletedByBattle(
    Permanent targetPermanent, 
    Func<Permanent, Permanent, Permanent, CardSource, bool> canNotBeDestroyedByBattleCondition, 
    EffectDuration effectDuration, 
    ICardEffect activateClass, 
    string effectName)

> * targetPermanent - reference to the affected permanent
> * canNotBeDestroyedByBattleCondition - conditions for the battle determining if the permanent can be deleted
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function
> * effectName - name for the effect (used in log UI)

    public static IEnumerator GainCanNotBeDeletedByEffect(
    Permanent targetPermanent, 
    Func<ICardEffect, bool> cardEffectCondition, 
    EffectDuration effectDuration, 
    ICardEffect activateClass, 
    string effectName)

> * targetPermanent - reference to the affected permanent
> * canNotBeDestroyedByBattleCondition - conditions for the battle determining if the permanent can be deleted
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function
> * effectName - name for the effect (used in log UI)

    public static IEnumerator GainCanNotBlock(
    Permanent targetPermanent, 
    Func<Permanent, bool> attackerCondition, 
    EffectDuration effectDuration, 
    ICardEffect activateClass, 
    string effectName)

> * targetPermanent - reference to the affected permanent
> * attackerCondition - conditions for the attacking permanent
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function
> * effectName - name for the effect (used in log UI)

    public static IEnumerator GainCanNotReturnToHand(
    Permanent targetPermanent, 
    Func<ICardEffect, bool> cardEffectCondition, 
    EffectDuration effectDuration, 
    ICardEffect activateClass, 
    string effectName)

> * targetPermanent - reference to the affected permanent
> * cardEffectCondition - conditions for the effect used against the permanent
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function
> * effectName - name for the effect (used in log UI)

    public static IEnumerator GainCantUnsuspendNextActivePhase(
    Permanent targetPermanent, 
    ICardEffect activateClass)

> * targetPermanent - reference to the affected permanent
> * activateClass - reference to the effect that gave it this function

    public static IEnumerator GainCantUnsuspendUntilOpponentTurnEnd(
    Permanent targetPermanent, 
    ICardEffect activateClass)

> * targetPermanent - reference to the affected permanent
> * activateClass - reference to the effect that gave it this function

    public static IEnumerator GainCanNotUnsuspend(
    Permanent targetPermanent, 
    EffectDuration effectDuration, 
    ICardEffect activateClass, 
    Func<bool> condition, 
    string effectName)

> * targetPermanent - reference to the affected permanent
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function
> * condition - conditions to be met in order to not unsuspend
> * effectName - name for the effect (used in log UI)

    public static IEnumerator ChangeDigimonDP(
    Permanent targetPermanent, 
    int changeValue, 
    EffectDuration effectDuration, 
    ICardEffect activateClass)

> * targetPermanent - reference to the affected permanent
> * changeValue - value of DP change
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function

    public static IEnumerator ChangeDigimonLinkMax(
    Permanent targetPermanent, 
    int changeValue, 
    EffectDuration effectDuration, 
    ICardEffect activateClass)

> * targetPermanent - reference to the affected permanent
> * changeValue - value of link max change
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function

    public static IEnumerator ChangeBaseDigimonDP(
    Permanent targetPermanent, 
    int changeValue, 
    EffectDuration effectDuration, 
    ICardEffect activateClass)

> * targetPermanent - reference to the affected permanent
> * changeValue - value of DP change
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function

    public static IEnumerator ChangeDigimonSAttack(
    Permanent targetPermanent,  
    int changeValue, 
    EffectDuration effectDuration, 
    ICardEffect activateClass)

> * targetPermanent - reference to the affected permanent
> * changeValue - value of security attack change
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function

    public static IEnumerator InverteDigimonSAttack(
    Permanent targetPermanent,  
    int changeValue,
    EffectDuration effectDuration,
    ICardEffect activateClass)

> * targetPermanent - reference to the affected permanent
> * changeValue - value of security attack invert change
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function

    public static IEnumerator GainImmuneFromDPMinus(
    Permanent targetPermanent,  
    Func<ICardEffect, bool> cardEffectCondition, 
    EffectDuration effectDuration, 
    ICardEffect activateClass, 
    string effectName)

> * targetPermanent - reference to the affected permanent
> * cardEffectCondition- conditions that need met for the card effect used
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function
> * effectName - name for the effect (used in log UI)

    public static IEnumerator BecomeDigimonThatCantDigivolve(
    Permanent targetPermanent, 
    int DP, 
    EffectDuration effectDuration, 
    ICardEffect activateClass)

> * targetPermanent - reference to the affected permanent
> * DP - Base DP of newly created Digimon
> * effectDuration - enum indicating how long the effect lasts
> * activateClass - reference to the effect that gave it this function

# Keyword Effects

# Min/Max DP/Cost/Level
These classes are used to get the cards that meet the min/max requirements for DP/Cost/Level for certain effects.

## Cost
    public static bool IsMaxCost(Permanent permanent, Player owner, bool IsDigimonOnly)

* used to check if the permanent has the highest play cost on owners field
> * permanent = the permanent (stack) being checked
> * owner = the player which board is being checked
> * IsDigimonOnly = determines if tamers will be checked as well

    public static bool IsMinCost(Permanent permanent, Player owner, bool IsDigimonOnly, Func<Permanent, bool> condition = null)

* used to check if the permanent has the lowest play cost on owners field
> * permanent = the permanent (stack) being checked
> * owner = the player which board is being checked
> * IsDigimonOnly = determines if tamers will be checked as well
> * condition = a permanent specific condition, OPTIONAL

## DP
    public static bool IsMaxDP(Permanent permanent, Player owner, Func<Permanent, bool> permanentCondition)

* used to check if the permanent has the highest DP on owners field
> * permanent = the permanent (stack) being checked
> * owner = the player which board is being checked
> * permanentCondition = a permanent specific condition

    public static bool IsMinDP(Permanent permanent, Player owner, Func<Permanent, bool> condition = null)

* used to check if the permanent is the lowest play cost on owners field
> * permanent = the permanent (stack) being checked
> * owner = the player which board is being checked
> * condition = a permanent specific condition, OPTIONAL

## Level
    public static bool IsMaxLevel(Permanent permanent, Player owner)
    public static bool IsMinLevel(Permanent permanent, Player owner)

* used to check if the permanent is the highest/lowest level on owners field
> * permanent = the permanent (stack) being checked
> * owner = the player which board is being checked

    public static bool IsMinLevelBoard(Permanent permanent)
* used to check if the permanent is the lowest level on the field
> * permanent = the permanent (stack) being checked

# Other
These classes are general functions used in various situations the main ones you may need to know about are:
* GameContextDetermination
* GetFromHashtable
* HashtableSetting
* RevealLibrary
* TrashDigivolutionCards
* TrashLinkCards

