# Prototype 5 - Total overhaul

## Rules

### Game Start
1. Players flip the first player marker to determine who is first player.
2. Players shuffle together their location decks.
3. Players alternate placing locations, starting with the first player.
4. Players choose one ship card each from their ship decks and place them in their ship areas face down simultaneously.
5. Players reveal their starting ship cards simultaneously.
6. Players place their remaining ship decks onto their bank decks simultaneously.
7. Players shuffle their play decks and their bank decks simultaneously.
8. Begin the first cycle and repeat until the game ends.

### Cycle Structure
1. Players draw up to their hand sizes simultaneously.
2. Players refill their banks up to their bank sizes simultaneously.
3. Players mulligan their banks, starting with the first player.
4. Players alternate playing cards, starting with the first player.
5. Players score 1 Prestige for each location they control, starting with the first player.
6. The first player token changes hands, and the next cycle begins.

### Game End and Prestige
* The game ends immediately when one player achieves 15 prestige, or when a player has no presence at any location.
* Players have prestige equal to any earned prestige as well as all prestige on all cards they control. 
* When a player destroys an opponent's card and that card has a prestige value, that player earns prestige equal to that card's prestige value. **MATT, DO WE PLACE THE PRESTIGE ON THE SHIP THAT DID THE DEED?**
* At the end of each cycle, players earn prestige for each location they control.
* Crew cards often have effects that allow players to place prestige on them.

### Playing Cards
1. The active player chooses a card from their hand or bank to play. If the card is from their hand, it is revealed.
2. The active player chooses whether to pay the card's cost, or resolve its action bar in an order of their choice. The player cannot choose to play a card and pay its cost if the player cannot afford the cost, plus any additional costs listed in the card's text box. If the card was chosen from the bank, the player cannot choose to resolve its action bar.
3. If the player chose to pay the card's cost, the player pays that cost in resources and then immediately resolves the card according to its type and text.
4. If the player chose to resolve the card's action bar, the player resolves any amount of the actions in the card's action bar in any order of their choosing.

### Card Type Resolution
* Crew: The player chooses a ship they control with enough available crew slots to accommodate the crew card. The player may choose any number of crew on the target ship and move them to any other ship they control with adequate slots that is on the same location as the target ship to make room for the new crew card. The player attaches the crew card to the target ship face up.
* Events: Resolve the event card's text box. Then, discard the event.
* Ships: The player places the ship card in their ship area and retrieves the ship's unique token. The player chooses a location they have presence and places the ship's token on their side of the target location card.
* Upgrades: The player chooses a ship they control with enough available upgrade slots to accommodate the upgrade card. The player may choose any number of existing upgrades on the target ship and discard them to make room for the new upgrade card. The player attaches the upgrade card to the target ship face up.

### Action Types
* Activate: The player chooses one Activate effect on a card they control and can afford. The player pays all costs, and then resolves all text following the cost.
* Construct: The player chooses one location where they have presence and that has an open infrastructure slot. The player places one infrastructure token on their side of the target location card.
* Exploit: The player chooses one Exploit effect on a location which they have presence and can afford. The player pays all costs, and the resolves all text following the cost.
* Maneuver: The player chooses one ship they control. The player chooses a location X orthogonal moves or less away from the location occupied by the target ship. If no value is listed, X is 1. The player moves the target ship's token to their side of the target location card. If the location is unexplored, the player explores it.

### Dealing and Receiving Damage
* Normally, damage is assigned by the receiving player (the major exceptions being precision, targeted and area damage).
* Damage can only be assigned to infrastructure and cards with hull at the location the damage is being dealt and controlled by the player receiving the damage.
* While received in bulk, damage is assigned one point at a time.
* If the receiver has the ability to Cancel damage, they may use it when applicable while assigning damage to prevent assigning the appropriate amount of damage.
* If there are no valid targets left to assign damage to, the remainder of the damage is not resolved, and damage resolution ends.  
* Precision damage is applied by the attacker. The rules for resolving it are below.
* Targeted damage is applied by the receiver according to its restrictions. Damage is targeted when it lists specific requirements for its targeting.
* Area damage is applied by the receiver in any order of their choosing, but once each to all valid targets.  
* If damage is assigned to an infrastructure token, it is destroyed and discarded.
* If damage is assigned to a card with hull strength and the total damage assigned to the card is ever equal to or exceeds the hull strength, the card is destroyed and discarded. If the card has a prestige value and the damage was dealt by a player, that player receives prestige equal to the card's prestige value.
  
