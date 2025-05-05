# Organization
There is 1 script per card, these scripts are named the card ID (ex. BT20-001 = BT20_001). These are organized into folders of the Set Number (ex. BT20). Then placed into corresponding color folders. These colors are based on the left most color of a given card in the case of multi-colored cards.

# Default Script
Here is an example of a default script, it contains the basics of what you will need (in most cases). Below we will break down each section of the code and what it means.

    using System.Collections;
    using System.Collections.Generic;

    namespace DCGO.CardEffects
    {
        public class #SCRIPTNAME# : CEntity_Effect
        {
            public override List<ICardEffect> CardEffects(EffectTiming timing, CardSource card)
            {
                List<ICardEffect> cardEffects = new List<ICardEffect>();

                if (timing == EffectTiming.None)
                {
                    ActivateClass activateClass = new ActivateClass();
                    activateClass.SetUpICardEffect("", CanUseCondition, card);
                    activateClass.SetUpActivateClass(CanActivateCondition, ActivateCoroutine, -1, true, EffectDiscription());
                    cardEffects.Add(activateClass);

                    string EffectDiscription()
                    {
                        return "";
                    }

                    bool CanUseCondition(Hashtable hashtable)
                    {
                        return true;
                    }

                    bool CanActivateCondition(Hashtable hashtable)
                    {
                        return true;
                    }

                    IEnumerator ActivateCoroutine(Hashtable hashtable)
                    {
                        yield return null;
                    }
                }

                return cardEffects;
            }
        }
    }

## Usings
    using System.Collections;
    using System.Collections.Generic;

These are used to incorporate other namespaces within the code, you will generally use only these, though  using System may be added for MathF calls.

## Namespace 
This is the default namespace for card effects, for any new script you need to also add the set ID so it should look like this:

    namespace DCGO.CardEffects.BT20
    {
    
    }

## Class Name
The class name should always be named after the card ID replacing #SCRIPTNAME# with (ex. BT20_001). CEntity_Effect is the base class for effects, you should NEVER need to edit this.
    public class #SCRIPTNAME# : CEntity_Effect

## Card Effects Method
The only method in these classes return a list of effects for the card.

    public override List<ICardEffect> CardEffects(EffectTiming timing, CardSource card)
    {

    }

## Effect
These timing if statements indicate a unique effect on the card, this includes effects with multiple timings as they should be created as their own effects (Thanks Venusmon). See EffectTiming for more details.

    if (timing == EffectTiming.None)
    {

    }

# Card Effect Classes
Classes used when creating a new effect. There are several more used by other pre existing classes, but we are only going to cover the ones you may actually use here. The Activate Class is the most commonly used class

## Activate Class
Most commonly used effect class. Indicates and activated effect.
* SetUpICardEffect initializes the effect for use, parameters are as follows
> * String: Effect Name - short hand name for effect
> * Func<bool>: CanUseCondition - Bool return method for determining if the effect can trigger
> * CardSource: Card - reference to this cards CardSource Class

* SetUpActivateClass initializes the effect for activation, parameters are as follows
> * Func<bool>: CanActivateCondition - Bool return method for determining if the effect can activate
> * IEnumerator: ActivateCoroutine - IEnumerator for what the actual effect does
> * Int: MaxPerTurnCount - how many times per turn this effect can activate usually -1 or 1
> * Bool: isOptional - determines if effect is optional, will present user with "do you want to use X effect" popup
> * String: Effect Description - String returned method outlining the full text for the effect

* Adds the ActivateClass to the cardEffects list to be returned

    ActivateClass activateClass = new ActivateClass();
    activateClass.SetUpICardEffect("", CanUseCondition, card);
    activateClass.SetUpActivateClass(CanActivateCondition, ActivateCoroutine, -1, true, EffectDiscription());
    cardEffects.Add(activateClass);

## Add Skill Class

## Can Not Affected Class

## Can Not Be Destroyed Class

## Can Not Move Class

## Can Not Play Class

## Can Not Put Field Class

## Can Not Reduce Cost Class

## Can Not Return To Hand Class

## Can Not Return To Library Class

## Change Base Card Color Class

## Change Base Card Name Class

## Change Security Attack Class

## Disable Effect Class

## Immune from De-Digivolve Class

## Immune from DP Minus Class

## Immune from Stack Trashing class

## Treat as Digimon Class