# Prototype 5 - Total overhaul

## Cards
[Basic Cards](#basic-cards)  
[Ship Cards](#ship-cards)  
[Location Cards](#location-cards)  
[Fleet Cards](#fleet-cards)  
[Crew Cards](#crew-cards)  
[Event Cards](#event-cards)  
[Upgrade Cards](#upgrade-cards)  
[Action Chart](#action-chart)

## Rules

### Game Start
1. Players flip the first player marker to determine who is first player.
2. Players shuffle together their location decks.
3. Players alternate placing locations, starting with the first player.
4. Players choose one ship card each from their ship decks and place them in their ship areas face down simultaneously.
5. Players reveal their starting ship cards simultaneously.
6. Players place their starting ship tokens, starting with the first player.
7. Players place their remaining ship decks onto their bank decks simultaneously.
8. Players shuffle their play decks and their bank decks simultaneously.
9. Begin the first cycle and repeat until the game ends.

### Cycle Structure
1. Players draw up to their hand sizes simultaneously.
2. Players refill their banks up to their bank sizes simultaneously.
3. Players mulligan their banks, starting with the first player.
4. Players alternate playing cards, starting with the first player.
5. Players score 1 Prestige for each location they control, starting with the first player.
6. Cycle effects resolve.
7. The first player token changes hands, and the next cycle begins.

### Game End and ☆Prestige
* The game ends immediately when one player achieves 15 prestige, or when a player has no presence at any location.
* Players have prestige equal to any earned prestige as well as all prestige on all cards they control. 
* When a player destroys an opponent's card and that card has a prestige value, that player chooses a ship they control at that location. That player places prestige equal to the destroyed card's prestige value on the chosen ship. 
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
* Activate: The player either ONs an OFF card they control, or chooses one Activate effect on a card they control and can afford; the player pays all costs, and then resolves all text following the cost.
* Construct: The player chooses one location where they have presence and that has an open infrastructure slot. The player places one infrastructure token on their side of the target location card.
* Exploit: The player chooses one Exploit effect on a location which they have presence and can afford. The player pays all costs, and the resolves all text following the cost.
* Maneuver: The player chooses one ship they control. The player chooses a location X orthogonal moves or less away from the location occupied by the target ship. If no value is listed, X is 1. The player moves the target ship's token to their side of the target location card. If the location is unexplored, the player explores it.

### Dealing and Receiving Damage
* Normally, damage is assigned by the receiving player (the major exceptions being precision, targeted and area damage). For each source of damage, the receiving player picks a single applicable target to apply the damage to.
* Damage can only be assigned to infrastructure and cards with hull at the location the damage is being dealt and controlled by the player receiving the damage.
* If the receiver has the ability to Cancel damage, they may use it when applicable while assigning damage to prevent assigning the appropriate amount of damage.
* If damage is assigned to an infrastructure token, it is destroyed and discarded.
* If damage is assigned to a card with hull strength and the total damage assigned to the card is ever equal to or exceeds the hull strength, the card is destroyed and discarded. If the card has a prestige value and the damage was dealt by a player, that player place prestige equal to the card's prestige value on a ship at that location.
* After a target is destroyed, any extra damage dealt is not resolved and is considered not to be dealt.
* Precision damage is applied by the attacker. The rules for resolving it are below.
* Targeted damage is applied by the receiver according to its restrictions. Damage is targeted when it lists specific requirements for its targeting.
* Area damage is applied by the receiver in any order of their choosing, but once each to all valid targets.  
 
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

**Refuel**  
[0][A]  
*Event: Basic*  

**Reuse**  
[0][C]  
*Event: Basic*  

**Survey**  
[0][M]  
*Event: Basic*  

### Ship Cards
Each player's ship deck must include exactly three unique ships.

**Ship Name "Title"**  
[Resource Cost]   
*Ship Class (Dev Tags)*  
> [Energy Slots]  
> Ability  

[Hull][Crew Slots][Upgrade Slots][Prestige]  

**F-500L "Homewrecker"**  
[9]   
*Light Frigate*  
> [Energy 3]  
> [A] Pay %% - deal 1x2 DMG to I.   

[7 Hull][1 Crew][2 Upgrades][1 Prestige]  

**C-250H "Vagabond"**  
[7]   
*Heavy Corvette*  
> [Energy 2]  
> When this explores a location, gain $%.   

[6 Hull][1 Crew][2 Upgrades][1 Prestige]  

**"Star Canary"**  
[8]   
*Heavy Corvette*  
> [Energy 4]  
> When you E here, pay % - gain $.     

[6 Hull][3 Crew][1 Upgrades][2 Prestige][1 Infrastructure]  

**B-690 "Berserker"**  
[11]   
*Battleship*  
> [Energy 6]  
> [A] Pay %%% - deal 2 DMG.   

[8 Hull][2 Crew][3 Upgrades][2 Prestige]  

**"Explorer"**  
[]   
**  
> [Energy ]  
> When this explores a location, draw 1 and gain %.  

[ Hull][ Crew][ Upgrades][ Prestige][ Infrastructure]

**"Guardian"**  
[]   
**  
> [Energy ]  
> Pay % to block an attack on your I here.  

[ Hull][ Crew][ Upgrades][ Prestige][ Infrastructure]

**"Construction"**  
[]   
**  
> [Energy ]  
> A, pay %: Construct.  

[ Hull][ Crew][ Upgrades][ Prestige][ Infrastructure]

**"Scoot"**  
[]   
**  
> [Energy ]  
> A, pay %%: Maneuver twice.  

[ Hull][ Crew][ Upgrades][ Prestige][ Infrastructure]

**"Hopper"**  
[]   
**  
> [Energy ]  
> This ship may move diagonally.  

[ Hull][ Crew][ Upgrades][ Prestige][ Infrastructure]

**"Convert"**  
[]   
**  
> [Energy ]  
> A, pay X$: Gain X%.  

[ Hull][ Crew][ Upgrades][ Prestige][ Infrastructure]

**"Control"**  
[]   
**  
> [Energy ]  
> If you control this, your opponent cannot exploit here.  

[ Hull][ Crew][ Upgrades][ Prestige][1 Infrastructure]

**"Miner"**  
[]   
**  
> [Energy ]  
> A: Gain $.  
> A, pay %: Deal #.  

[ Hull][ Crew][ Upgrades][ Prestige][ Infrastructure]

**"Battleship"**  
[]   
**  
> [Energy ]  
> A, pay %%%: ##  

[ Hull][ Crew][ Upgrades][ Prestige][ Infrastructure]

**"Battleship B"**  
[]   
**  
> [Energy ]  
> A, pay %%%: # #  

[ Hull][ Crew][ Upgrades][ Prestige][ Infrastructure]

**"Sniper"**  
[]   
**  
> [Energy ]  
> A, pay %%: # precise.  

[ Hull][ Crew][ Upgrades][ Prestige][ Infrastructure]

**"Sucker"**  
[]   
**  
> [Energy ]  
> A, pay %%: Remove %% from target.  

[ Hull][ Crew][ Upgrades][ Prestige][ Infrastructure]

**"Interdictor"**  
[]   
**  
> [Energy ]  
> Enemy must discard to leave here.  

[ Hull][ Crew][ Upgrades][ Prestige][1 Infrastructure]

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
> [E] Gain $ per your I.

**Protoplanet Core**  
[2/2][SMALL]  
*Asteroid*  
> [E] Pay % - gain $$ per your I.

**Shattered Minerals**  
[-/-][SMALL]  
*Field*  
> [E] Gain $$.

**Blasted Regolith**  
[3/6][MEDIUM]  
*Moon*  
> [E] Destroy one I - gain $$%%.

**Retrograde Terrarium**  
[2/5][MEDIUM]  
*Jungle Planet*  
> [E] Gain $% and draw 1.

**Deuterium Ocean**  
[5/8][LARGE]  
*Gas Giant*  
> [E] If you control this, pay % - gain %%%%.

**Anticyclonic Superstorm**  
[4/8][LARGE]  
*Gas Giant*  
> [E] Gain %%, then if you control this, gain %.

**Lucrative Ring System**  
[6/10][LARGE]  
*Ringed Giant*  
> [E] Gain %%.  
> [E] Pay %% - gain $ per your I.  

**Telltale Signatures**  
[-/-][ANOMALY]  
*Radiation Anomaly*  
> [E] Pay $%% - place $ on this.  
> [E] Remove $$$ - a ship here gains ☆.  

**Plasma Storm**  
[3/3][ANOMALY]  
*Energy Anomaly*  
> [E] If you control this, a ship here gains ☆.  
> [Cycle] Destroy all I here.  

### Fleet Cards
These cards make up the fleet deck, and include crew, events and upgrades. A player can include up to two copies of a given event or upgrade card, and 1 copy of a given crew card. Crew cards are also unique (only one crew with the same name can be in play in a single player's play area - for when there are different titled versions of a crew).

#### Crew Cards

**Card Name "Title"**  
[Resource Cost][Action Bar][Prestige max]  
*Crew: Card Subtypes (Dev Tags)*  
> Text Box

**Admiral Olar Magnusson**  
[5][A M]  
*Crew: Military*  
> [4 ☆]   
> When you destroy a ship, gain ☆☆.  
> ["Dark Star"] Weapons cost $ less to install on this ship.  

**Dr. Lexi Condos**  
[3][E E]  
*Crew: Civilian*  
> [2 ☆]  
> When this ship gains ☆ from an anomaly, gain ☆.  
> "Fearless Researcher": 

**Baron Magnus**  
[2][*]  
*Crew: Noble*  
> [3 ☆]  
> When the last enemy I is destroyed, gain ☆.  
> "The Oligarchist": [robot hand]

**Susie Orbit**  
[4][* M]  
*Crew: Civilian*  
> [4 ☆]  
> When you **explore**, pay $$ - gain ☆.  
> "Intergalactic Reporter":  

**Hans R. Fischer**  
[2][*]    
*Crew: Civilian*  
> [1 ☆]  
> After you construct I, if this location is capped, gain ☆.  
> "The Architect": The first time each cycle you C, gain $.

#### Event Cards
**Card Name**  
[Research Cost][Action Bar]  
*Event: Card Subtypes (Dev Tags)*  
> Text Box

**Subsidized Installation**  
[0][C]  
*Event: Subsidy*  
> Play an Upgrade, reducing the cost by $$$$. 

**Remote Fracking**  
[3][E E]  
*Event: Remote Exploit*  
> Choose a planet you control - for each I there, E.    

**Into the Void**  
[2][*]  
*Event: Eject*  
> Eject a card in your hand - draw 1.    

**Liquidation**  
[6][C C *]  
*Event: Eject*  
> Eject three cards in your discard - gain $$$.    

**Retrofit**  
[3][*]  
*Event: Eject*  
> Eject a card in your hand - buy a card from your bank, reducing the cost by the research cost of the ejected card.    

**Galactic Designs**  
[2][*]  
*Event: Draw*  
> Draw 2.    

**Headhunting**  
[0][E]  
*Event: Eject, Tutor, Discard tutor*  
> Choose one:  
> * Eject a card in your bank - search the top 5 cards of your fleet deck for a Crew and add it to your bank.    
> * Eject a card in your hand - search your discard for a Crew and add it to your hand.    

**Barrage**  
[1][A]  
*Event*  
> Play only if you have at least 3 cards in hand.   
> Discard your hand - resolve A A A. Use these A only on weapon abilities.    

**Repurpose**  
[0][E]  
*Event*  
> Destroy an Upgrade - gain $$$.    

**QE-guided Spacefold**  
[3][M M]  
*Event: Move*  
> Choose two ships you control - swap their tokens.

**Home Beacon**  
[0][][3]  
*Event: Move*  
> Pay %: Move a ship to a location you control.  

**Distress Signal**  
[0][][1]  
*Event: Move*  
> Pay %: If one of your I was attacked this cycle, move a ship to that location.  

**Routine Maintenance**  
[0][][]  
*Event*  
> Eject  

**Rapid Repairs**  
[1][C]  
*Event: Repair*  
> Pay up to %%% - for each % paid, **repair** 2.

**Requisitioning**  
[0][][3]  
*Event: Repair*  
> Repair 1 for each I you have here.  

**Maintenance Protocol**  
[0][][1]  
*Event: Repair*  
> Repair up to 4, minus 1 for each % here.  

**Emergency Repairs**  
[0][][0]  
*Event: Repair*  
> Discard up to 3, repair 2 hull for each discarded.  

**Spare No Expense**  
[0][][3]  
*Event: Repair*  
> Pay X$: Repair 1 hull for X.  

**Economy of Scale**  
[0][C C][5]  
*Event: Construct*  
> C up to your I here.  

**Disrupt Logistics**  
[2][*]  
*Event: Punish*  
> Play only if you destroyed at least two I this cycle.  
> Your opponent discards two cards at random.

#### Upgrade Cards
**Card Name**  
[Resource Cost][Action Bar][Hull?][Control?]  
*Upgrade: Card Subtypes (Dev Tags)*  
> Text Box

**Photon Lance**  
[3][A C][2 Hull]  
*Upgrade: Primary Energy Weapon*  
> [A] Pay %% - deal 2 DMG, then OFF this.

**Laser Array**  
[2][A C][3 Hull]  
*Upgrade: Primary Energy Weapon*  
> [A] Pay % - deal 1 DMG.

**Swarmer Rockets**  
[6][A A M][1 Hull]  
*Upgrade: Primary Kinetic Weapon*  
> [A] Remove X [AMMO] from this - deal 1 DMG X times.  
> When installed, place 6 [AMMO] on this.

**EMP Blaster**  
[4][E *][2 Hull]  
*Upgrade: Primary Energy Weapon*  
> [A] Pay %% and choose an opponent's weapon or shield upgrade - OFF it, then OFF this.  

**Ambient Hardlight Projector**  
[1][A]  
*Upgrade: Shield*  
> As an additional cost to ON this, pay %%. 
> While this is ON, this ship gains 1 Armor.  
> [CYCLE] OFF this.

**Tessellation Field**  
[3][A C]  
*Upgrade: Shield*  
> As an additional cost to ON this, pay %%%.  
> While this is ON, prevent up to 3 DMG - OFF this.

**Reinforced Bulkhead**  
[2][C][Hull 3]  
*Upgrade: Armor*   

**Energized Plating**  
[3][A M][Hull 2]  
*Upgrade: Armor*  
> While this ship has any %, it has 1 Armor against *energy weapons*.

**CFP Reactor**  
[2][M M]  
*Upgrade: Reactor*  
> [ENERGY 3]

**ZPE Exciter**  
[5][A E M]  
*Upgrade: Reactor*  
> [ENERGY 6]

**VI Nav Unit**  
[1][M]  
*Upgrade: Computer*  
> Before you maneuver this ship, you may look at one adjacent unexplored location.

**Density Probe**  
[3][E M]  
*Upgrade: Scanner*  
> When you gain any $ from E, gain $.

**War Room**  
[2][E]  
*Upgrade: Compartment*  
> When you mulligan your bank, draw 1 additional fleet card and add it to your bank - place one card in your bank on the bottom of your fleet deck.

**Recycler**  
[4][E *]  
*Upgrade: Compartment*  
> When you draw up your hand, discard up to two cards - draw that many cards.

### Action Chart

| $ Cost  | Actions |
| ------------- | ------------- |
| 0  | 1  |
| 1  | 1  |
| 2  | *  |
| 3  | */2  |
| 4  | 1*  |
| 5  | 1*/3  |
| 6  | 1*/3  |

### Possible revision to basic cards and icons
* Basic cards are now just icons (0 cost events with one icon and empty text boxes)
* Icons now mean the following:
> A: ON a card or resolve an A ability  
> C: Repair 1 or place an I  
> E: +$ or resolve an E ability  
> M: +% or maneuver