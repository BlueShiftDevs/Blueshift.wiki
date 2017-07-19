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
>[COMBAT $1, OFF: [3 DMG]]  

#### **Charge Shield**  
*[Upgrade][Shield][BOTH]*  
*[E M][$1]*  
>[ENERGY 4]  
>[DMG (REACTION) %2: Prevent [2 DMG]]  

#### **Flash Shield**  
*[Upgrade][Shield][OFF]*  
*[A E][$2]*  
>[DMG (REACTION) %1: Prevent [1 DMG]]  
>[DMG (REACTION) %1: Prevent [1 DMG]]  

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