## Outstanding questions
* New phase order: Strategy -> Orders -> Deployment -> Combat -> Maintenance
  * Combat as a main phase would only allow one combat per player per cycle? Choose a location and go?
  * Should combat be before or after deployment?
    * Combat after deployment would allow players to react to placements before cycle effects trigger
    * Still makes wings interesting either way
    * Before deployment means you would not be able to react to your opponent's plays without wings
  * Should combat be a subphase of the Orders phase, started by spending an action?
    * Subphases can be complicated, increases mental burden
    * Harder to balance; makes for weird, swingy places in the game where a player might have a lot of activates and no way to use them, or a player can get attacked multiple times with no ability to defend
  * Should passing in combat be the same as retreating? Probably not, just treat passing like normal with the option to retreat

## Renames
* Actions are now Orders
* The Action phase is now the Order phase
* Capital Ships are now Flagships

## Burn and First Player marker
* Burn is removed from all cards
* There is a First Player marker
* At the start of the game, the first player is determined by one player calling a side and the other flipping the marker
* The winner of the toss takes the marker and is the first player for the first cycle
* At the end of the maintenance phase, the first player marker is given to the other player

## New Maneuver order rules
* The Maneuver order now reads: "Choose a location. You may move your capital ship and any mobile assets you control at the chosen location to an adjacent location. For each asset moved, you must pay $1."

## Spending Energy
* Outside of the combat phase, energy may be spent from any card on a flagship to pay for abilities attached to or on the flagship.
* Inside combat, energy costs may only be paid using energy on the card that has the ability.

## Combat phase
* Exists between the Deployment phase and the Maintenance phase
* Starting with the first player, the active player selects a location and initiates combat there
* Each player only gets to choose one location to initiate combat at, and may pass their opportunity
* Combat takes place over multiple actions, alternating between players
* Available actions are:
  * Bring online (flip over) a card you control at the location, paying all costs
  * Transfer power from any one upgrade you control to any other upgrades you control
  * Resolve one Combat ability you control, paying all costs (energy costs may only be paid with energy on the card with the ability)
  * Retreat, giving one VP to your opponent and ending combat (the player who retreats 'loses' the combat, and the player who does not 'wins' the combat)
  * Pass. You may no longer take any action other than 'retreat' this combat. If both players pass, combat ends in a cease-fire, and no win/loss effects happen
* After combat actions are over, remove all energy from cards that cannot store energy, and remove excess energy from cards that are over capacity
* Once both players have had a chance to initiate and resolve combat and energy is removed, combat phase ends

## Asset, Upgrade and Crew changes
* A new icon indicating whether to deploy a card online, offline, or player choice is present
* When a card is deployed online or is brought online during gameplay, the owning player must pay the card's cost
* When a card is deployed online, the deploying player may move energy or resources to it if it can store them, up to capacity
* When a card is deployed offline, the player does not pay the card's cost