If the damage source is another player (called the attacker), the attacker and the receiving player (called the defender) take the following steps:  
1. The attacker applies all precision damage, one point at a time, to targets of their choice.
2. The defender applies all remaining damage as normal.

### Control and Ownership
* Players begin in control of all ships in their ship area and all cards attached to those ships. These cards can change control over the course of the game.
* Players control all infrastructure and ship tokens on their side of each location card.
* Players control all resources in their resource pool and all energy on all cards they control.
* Players control all locations on which they have both the most infrastructure and infrastructure equal to or exceeding the location's control threshold.
* Players own all cards that they brought to the game, except locations.
* When a card is discarded from play, it returns to the appropriate discard pile of the player who owns it, regardless of who controls it.
* When an infrastructure, resource, or energy token is removed from play, it is returned to the respective token bank.
* Players cannot spend resources or energy they do not control.

## Cards
### Template  
**Card Name**  
[Resource Cost][Action Bar]  
*Card Type: Card Subtypes (Dev Tags)*  
> Text Box

### Basic Cards
Each player's starting deck is built from ten of these (max 4 per card)

**Salvage**  
[0][E]  
*Event: Basic*  
> +$

**Refuel**  
[0][A]  
*Event: Basic*  
> +%

**Reuse**  
[0][C]  
*Event: Basic*  
> +$

**Survey**  
[0][M]  
*Event: Basic*  
> +%

### Ship Cards
Each player's ship deck must include exactly three unique ships.

**Ship Name "Title"**  
[Resource Cost]   
*Ship Class (Dev Tags)*  
> [Energy Slots]  
> Ability  

[Hull][Crew Slots][Upgrade Slots][Prestige]  

**F-500L "Homewrecker"**  
[10]   
*Light Frigate*  
> [Energy 3]  
> A (-%%): Deal 1x2 DMG.   

[8 Hull][1 Crew][2 Upgrades][1 Prestige]  

**C-250H "Vagabond"**  
[7]   
*Heavy Corvette*  
> [Energy 2]  
> On Explore -> +$%   

[8 Hull][1 Crew][2 Upgrades][1 Prestige]  

**B-690 "Berserker"**  
[12]   
*Battleship*  
> [Energy 6]  
> A (-%%%): Deal 2 DMG.   

[10 Hull][2 Crew][3 Upgrades][2 Prestige]  


### Location Cards
* SMALL: High threshold, low total, +$$
* MEDIUM: Low threshold, medium total, +$%
* LARGE: Medium threshold, high total, +%%
* ANOMALY: weird rules, +prestige

**Location Name**  
[Infrastructure Threshold/Total][Scanner Size]  
*Location Subtypes*  
> Text Box

**Palladium-rich Satellites**  
[3/3][SMALL]  
*Asteroid Cluster*  
> E: +$ per your I

**Protoplanet Core**  
[2/2][SMALL]  
*Asteroid*  
> E (-%): +$$ per your I

**Shattered Minerals**  
[0/0][SMALL]  
*Field*  
> E: +$$

**Blasted Regolith**  
[3/6][MEDIUM]  
*Moon*  
> E (-I): +$$%%

**Retrograde Terrarium**  
[2/5][MEDIUM]  
*Jungle Planet*  
> E: +$% and draw 1.

**Deuterium Ocean**  
[5/8][LARGE]  
*Gas Giant*  
> E (-%, Control): +%%%%.

**Superstorm Eye**
[4/8][LARGE]  
*Gas Giant*  
> E (Control): +% per your I.

### Fleet Cards