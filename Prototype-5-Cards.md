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
[Cost Equations](#cost-equations)

## Rules

### Components
* The System: A network of locations in the center of the table, constructed by the players at the start of the game. Players interact with the system by shifting ships, constructing infrastructure, and exploiting the resources at each location.
* Locations: The cards that comprise the system. They begin play face down and are explored as players shift ships to them for the first time. Locations can host both ships and infrastructure, and typically provide players with natural resources that can be harvested through exploit abilities. They can also be controlled by a given player, possibly earning them a victory point at the end of each cycle.
* Ships: Each player has access to three ships: one that is placed at game start, and two that are shuffled into the fleet deck. Players interact with their own ships by resolving actions, installing upgrades, and deploying crew. Ships are represented in two ways: by their ship card in front of their owner, which describes their various abilities and statistics, and by their token, which is placed on the location the ship is currently occupying. Ship cards can host upgrade and crew cards up to the listed amount on each ship.
* Fleets: Each player owns a fleet deck, which represents their fleet as it is arriving in the system. The fleet is comprised of 30 cards that are a mix of upgrades, crew, and events. Players will refill their dock from the top of their fleet each time they purchase a card from their dock. 
* Docks: Each player owns a dock of cards (typically 5). These cards can be purchased during the cycle and added to a player's discard pile, and then draw the top card of their fleet and add it to their dock. Players can also pay $$ to wipe their dock if they desire a fresh set of options.
* Decks: Each player owns a play deck, which begins the game as only ten cards. Whenever the player needs to draw cards from their deck and it is empty, that player shuffles his discard pile, flips if face down, and it becomes the deck. As players purchase cards from their docks, their decks will grow.
* Hands: Each player owns a hand of cards that is replenished from the deck at the start of each cycle, played out over the course of the cycle into the discard, and then finally fully discarded at the end of the cycle.
* Resources ($): Each player owns a pool of resource cubes. Resources are an abstraction of raw materials, currency and influence that results in purchasing power. Resources are earned in several ways, and are used as a currency to purchase cards from their docks, wipe their docks, and to pay for abilities and effects. Resource cubes can also be used to represent other currencies on specific cards that use them. 
* Energy (%): Ships and upgrades can have the capacity to store energy cubes. Energy is normally generated at the end of the cycle and can also be gathered in other ways. Energy is used to pay for most abilities and effects on ships and upgrades.
* Prestige (☆): Prestige is an abstraction of how well a player is performing in this new system in the eyes of his faction. Each player owns a pool of prestige cubes, and many cards can host prestige cubes. Since the factions are diverse and have different goals, prestige is not always earned in the same way, but the first player to accumulate 10☆ on their side of the play area wins the game immediately.
* Damage (#): Damage is an abstraction of the results of danger and violence in the void of space. All ships and many upgrades have a hull strength. These cards can accumulate damage up to their hull strength, at which point they are immediately discarded.
* Infrastructure (I): Infrastructure is an abstraction of the amount of control a player has over a location, and his ability to exploit its resources. Infrastructure cubes are placed with the Construct action on locations with available capacity and where the acting player has at least one ship. 

### Game Start
1. Players flip the first player marker to determine who is first player.
2. Players shuffle their decks and their fleets simultaneously.
3. Players shuffle together their location decks.
4. Players alternate placing locations in the system, starting with the first player.
5. Players choose one ship card each from their ship decks and place them in their ship areas face down simultaneously.
6. Players reveal their starting ship cards simultaneously. 
7. The player with the least expensive ship gains $ equal to the difference in cost between the other player's ship and his own. 
8. Players place their starting ship tokens, starting with the first player.
9. Players place their remaining ships into their docks face down, then add the top three cards of their fleets to their docks.
10. Begin the first cycle and repeat until the game ends.

### Cycle Structure
1. [DRAW PHASE] Players draw 5 cards from their decks simultaneously.
2. [TURN PHASE] Players alternate taking turns, starting with the first player, and continuing until both players have passed.
3. [CONTROL PHASE] The player controlling the most locations gains [☆] equal to the difference between the number of locations he controls and the number of locations his opponent controls.
4. [CYCLE ENDS] Cycle effects resolve, then turn all [⏚]OFF cards ON. The player with the first player token passes it. Return to 1.

### Game End and [☆]Prestige
* The game ends immediately when one player achieves 10 prestige, or when a player has no presence at any location.
* Players have prestige equal to all prestige in their prestige cube pool as well as all prestige on all cards they control. 
* When a player destroys an opponent's ship, he places one prestige on a ship he controls at that location. 
* At the end of each cycle, the player who controls the most locations earns prestige equal to the difference between the number of locations he controls and the number of locations his opponent controls. If both players control the same amount of locations, no prestige is earned.
* Crew cards often have effects that allow players to place prestige on them.
* Anomalies often have effects that allow players to place prestige on ships.

### Step 2: The Turn Phase
During step 2 of the cycle, players alternate taking turns starting with the first player; when a player is taking a turn, he is the active player and his opponent is considered the inactive player. 
> Choose one: 
> * Choose a card from your hand - play it
> * Buy a card
> * Wipe your dock
> * Pass  

Once an option is chosen and fully resolved, it becomes the inactive player's turn and the process repeats. If a player passes, the other player may take turns one after the other until he also passes. At this point the Turn Phase is complete.

> #### Playing a card
> Choose one:
> * Resolve the card following the instructions for its type
> * Resolve the actions on the card one at a time, in any order 

> #### Buying a card
> Pay [$] equal to the card's cost - discard the bought card, then draw the top card of your fleet and add it to your dock.  

At the beginning of the game, there will be two face down ships in each dock. These can be bought as normal, but until bought, remain face down. The owner may look at his face down ships whenever he likes, but to all other players they are hidden information until bought.

> #### Wiping your dock
> Pay [$][$] - place all non-ship cards in your dock on the bottom of your fleet, then draw that number of cards from your fleet and add them to your dock. Shuffle your fleet

> #### Passing
> You cannot take any more turns for the rest of the cycle.  
> Discard any cards remaining in your hand, then if you were the first player to pass this cycle, gain $ for each card you discarded.    

### Card Type Resolution
> #### Crew
> Choose a ship you control with enough available crew slots to accommodate the crew card - attach the crew card to the chosen ship face up  

> #### Events
> If the event has any conditions, they must be fulfilled in order to resolve the card   
> Resolve the event card's text box, then discard the event  

> #### Ships
> Choose a location where you have a ship or control - place the token belonging to the ship you are resolving on your side of the chosen location card, then place the resolving ship's card in front of you face up  

> #### Upgrades
> Choose a ship you control - discard upgrades from it until the ship has enough upgrade capacity to accommodate the upgrade card you are resolving, then attach the upgrade card to the chosen ship face up


### Action Resolution  
> #### [A]Activate 
> Choose one [A] ability on a card you control or on a location you have a ship or control - resolve the ability.

> #### [C]Construct
> Choose one location where you have a ship or control and that has an open [C]Infrastructure slot - place one [C] token on your side of the chosen location.  

> #### [E]Exploit
> Choose one [E] ability on a card you control or on a location where you have a ship or full control - resolve the ability.  

> #### [S]Shift
> Choose one ship you control and one location adjacent to that ship - move the ship's token to your side of the chosen location, then if the location is unexplored, explore it.


### Exploring
When a player moves a ship token to a location card for the first time, he flips the location face up. He then resolves any exploration effects, and the location is considered explored.

### Damage    
> #### Dealing Damage
> When you deal damage, choose one:
> * Choose an infrastructure controlled by your opponent at the location the damage was dealt - if you would deal at least one damage, destroy it.
> * Choose a ship controlled by your opponent at the location the damage was dealt - your opponent assigns the damage to the ship.  

> #### Assigning Damage To Ships
> For each individual source of damage, choose one:
> * Place damage cubes on the ship card equal to the full amount of damage being assigned, then if the ship has damage greater than or equal to its hull strength, destroy it.
> * Place damage cubes on a card attached to the ship that has hull strength equal to the full amount of damage being assigned, then if the card has damage greater that or equal to its hull strength, destroy it.  

> #### Preventing Damage and Armored
> When you are assigning damage, you may have abilities or effects that allow you to prevent damage; this is the window they may be used in. For each point of damage prevented, place one less cube. Then, if the card that is being assigned damage is armored, place one less cube.  
> **IMPORTANT**: Prevention effects **must** be used before damage is mitigated by armored.

> #### Accurate Damage
> When your opponent would assign accurate damage to a ship, you assign that damage instead.  

> #### Piercing Damage
> When you are assigning piercing damage, you may not use any abilities or effects that allow you to prevent damage, other than armored. 
>  
> **Example**: `Deal [#] (piercing)` When assigning this damage, you may not use any ability that prevents damage, such as `Prevent [#][#] - [⏚] this`.

> #### Devastating Damage
> When you are assigning devastating damage, if you choose to assign it to a card attached to the ship and the damage would exceed the hull strength of the card, the damage is assigned as normal to the upgrade and then remainder of the damage is immediately placed on the ship. 
>  
> **Example**: An opponent chooses your ship and resolves `Deal ### (devastating)`. When assigning this damage, you choose to assign the damage to an upgrade with 2 [HULL] strength remaining. The upgrade is destroyed, and then the remaining point of damage is placed on your ship.

> #### Damage that specifies a specific target
> If a source of damage specifies a specific target, both the player dealing the damage and the player assigning the damage must choose a valid target.  
>  
> **Example**: `Deal # to infrastructure` To resolve this, the player dealing the damage must choose infrastructure controlled by his opponent; he cannot deal damage to his opponent's ships with this source.  
>  
> **Example**: `Deal # to upgrades` To resolve this, the player dealing the damage must choose a ship controlled by his opponent with upgrades that have hull strength, and his opponent must choose to assign the damage to upgrades attached to the chosen ship; this damage cannot be assigned to the ship itself, or to a ship without upgrades.

> #### Damage dealt to more than one target
> When a damage source would be assigned to more than one target, the player assigning the damage chooses the order in which to assign damage to the targets.  
>   
> **Example**: `Deal # to each upgrade on a ship` To resolve this, the player dealing the damage chooses the ship, and the player assigning the damage places one cube on each of his upgrades with hull strength, in any order of his choosing.

> #### Damage dealt multiple times
> When an effect specifies that damage is dealt multiple times, each time is resolved as a separate source of damage.  
>  
> **Example**: `Deal ## twice` To resolve this, the player dealing the damage chooses a valid target and the player taking the damage assigns it as normal, then they repeat the process a second time. 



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
[E]  
*Event: Basic*  

**Refuel**  
[A]  
*Event: Basic*  

**Reuse**  
[C]  
*Event: Basic*  

**Survey**  
[S]  
*Event: Basic*  

### Ship Cards
Each player's ship deck must include exactly three unique ships.

**Ship Name "Title"** *Ship Class (Dev Tags)*  
[Resource Cost][Hull][Crew Slots][Upgrade Slots]  
> [Energy Slots]  
> Passive ability  
> Active ability

**C-250H "Vagabond"** *Heavy Corvette*  
[7][6 Hull][1 Crew][2 Upgrades]  
> [Energy 2]  
> When this explores a location, gain $%.  
> [A] WIP

**"Star Canary"** *Heavy Corvette*  
[8][6 Hull][3 Crew][1 Upgrades]  
> [Energy 4]  
> When you E, pay % - gain $.  
> [A] WIP

**"Explorer"**  
[6][5 Hull][1 Crew][2 Upgrades]  
> [Cycle] Gain % [Energy 3]  
> When the first [I] is placed, draw 1 and discard 1.  
> [A] Use % - resolve [S] choosing this ship.

**"Guardian"**  
[7][6 Hull][1 Crew][3 Upgrades]  
> [Cycle] Gain % [Energy 3]  
> When an I you control would be destroyed, use % - prevent the destruction.  
> [A] WIP

**"Construction"**  
[8][8 Hull][2 Crew][2 Upgrades]  
> [Cycle] Gain % [Energy 3]  
> The first time you [C] each [CYCLE], if there are no [I], [C] here.  
> [A] Use %: [C] here.  

**"Scoot"**  
[7][6 Hull][1 Crew][3 Upgrades]
> [Cycle] Gain % [Energy 3]  
> Passive: WIP  
> [A] Use %% - [S][S].  

**"Hopper"** // No longer needed with hex locations?  
[7][6 Hull][1 Crew][3 Upgrades]  
> [Cycle] Gain % [Energy 3]  
> This ship may move diagonally.  

**"Convert"**  
[7][6 Hull][1 Crew][3 Upgrades]
> [Cycle] Gain % [Energy 3]  
> Passive: WIP  
> [A] Pay $ - gain %%.  

**"Miner"**  
[6][6 Hull][1 Crew][3 Upgrades]  
> [Cycle] Gain % [Energy 3]  
> [Cycle] Use % - gain $.  
> [A] Use % - if you control this location, resolve [E] here.  

**"Carrier"**  
[7][6 Hull][1 Crew][3 Upgrades]  
> [Cycle] Gain % [Energy 3]  
> When you purchase a ship, you may put it into play here.  
> [A] WIP  

**"Water Bear"**  
[6][8 Hull][1 Crew][2 Upgrades]  
> [Cycle] Gain [%]. [ENERGY 3]  
> [#] Use [%] - prevent [#] from this location.  
> [A] Use [%][%] - repair 1.

**"Hephaestus"**  
[6][7 Hull][1 Crew][3 Upgrades]  
> [Cycle] Gain % [Energy 3]  
> Passive: When you [E], if this location is giant, gain $.  
> [A] Buy a weapon upgrade and add it to the top of your deck.

**F-500L "Homewrecker"** *Light Frigate* (offensive)  
[9][7 Hull][1 Crew][2 Upgrades]  
> [Energy 3]  
> Passive: WIP  
> [A] Use %% - deal # twice to I.  

**B-690 "Berserker"** *Battleship* (offensive)  
[11][8 Hull][2 Crew][3 Upgrades]  
> [Energy 6]  
> Passive: WIP  
> [A] Use %%% - deal ##.   

**"Control"** (offensive)  
[7][7 Hull][1 Crew][3 Upgrades]
> [Cycle] Gain % [Energy 3]  
> If you control this location, your opponent cannot [E].  
> [A] Use [%] - deal [#] to [I].

**"Battleship"** (offensive)  
[7][6 Hull][1 Crew][3 Upgrades]  
> [Cycle] Gain % [Energy 3]  
> Passive: WIP  
> [A] Use %%% - deal ##.  

**"Battleship B"** (offensive)  
[7][6 Hull][1 Crew][3 Upgrades]
> [Cycle] Gain % [Energy 3]  
> Passive: WIP  
> [A] Use %%% - deal # twice.  

**"Sniper"** (offensive)  
[7][6 Hull][1 Crew][3 Upgrades]  
> [Cycle] Gain % [Energy 3]  
> Passive: WIP  
> [A] Use %% - deal #(A).  

**"Interdictor"** (offensive)  
[7][6 Hull][1 Crew][3 Upgrades]
> [Cycle] Gain % [Energy 3]  
> As an additional cost to [S] from this location, your opponent must discard a card.  
> [A] Pay $$ - deal #.  

**"Sucker"** (offensive)  
[7][6 Hull][1 Crew][3 Upgrades]  
> [Cycle] Gain % [Energy 3]  
> Passive: WIP  
> [A] Choose a ship and use %% - remove %% from that ship.  

**"EMP"** (offensive)  
[8][7 Hull][1 Crew][1 Upgrade]  
> [Cycle] Gain % [Energy 4]  
> Passive: WIP  
> [A] Use %%%% - ships at this location cannot use % for the rest of this cycle.  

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
> [E] Gain [$] for each [I].

**Protoplanet Core**  
[2/2][SMALL]  
*Asteroid*  
> [E] Pay [$] - gain [$][$] for each [I].  
> [E] Pay [$] - gain [%][%].

**Shattered Minerals**  
[-/-][SMALL]  
*Field*  
> [E] Gain [$][$], repair 1.

**Hazardous Debris**  
[2/4][SMALL]  
**  
> [E] Take [#][#] - gain [$][$][$].  
> [E] Gain [%].

**Blasted Regolith**  
[2/6][MEDIUM]  
*Moon*  
> [E] Remove [I] - gain [$][$][%][%].  

**Retrograde Terrarium**  
[2/5][MEDIUM]  
*Jungle Planet*  
> [E] Gain [$][%], then if you control this, draw 1 and discard 1.  

**Volcanic Planet**  
[3/5][Medium]  
*Terrestrial Planet*  
> When you explore this,  gain % and draw 1.  
> [E] Pay $ - place [I][I] here.  
> [E] Remove [I] here - discard at random and draw 2.  

**Deuterium Ocean**  
[5/6][LARGE]  
*Gas Giant*  
> [E] Use [%] - gain [%][%], then if you control this, gain [%][%].  

**Anticyclonic Storm**  
[5/7][LARGE]  
*Gas Giant*  
> [E] Gain [%][%], then if you control this, gain [%].  

**Lucrative Ring System**  
[6/7][LARGE]  
*Ringed Giant*  
> [E] Gain [%][%].  
> [E] Use [%][%] - if you control this, gain $$$$.  

**Tritium Furnace**  
[6/6][LARGE]  
*Gas Giant*  
> [E] Gain [%][$][$][$]. If you do not control this, take [#][#].  

**Telltale Signatures**    
[-/-][ANOMALY]  
*Radiation Anomaly*  
> [A] Pay [%] - gain [RESEARCH] [RESEARCH 5].  
> [E] Remove [RESEARCH][RESEARCH][RESEARCH][RESEARCH][RESEARCH] - a ship here gains [☆].  

**Plasma Storm**  
[3/3][ANOMALY]  
*Energy Anomaly*  
> [E] If you control this, a ship here gains [☆].  
> [Cycle] Destroy all [I] here.  

**Exotic Cloud**  
[-/-][ANOMALY]  
*Natural Anomaly*  
> Abilities on this are only usable by players who control a ship that began the cycle here.  
> [E] Use [%][%][%] - that ship gains [☆].  
> [Cycle] Each ship here takes [#][#][#].  

**White Hole**  
[4/4][ANOMALY]  
*Gravity Anomaly*  
> [E] If you fully control this, a ship here gains [☆], then must [S].  
> [Cycle] Each ship here must [S].  

**Neutron Star**    
[2/5][ANOMALY]  
*Radiation Anomaly*  
> When any amount of [%] is used here, this gains [%] [ENERGY 5].  
> [A] This loses all [%]. If at least [%][%][%] was lost, if you control this, a ship here gains [☆].  

### Fleet Cards
These cards make up the fleet deck, and include crew, events and upgrades. A player can include up to two copies of a given event or upgrade card, and 1 copy of a given crew card. Crew cards are also unique (only one crew with the same name can be in play in a single player's play area - for when there are different titled versions of a crew).

#### Crew Cards

**Card Name "Title"**  
[Resource Cost][Action Bar][Prestige max]  
*Crew: Card Subtypes (Dev Tags)*  
> Text Box

**Admiral Olar Magnusson**  
[5][A][S][S]  
*Crew: Military*  
> [4 ☆]   
> When you destroy a ship, gain [☆][☆].  
> ["Dark Star"] **Weapon** upgrades cost [$] less to purchase.  

**Dr. Lexi Condos**  
[4][A][E]  
*Crew: Civilian*  
> [2 ☆]  
> When this ship gains [☆] from an anomaly, gain [☆].  
> ["Fearless Researcher"] [CYCLE] If you have full control here, gain [%][%].  

**Baron Magnus**  
[5][*][E]  
*Crew: Noble*  
> [3 ☆]  
> When your opponent's last [I] is destroyed, gain [☆].  
> ["The Oligarchist"] You have one additional [I] here.  

**Susie Orbit**  
[3][S][S]  
*Crew: Civilian*  
> [2 ☆]  
> When the first [I] is placed, pay [$] - gain [☆].  
> ["Intergalactic Reporter"] When this ship gains any [☆], gain [$][$].  

**Hans R. Fischer**  
[2][C]    
*Crew: Civilian*  
> [2 ☆]  
> After you construct [I], if this location is full, gain [☆].  
> ["The Architect"] The first time each [CYCLE] you place [I], gain [$].

#### Event Cards
**Card Name**  
[Research Cost][Action Bar]  
*Event: Card Subtypes (Dev Tags)*  
> Text Box

**Research Grant**  
[4][A][S]  
*Event: Subsidy*  
> Choose a card in your dock with a cost of 3 or less - add the card to your hand.  

**Remote Fracking HOLY SHIT THIS CARD IS WAY TOO GOOD**  
[4][E][E]  
*Event: Remote Exploit*  
> Choose a **planet** you control - for each [I] resolve [E] there.    

**Into the Void**  
[3][*]  
*Event: Eject*  
> Eject a card in your hand - draw 1.    

**Liquidation**  
[7][C][C][*]  
*Event: Eject*  
> Eject three cards in your discard - gain [$][$][$].    

**Retrofit**  
[3][*]  
*Event: Eject*  
> Eject from your hand or discard - buy, reducing the cost by the cost of the ejected card.  

**Galactic Designs**  
[4][*][S]  
*Event: Draw*  
> Draw 2.    

**Headhunting**  
[0][-]  
*Event: Eject, Tutor, Discard tutor*  
> Search your fleet for a crew, buy it, then place it on top of your deck. Eject this.

**Barrage**  
[4][*]  
*Event: Barrage*  
> Discard 2 - [A][A][A]. Use these [A] only on **weapon** abilities.    

**Captain's Resolve**  
[4][*]  
*Event: Barrage*  
> You can only play this card if one of your ships has 3 or less [hull].  
> [A][A][A]. Use these [A] only on **weapon** abilities.    

**Repurpose**  
[2][E]  
*Event: Sacrifice*  
> Destroy an upgrade - gain [$][$][$].    

**QE-guided Spacefold**  
[3][S][S]  
*Event: Move*  
> Choose two ships you control - swap their tokens.

**Home Beacon**  
[3][C]  
*Event: Move*  
> Use [%] - move the ship that used [%] to a location you fully control.  

**Distress Signal**  
[2][S]  
*Event: Move*  
> [CONDITION] One of your [I] was destroyed this [CYCLE].  
> Use [%] - move the ship that used [%] to location your [I] was destroyed.  

**Rapid Repairs**  
[3][C]  
*Event: Repair*  
> Use up to [%][%][%] - for each [%] used, **repair** twice.

**Requisitioning**  
[4][C][E]  
*Event: Repair*  
> Choose a location - **repair** 1 for each [I] you have there.  

**Maintenance Protocol**  
[1][A]  
*Event: Repair*  
> Choose a ship - **repair** up to four times, minus one for each [%] on the chosen ship.  

**Emergency Repairs**  
[1][C]  
*Event: Repair*  
> Discard up to 3 cards - **repair** twice for each discarded card.  

**Spare No Expense**  
[5][C][*]  
*Event: Repair*  
> Pay X[$] - for each [$] paid, **repair** once.  

**Reconstruction Contract**  
[6][C][C][E]  
*Event: Repair*  
> Choose a ship in your discard pile - place it in your hand.  

**Economy of Scale**  
[5][A][E][S]  
*Event: Construct*  
> Choose a location - place [I] up to your [I] there.  

**Colonization**  
[5][S][S]  
*Event: Construct*  
> Place [I][I] at each location you have a ship.  

**Disrupt Logistics**  
[3][*]  
*Event: Advantage*  
> [CONDITION] You destroyed at least two [I] this cycle.  
> Your opponent discards two cards at random.

**Assume Control**
[3][C]  
> Choose a location where you have a ship and your opponent does not - take control of [I] your opponent controls there.

**Mutually Assured Destruction**  
[5][E][*]  
> Choose a location - destroy all [I] you control there, then destroy [I] your opponent controls there up to the [I] you lost.  

**Reconfigure**  
[1][S]  
> Choose a location where you have at least two ships - redistribute any amount of crew, upgrades, and energy between the ships you control at the chosen location, respecting crew, upgrade, and energy capacities.  

**Target Lock**  
[3][*]  
Resolve [A] on a **weapon** upgrade - any [#] dealt gains **accurate**.

**Simulation Analysis**  
[3][A]  
Event  
> Choose a card in your discard - place it on top of your deck.  

**Industrial Sabotage**  
[7][E][E][S]  
Event  
> Choose a location controlled by your opponent - destroy their [I] there until they lose control.  

**Strength in Numbers**  
[5][C][*]  
Event  
> Choose a location you control - destroy all [I] controlled by your opponent there.  

**Bombing Run**  
[5][A][S]  
Event  
> Choose a location where you have a ship - destroy [I][I] controlled by your opponent there.  
> Pay [$] - place this on top of your deck.  

*Effect to add to some events that are niche, after their main resolution:*  
> Pay [$] - place this on top of your deck.

#### Upgrade Cards
**Card Name**  
[Resource Cost][Action Bar][Hull?][Control?]  
*Upgrade: Card Subtypes (Dev Tags)*  
> Text Box

**Photon Lance**  
[4][A][C][2 Hull]  
*Upgrade: Energy Weapon*  
> [ENERGY 2]  
> [A] Pay [%][%] - deal [#][#][#], then [⏚] this.

**Laser Array**  
[4][A][C][2 Hull]  
*Upgrade: Energy Weapon*  
> [ENERGY 2]  
> [A] Use [%] - deal [#].

**Heavy Repeater**  
[4][A][S][ Hull]  
*Upgrade: Kinetic Weapon*  
> [CYCLE] Pay [$][$] - fill [AMMO 4]  
> [A] Use [AMMO] - deal [#].

**Swarmer Missiles**  
[5][A][A][S][1 Hull]  
*Upgrade: Explosive Weapon*  
> [INSTALL] Pay [$][$][$] - fill [AMMO 6]  
> [A] Use up to [AMMO][AMMO][AMMO] - for each [AMMO] used, deal [#].  

**Rotary Launcher**  
[5][C][*][2 Hull]  
*Upgrade: Explosive Weapon*  
> [INSTALL] Pay [$][$][$] - fill [AMMO 3].  
> [A] Use [AMMO] - deal [#][#].  
> After you [A] this, use [%][%] - [A] this.

**Flak Guns**  
[2][E][1 Hull]  
*Upgrade: Kinetic Weapon*  
> [CYCLE] Pay [$] - fill [AMMO 4].  
> [#] Use [AMMO] - prevent [#][#] from **explosive weapons**.  
> [A] Use [AMMO][AMMO] - deal [#].

**Mag-fed Rockets**  
[2][C][ Hull]  
*Upgrade: Explosive Weapon*  
> [INSTALL] Pay [$] - fill [AMMO 2].  
> [A] Use [AMMO] - deal [#].
> After you [A] this, pay [$] - place [AMMO].

**Spinal Railcannon**  
[7][\*][\*][3 Hull][Slots 2]  
Upgrade: Kinetic Weapon    
> [A] Pay [$], use [%], [OFF] - deal [#][#][#][#] **devastating**.

**Mjolnir**  
[][][][][ Hull]  
Upgrade: Kinetic Weapon  
> [CYCLE] [INSTALL] Pay $$$$ - fill [AMMO 1].  
> [A] Use [AMMO] - deal [#] to [I] five times.  
> Before this is destroyed, use [AMMO] - deal [#] to [I] twice.

**EMP Blaster**  
[4][E][*][2 Hull]  
*Upgrade: Energy Weapon*  
> [A] Use [%][%] and choose an opponent's **weapon** or **shield** upgrade - [⏚] it, then [⏚] this.  

**Ambient Hardlight Projector**  
[1][A]  
*Upgrade: Shield*  
> As an additional cost to [ON] this, pay [%][%]. 
> While this is [ON], this ship gains **armored**.  
> [CYCLE] [⏚] this.

**Tessellation Field**  
[5][E *]  
*Upgrade: Shield*  
> As an additional cost to [ON] this, pay [%][%].  
> [#] [⏚] this - prevent up to [#][#][#].

**Reinforced Bulkhead**  
[2][C][Hull 3]  
*Upgrade: Armor*   

**Energized Plating**  
[3][A][S][Hull 2]  
*Upgrade: Armor*  
> [#] Use % - prevent up to [#] from **energy weapons**.

**CFP Reactor**  
[2][S][S]  
*Upgrade: Reactor*  
> [CYCLE] Gain [%]. [ENERGY 3]  

**ZPE Exciter**  
[6][A][E][S]  
*Upgrade: Reactor*  
> [CYCLE] Gain [%]. [ENERGY 6]  

**VI Nav Unit** (please kill me I am suck)  
[1][S]  
*Upgrade: Computer*  
> Before you [S] this ship, you may look at one adjacent unexplored location.

**Density Probe**  
[3][E]  
*Upgrade: Scanner*  
> The first time you gain [$] from [E] this [CYCLE], gain [$].

**War Room**  
[2][E]  
*Upgrade: Compartment*  
> When you wipe your dock, add 1 card to your dock - place one card in your dock on the bottom of your fleet.

**Recycler**  
[4][E][*]  
*Upgrade: Compartment*  
> When you draw up your hand, discard up to 2 cards - draw that many cards.

**Synchronization Matrix**  
[2][A][0 Slots]  
*Upgrade: Computer*  
> [CONDITION] The ship you attach this to must have no free [Upgrade Slots].  
> [CYCLE] Gain [%].

**Survey Scanner**  
[6][A][*][Hull 1]  
*Upgrade*  
> When you exploit and gain $, gain $.

**Thermal Conductor**  
[4][E][*]  
*Upgrade*  
> When you exploit and gain %, gain %.

**Deep Copy Archives**  
[4][S][S][Hull 1][Slots 2]    
Upgrade  
> After you buy a card, use [%] and [OFF] this - place the card on top of your deck.  

### Action Chart

| $ Cost  | Actions |
| ------------- | ------------- |
| 0  | 0  |
| 1  | 1  |
| 2  | 1  |
| 3  | 1/*  |
| 4  | 2/*  |
| 5  | 1*  |
| 6  | 3/1*  |
| 7  | 2*/** |  

### Cost Equations
**Damage**  
* Damage is linear: % = #
* Adding a negative modifier can reduce % or increase #
  * ⏚ after use
* Adding a positive modifier can increase % or decrease #
  * Damage modifier (piercing, accurate, devastating)

**Damage Prevention**  
* Damage prevention is linear with a +1 offset: %% = #, %%% = ##, %%%% = ###
* Adding a negative modifier can reduce % or increase #
  * ⏚ after use/cost to ON
  * Only blocks specific damage types (kinetic, energy, explosive)
  * Less powerful against specific damage types
* Adding a positive modifier can increase % or decrease #
 * More effective against specific damage types

Decklist:  

Events - 19              Research Cost  
Headhunting x1             (0)  
Standard Installation x1   (2)  
Research Grant x2          (1)  
Into the Void x2           (3)  
Galactic Designs x2        (4)  
Liquidation x1             (7)  
Barrage x1                 (3)  
Disrupt Logistics x2       (3)  
Maintenance Protocol x1    (1)  
Requisitioning x1          (4)  
Economy of Scale x1        (5)  
Distress Signal x2         (2)  
Home Beacon x2             (3)  
  
Upgrades - 8  
Photon Lance x1            (4)  
Laser Array x1             (4)  
Swarmer Rockets x1         (5)  
Ambient Hardlight x1       (1)  
Tesselation Field x1       (3)  
ZPE Exciter x1             (6)  
Density Probe x1           (2)  
VI Nav Unit x1             (1)  
  
Crew - 3  
Hans R. Fischer x1         (2)  
Susie Orbit x1    	   (3)  
Baron Magnus x1   	   (5)  


Construction Decklist:

14  
Assume Control  
Assume Control  
Simulation Analysis  
Simulation Analysis  

Hans  
Susie Orbit  

Research Grant  
Research Grant  
Into the Void  
Into the Void  
Distress Signal  
Distress Signal  

Density Probe  
Survey Scanner  

10  
Strength in Numbers  
Bombing Run  
Bombing Run  
Colonization  
Colonization  

Spare No Expense  
Spare No Expense  

EMP Blaster  
EMP Blaster  
CFP Reactor  

6  
Liquidation  
Liquidation  
Economy of Scale  
Economy of Scale  
Reconstruction Contract  
Reconstruction Contract  