## Pictographs  
Pictographs are composed of a number of symbols that give them meaning:
* Main Symbol: Crossed swords, damage, etc. A pictograph with only a main symbol is an action of that type. For instance, crossed swords denote a combat action, which may be used as an action during combat.
* Resolution Modifier: There are two of these. The first looks like a shield wrapping the bottom of the main symbol. It denotes an *interrupt* effect. These effects resolve *before* any action of the same main symbol, in player priority. The second modifier looks like a horizontal circle with an orbiting arrow wrapping the bottom of the main symbol. This denotes a *reaction* effect. These effects resolve *after* any action of the same main symbol, in player priority. NOTE: Interrupts and reactions are only triggered by your own actions, unless modified.
* Resolution Attribute Modifiers: These appear to the bottom left or right of a resolution modifier. The first appears to the left and looks like a skull. This denotes that the effect it is attached to triggers from *enemy* actions of the same main symbol, instead of yours. The second appears to the right and looks like a lock. This denotes that the effect *must* be resolved; interrupts and reactions are normally optional.
* Damage Modifiers: These appear to the bottom left or right of a damage symbol. The first appears to the left and looks like a shattered shield. This denotes that this damage is unblockable (cannot be canceled). The second appears to the right and looks like a crosshair. This denotes that this damage is precise (can be assigned to a target of the attacker's choice).
* Cargo Modifier: This looks like a box around either the resource, energy, or ammo symbols. This denotes that this card has the capacity to hold the associated cube. When the cargo modifier is used as part of an effect resolution, it means that the player stores that many cubes of the appropriate type on the card. When it is not part of an effect resolution, it simply means the card can hold the cubes (they must arrive on the card by some other effect).  

Reference list of the currently used main symbols:  
* Circle with opposing arrows at 12 and 6: Cycle. This is an action triggered by the framework that takes place at the end of each cycle.
* Crossed swords: Combat action. This is an action the controlling player can take as one of his actions during combat.
* Explosion: Damage. If part of an effect, the resolving player passes that amount of damage to his opponent, who must assign it to cards he controls at the location the effect is resolving at. If the main symbol of a reaction or interrupt, the effect resolves when a player is assigning damage to his cards (including when the opponent chooses the target in the case of precise damage).
* Dollar sign: Resources. If part of a cost to trigger an effect, the player must remove that many resource cubes from their resource bank to trigger the effect. If in a cargo modifier, the player places that many resource cubes on the card that owns the effect.
* Energy bolt: Energy. If part of a cost to trigger an effect, the player must remove that many energy cubes from the card that owns the effect to trigger the effect. If in a cargo modifier, the player places that many energy cubes on the card that owns the effect.
* Pair of bullets: Ammo. If part of a cost to trigger an effect, the player must remove that many ammo cubes from the card that owns the effect to trigger the effect. If in a cargo modifier, the player places that many ammo cubes on the card that owns the effect.
* Up arrow: Online. If in the upper right of a card, it means this card must be paid for immediately and deployed face up. When the main symbol of an interrupt/reaction, resolve these effects in response to the card that owns them being brought online.
* Down arrow: Offline. If in the upper right of a card, it means this card must be deployed face down. When the main symbol of an interrupt, resolve these effects in response to the card that owns them being brought offline.
* Bi-directional arrow: Online or Offline. Used in the upper right of a card to denote that it is the deploying player's choice whether to deploy the card online or offline.
* Curved, right-pointing arrow: Power down. To resolve this symbol as part of an effect cost, turn the card owning the symbol sideways after resolving the effect. It is now powered down and its effects are unusable. If this symbol is part of an effect resolution, power down the targeted card immediately (instead of at the end of the effect).


## Combat prototype cards

#### **TEMPLATE**  
*[TYPE][SUBTYPES][DEPLOY (ON|OFF|BOTH)]*  
*[ICONS][COST][CONTROL][HULL]*  
>TEXT  
>[PICT (REACTION|FORCED|ENEMY|INTERCEPT)(USES)(GENERATE/STORE) COST:EFFECT]  

Damage template:  
[(AMT) DMG (P|U)]  

#### **Red Ship**  
*[Flagship]*  
*[CONTROL 1][HULL 10]*  
>[CYCLE (ENERGY 2|2|1)]  
>[COMBAT (INTERCEPT) %2: [DMG] dealt by this ability gains [DMG (P)]. Upgrade abilities only.]

#### **Blue Ship**  
*[Flagship]*  
*[CONTROL 1][HULL 10]*  
>[CYCLE (ENERGY 1|3|1)]  
>[COMBAT (1) [OFF] one upgrade on this: +%2]

#### **Main Laser**  
*[Upgrade][Weapon - Laser][OFF]*  
*[A M][$3][HULL 2]*  
>[COMBAT %2: [2 DMG]]   

#### **Burst Laser**  
*[Upgrade][Weapon - Laser][OFF]*  
*[A M][$2][HULL 1]*  
>[COMBAT %1: [1 DMG]]   
>[COMBAT (REACTION) %2: [1 DMG]]   

#### **Rocket Pod**
*[Upgrade][Weapon - Ballistic][OFF]*  
*[M][$3]* 
>[ON (REACTION FORCED) [AMMO 2]]  
>[COMBAT AMMO(1): [1 DMG U]]  

#### **Interceptor Rockets**
*[Upgrade][Weapon - Ballistic][OFF]*  
*[M][$2]* 
>[ON (REACTION FORCED) [AMMO 2]]  
>[COMBAT (INTERCEPT ENEMY) AMMO(1): [1 DMG P]]  

#### **Rail Cannon**
*[Upgrade][Weapon - Ballistic][OFF]*  
*[E M][$2 %2]*   
>[COMBAT $1, POWERDOWN: [3 DMG]]  

#### **Charge Shield**  
*[Upgrade][Shield][BOTH]*  
*[E M][$1]*  
>[ENERGY 4]  
>[DMG (INTERRUPT) %2: Prevent [2 DMG]]  

#### **Flash Shield**  
*[Upgrade][Shield][OFF]*  
*[A E][$2]*  
>[DMG (INTERRUPT) %1: Prevent [1 DMG]]  
>[DMG (INTERRUPT) %1: Prevent [1 DMG]]  

#### **Basic Armor**  
*[Upgrade][Armor][ON]*  
*[E][$1][HULL 3]*  

#### **Basic Bulkhead**  
*[Upgrade][Armor - Structural][ON]*  
*[E][$3][HULL 2]*   
>[ENERGY 3]  

#### **Quick Reactor**  
*[Upgrade][Reactor][ON]*  
*[A E][$2]*   
>[CYCLE (ENERGY 2|2)]  

#### **Warmup Reactor**  
*[Upgrade][Reactor][ON]*  
*[A M][$3]*   
>[CYCLE (ENERGY 1|1|1|3)]  

#### **Capacitor**  
*[Upgrade][Capacitor][ON]*  
*[A M][$1]*   
>[ENERGY 4]  
>Other cards may use % on this to pay for [COMBAT] abilities.