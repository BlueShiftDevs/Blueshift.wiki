## Cards
[System Changes](#system-changes)  
[Events and Crew](#neutral)   

## Decklists
[Control Deck](#control-deck)  
[Mining Deck](#mining-deck)

# System Changes
### Events replace actions
Instead of events having a triggering play condition, they replace whatever action type they have assigned. When a player takes an action, he may choose to take the action as normal, or play an event matching the action from hand, paying its cost.

Costs on events will now be a single action icon, followed by a number of resources, and 0-3 energy glyphs. When paying for an event, the player must discard an icon matching the event, then pay the required amount of resources from their pool, then for each energy glyph, choose a capital ship and pay that much energy from its pool. The same capital ship cannot be chosen more than once, and events will never have more than three energy glyphs. Each capital ship that paid energy is considered a "chosen ship," which may be referred to in the text of the event. If a player has lost enough capital ships such that paying for an event's energy is impossible, he may not play that event. 

Events cannot be paid for with wildcard tokens; wildcard tokens can only be used to perform the three core actions by discarding a card from hand.

### Development types for events
These types are only for internal use; they will not be used as subtypes
* Enhancement: these events will give back the action used to play them and enhance that action
* Conversion: these events will give the player a different action than the one used to play it
* Replacement: these events will not give the player an action back, instead having a powerful, unique effect
* Tempo: these events will grant at least two actions, typically with an additional cost

### Removal of one per location
One per location is unnecessary with 2-per deck limit. If needed in rare circumstances, these effects will reside in the text box. (example: Admirals and Captains)

# Card Rewrites
### Event Card Template
#### **Card Name**  
*[Icon $X (%1 %2 %3)][Burn X][Max X (Default 2)]*  
*[TYPE: Subtypes]*  
*[Dev notes]*  
>Card Text.

### Neutral
#### **Opportunism**  
*[E][Burn 3]*  
*[Cost 1][EVENT][Conversion/Enhancement]*  
>Maneuver, then unload an asset at the destination. You may choose to unload an asset you don't control if you control the destination.

#### **Palladium Rush**
*[E][Burn 2]*  
*[Cost 1][EVENT: Job][Enhancement/Tempo]*    
>Discard your hand, then maneuver to an unexplored location. If it is an asteroid, exploit.

#### **Gravity Assist**
*[M][Burn 2]*  
*[Cost 4][EVENT: Tactic][Tempo]*     
>Maneuver a ship twice. Your first maneuver must not be to a location occupied by your opponent.

#### **Engage Warp Drive**
*[M][Burn 1]*  
*[Cost 3][EVENT: Order][Enhancement/Tempo/Replacement? it's sort of all three]*  
>Place a ship in hyperspace and attach this to your fleet. When you reveal a strategy, you may maneuver the ship to any explored location and discard this.

#### **Full Power to Weapons!**  
*[A][Burn 1]*  
*[Cost 0][EVENT: Order][Enhancement]*   
>Activate a weapon and increase any damage it deals by 2. OFF the weapon.

#### **Coolant Flush**  
*[A][Burn 0]*  
*[Cost 0][EVENT][Enhancement]*  
>Activate an ability on a ship, then ON a card attached to that ship.

#### **Full Burn** 
*[M][Burn 3]*  
*[Cost 1][EVENT][Tempo]*  
>Maneuver, increasing distance by 1. You may ignore any departure or arrival effects.  
[NOTE: formerly Maneuver Event A]

#### **Windfall**  
*[E][Burn 1]*  
*[Cost 2][EVENT][Enhancement]*  
>Exploit, then draw a card for each $ you gain.  
[NOTE: formerly exploit event A)

#### **Conservation Study**  
*[A][Burn 2]*  
*[Cost 0][EVENT][Replacement]* 
>Gain $7, then lose 1 VP unless your opponent depleted a location this cycle.  
[NOTE: formerly exploit event]
[NOTE: Seems kinda weak]

#### **Rear Admiral Marcus Garrick**   
*[A M][Burn 2][Max 1]*  
*[Cost 5][CREW: Admiral]*  
>You may only have one admiral.
>
>When you burn a card, you may place it your hand after resolving the effect, then OFF this.  
[NOTE: formerly burn event, move this to crew]

#### **CWO Jorge Rodriguez** 
*[A E M][Burn 1][Max 1]*  
*[Cost 3][CREW: Officer]*  
>When this ship would take damage, you may maneuver to an adjacent explored location, then OFF this.  
[NOTE: formerly defense event, move this to crew]

#### **Emergency Repairs** 
*[A][Burn 3]*  
*[Cost 3][EVENT][Replacement]*  
>BRN up to three cards, then remove BRN damage from your ships.  
[NOTE: formerly repair event]

#### **Unexpected Discovery** 
*[E][Burn 2]*  
*[Cost 0][EVENT][Enhancement]*  
>Exploit an asteroid or giant, then if this location is depleted place two exploit tokens on it.  
[NOTE: formerly deplete event]

### Synedrion
#### **Logistical Ramifications**  
*[A][Burn 1]*  
*[Cost 2][EVENT][Enhancement]*  
>Activate a weapon, then if you dealt any damage, your opponent discards two cards at random.  
[NOTE: formerly attack event]

#### **Manifest Destiny** (formerly victory event)
*[M][Burn 3][Max 1]*  
*[Cost 5][EVENT][Enhancement]*  
>Maneuver, then if you destroyed an asset your opponent controlled this cycle, gain 1 VP.
>Shuffle this into your deck.

#### **Albion Academy Graduation**  
*[E][Burn 2][Max 1]*  
*[Cost 3][EVENT: Celebration][Replacement]*  
>Look at the top ten cards of your deck and choose up to three officers, then add them to your hand. Shuffle your deck.

#### **Banshee Loop** (formerly Tactical Kinetic Assault, move to Independents?)   
*[M][Burn 2][Max 1]*  
*[Cost 3][EVENT: Tactic - Piloting][Tempo]*  
>Maneuver a ship, then deal 3 unblockable damage at its location. OFF all cards attached to the ship and end your action phase.(This should be expensive, or maybe need to force the "end your action phase" part to actually hurt rather than letting them do this last? Maybe also cost %?) 

#### **Sleeper Agent**  
*[A][Burn 2][Max 1]*  
*[Cost 1][EVENT: Espionage][Replacement]*  
>Play only when your opponent has at least 8 VP.  
>Kill a unique crew, then shuffle this into your deck.

#### **Requisitioning**
*[E][Burn 2]*  
*[Cost 2][EVENT: Orders][Enhancement]*  
>Exploit, then if you control the exploited location, unload 1 from all assets at the location (including assets you don't control).

#### **Body Double**  
*[E][Burn 2]*  
*[Cost 0][EVENT: Espionage][Replacement]*  
>Take a unique crew from your discard and play it, ignoring all costs.  
[NOTE: fair because you aren't getting the exploit]

#### **Hostile Takeover**  
*[E][Burn 2]*  
*[Cost 1][EVENT: Piracy][Replacement]*  
>Attach this to an asset. You control this asset.
>
>Cycle -> If you do not control this location, discard this.

### Independents
#### **Rare Minerals**  
*[E][Burn 2]*  
*[Cost 5][EVENT: Commercial][Enhancement]*  
>Exploit an asteroid, then gain $8.  
[NOTE: formerly Mining Event A]

#### **Supply and Demand**  
*[E][Burn 2]*  
*[Cost 2][EVENT: Commercial][Enhancement]*  
>Exploit, then draw cards equal to the remaining exploit tokens on the location.  
[NOTE: formerly Mining Event B]

#### **Overtime**  
*[E][Burn 2]*  
*[Cost 0][EVENT: Commercial][Tempo]*  
>Exploit, then if the location is a giant, exploit.  
[NOTE: formerly Mining Event C]

#### **Prosperity**  
*[A][Burn 1]*  
*[Cost 0][EVENT: Celebration][Replacement]*  
>Attach this to your fleet. Whenever you gain at least $2, place $1 on this.
>
>Cycle -> If this has $10 on it, gain 1 VP, then discard this.  
[NOTE: formerly Prosperity Event A]

#### **Wheeling and Dealing**  
*[A][Burn 1]*  
*[Cost 10][EVENT: Commercial][Replacement]*  
>You gain 1 VP. Your opponent gains $5.  
[NOTE: formerly Prosperity Event B, and please god rename this]

#### **Hasty Construction**  
*[A][Burn 1]*  
*[Cost 0][EVENT: Commercial][Replacement]*  
>Deploy an asset, reducing the cost by 4. It takes 1 DMG.

#### **Human Shield**  
*[M][Burn 1]*  
*[Cost 0][EVENT: Tactic][Replacement]*  
>Attach this to a station. Prevent all damage to your ships at this location.
>
>Cycle -> Discard this.

#### **Restore Power**  
*[A][Burn 1]*  
*[Cost 0][EVENT: Job][Replacement]*  
>Flip over a face down asset, then attach this to it and place damage on it equal to half its hull value, rounding down. 
>
>You control this asset.
[What is this?]

#### **Long Haul**  
*[M][Burn 1][Enhancement]*  
*[Cost 0][EVENT: Job]*  
>Maneuver. Move a cargo asset you control to any explored location, then unload it.

#### **Parley**  
*[A][Burn 1][Replacement]*  
*[Cost 3][EVENT: Tactic]*  
>Attach to an explored location. Neither player may deal any damage here.
>
>Cycle -> Discard this.

### Technozealots
#### **Predictive Markets**  
*[A][Burn 1][Replacement]*  
*[Cost 0][EVENT: Research]*  
>Look at the bottom five cards of your deck, then put any amount on the top of your deck, in the order you choose. Discard the rest.

#### **Rapid Prototyping**
*[E][Burn 1][Replacement]*  
*[Cost 3][EVENT: Research]*  
>Resolve one: 
>* Place one progress on two different projects.
>* Place one progress on one project and return this to your hand.

#### **Routine VR Maintenance**  
*[A][Burn 1][Max 1]*  
*[Cost 2][EVENT][Tempo/Replacement]*  
>Resolve one:
>* Activate. Exploit.
>* Play two crew, reducing the cost of each by 2.  
[NOTE: alternate name is Holodeck Malfunction, too star trek?]

#### **Hyperspace Ambush**  
*[M][Burn 1][Max 1]*  
*[Cost 3][EVENT: Tactic][Tempo]*  
>Maneuver. You may immediately take another action.  
[NOTE: alternate name is Picard Maneuver, def too star trek]

#### **Overclocked**  
*[A][Burn 1][Max 1]*  
*[Cost 1][EVENT]*  
>Resolve one: 
>* Choose a ship and resolve two attack triggers it controls.
>* OFF a weapon (you may choose a weapon you do not control).  
[NOTE: this card is weird and I don't like it, I'll revisit it later]

#### **Feedback**  
*[A][Burn 1][Max 1]*  
*[Cost 1][EVENT]*  
>Choose a capital ship and attach this to it.  
>Cycle -> Discard this.  
>This ship takes damage -> Resolve one:
>* This ship takes 1 damage.
>* This ship deals 1 damage.

#### **All Must Rest**  
*[E][Burn 1][Max 1]*  
*[Cost 3][EVENT]*  
>End the cycle, resolving all cycle triggers.  

# Decks

#### Control Deck  

<table>
<th colspan="3">Control Deck</th>
<tr>
<td style="vertical-align:top">
FLEET (1)  

[Control Fleet](http://blueshiftcards.azurewebsites.net/cards/Details/0160)   
</td>
<td colspan="2" style="vertical-align:top">
SHIPS (3)  

[Scout Ship](http://blueshiftcards.azurewebsites.net/cards/Details/0030)  
[Control Ship](http://blueshiftcards.azurewebsites.net/cards/Details/0002)  
[Guardian Ship](http://blueshiftcards.azurewebsites.net/cards/Details/0031)  
</td>
</tr>
<tr>
<td style="vertical-align:top">
STRATEGIES (6)  

[Skies on Fire](http://blueshiftcards.azurewebsites.net/cards/Details/0171)  
[Commercialization](http://blueshiftcards.azurewebsites.net/cards/Details/0178)  
[Sychronized Maneuvers](http://blueshiftcards.azurewebsites.net/cards/Details/0175)  
[Headhunting](http://blueshiftcards.azurewebsites.net/cards/Details/0170)  
[Fleetwide Refit](http://blueshiftcards.azurewebsites.net/cards/Details/0173)  
[War Room](http://blueshiftcards.azurewebsites.net/cards/Details/0176)  
</td>
<td style="vertical-align:top">
ASSETS (9)  

[1x OCF-27 "Sentinel"](http://blueshiftcards.azurewebsites.net/cards/Details/0004)  
[1x OCF-36A "Stargazer"](http://blueshiftcards.azurewebsites.net/cards/Details/0005)   
[1x Highcastle](http://blueshiftcards.azurewebsites.net/cards/Details/0007)  
[3x Type-4 Civilian Habitation](http://blueshiftcards.azurewebsites.net/cards/Details/0008)  
[2x Type-8 Palatial Habitation](http://blueshiftcards.azurewebsites.net/cards/Details/0009)  
[1x Energy Matrix](http://blueshiftcards.azurewebsites.net/cards/Details/0003)  
</td>
<td style="vertical-align:top">
EVENTS (7)

[2x Aristocratic Privilege](http://blueshiftcards.azurewebsites.net/cards/Details/0148)  
[2x Reactor to Max](http://blueshiftcards.azurewebsites.net/cards/Details/0070)  
[2x Logistical Ramifications](http://blueshiftcards.azurewebsites.net/cards/Details/0123)  
[1x Manifest Destiny](http://blueshiftcards.azurewebsites.net/cards/Details/0124)  
</td>
</tr>
<tr>
<td style="vertical-align:top">
LOCATIONS (5)  

[Garden Planet](http://blueshiftcards.azurewebsites.net/cards/Details/0019)  
[Metallic Planet](http://blueshiftcards.azurewebsites.net/cards/Details/0020)  
[Volcanic Planet](http://blueshiftcards.azurewebsites.net/cards/Details/0018)  
[Ringed Giant](http://blueshiftcards.azurewebsites.net/cards/Details/0022)  
[Hyperspace Conduit Remnant](http://blueshiftcards.azurewebsites.net/cards/Details/0024)  
</td>
<td style="vertical-align:top">
CREW (4)  

[1x Charlemagne Antioch III](http://blueshiftcards.azurewebsites.net/cards/Details/0190)  
[1x Therese Trastamara](http://blueshiftcards.azurewebsites.net/cards/Details/0193)  
[2x Academy Engineers](http://blueshiftcards.azurewebsites.net/cards/Details/0192)
</td>
<td style="vertical-align:top">
UPGRADES (10)  

[2x System Codex](http://blueshiftcards.azurewebsites.net/cards/Details/0102)  
[2x Flash Deflector](http://blueshiftcards.azurewebsites.net/cards/Details/0097)  
[2x Mass Reactor](http://blueshiftcards.azurewebsites.net/cards/Details/0081)  
[2x HOLEPUNCHLOL](http://blueshiftcards.azurewebsites.net/cards/Details/0106)  
[2x Hellion Laser](http://blueshiftcards.azurewebsites.net/cards/Details/0084)  
</td>
</tr>
<table>

#### Mining Deck  

<table>
<th colspan="3">Mining Deck</th>
<tr>
<td style="vertical-align:top">
FLEET (1)  

[Deplete Fleet](http://blueshiftcards.azurewebsites.net/cards/Details/0163)  
</td>
<td colspan="2" style="vertical-align:top">
SHIPS (3)  

[Mining Ship](http://blueshiftcards.azurewebsites.net/cards/Details/0032)  
[Construction Ship](http://blueshiftcards.azurewebsites.net/cards/Details/0033)  
[Repair Ship](http://blueshiftcards.azurewebsites.net/cards/Details/0034)  
</td>
</tr>
<tr>
<td style="vertical-align:top">
STRATEGIES (6)  

[Commercialization Strategy](http://blueshiftcards.azurewebsites.net/cards/Details/0178)  
[Maneuver Strategy](http://blueshiftcards.azurewebsites.net/cards/Details/0175)  
[Recruit Strategy](http://blueshiftcards.azurewebsites.net/cards/Details/0170)  
[Repair Strategy](http://blueshiftcards.azurewebsites.net/cards/Details/0174)  
[Deplete Strategy](http://blueshiftcards.azurewebsites.net/cards/Details/0172)  
[War Room Strategy](http://blueshiftcards.azurewebsites.net/cards/Details/0176)  
</td>
<td style="vertical-align:top">
ASSETS (11)  

[1x Exploit Asset A](http://blueshiftcards.azurewebsites.net/cards/Details/0040)  
[2x Exploit Asset B](http://blueshiftcards.azurewebsites.net/cards/Details/0041)  
[2x Exploit/Control Asset](http://blueshiftcards.azurewebsites.net/cards/Details/0042)  
[2x Cargo Asset A](http://blueshiftcards.azurewebsites.net/cards/Details/0043)  
[2x Cargo Asset B](http://blueshiftcards.azurewebsites.net/cards/Details/0044)  
[2x Collector Asset B](http://blueshiftcards.azurewebsites.net/cards/Details/0046)  
</td>
<td style="vertical-align:top">
EVENTS (8)  

[2x Rare Minerals](http://blueshiftcards.azurewebsites.net/cards/Details/0131)  
[2x Supply and Demand](http://blueshiftcards.azurewebsites.net/cards/Details/0132)  
[1x Overtime](http://blueshiftcards.azurewebsites.net/cards/Details/0133)  
[1x Prosperity](http://blueshiftcards.azurewebsites.net/cards/Details/0134)  
[1x Wheeling and Dealing](http://blueshiftcards.azurewebsites.net/cards/Details/0135)  
[1x Unexpected Discovery](http://blueshiftcards.azurewebsites.net/cards/Details/0122)  
</td>
</tr>
<tr>
<td style="vertical-align:top">
LOCATIONS (5)  

[Palladium-107 Asteroid](http://blueshiftcards.azurewebsites.net/cards/Details/0001)  
[Hazardous Debris](http://blueshiftcards.azurewebsites.net/cards/Details/0016)  
[Uranium Asteroid](http://blueshiftcards.azurewebsites.net/cards/Details/0017)  
[White Hole](http://blueshiftcards.azurewebsites.net/cards/Details/0026)  
[Ringed Giant](http://blueshiftcards.azurewebsites.net/cards/Details/0022)  
</td>
<td style="vertical-align:top">
CREW (3)  

[1x Merchant Captain Faris al-Ard](http://blueshiftcards.azurewebsites.net/cards/Details/0061)  
[2x Mining Crew](http://blueshiftcards.azurewebsites.net/cards/Details/0194)  
</td>
<td style="vertical-align:top">
UPGRADES (8)  

[1x Polarized Armor](http://blueshiftcards.azurewebsites.net/cards/Details/0100)  
[1x Survey Scanner](http://blueshiftcards.azurewebsites.net/cards/Details/0103)  
[1x Thermal Conductor](http://blueshiftcards.azurewebsites.net/cards/Details/0104)  
[1x Ambient Field](http://blueshiftcards.azurewebsites.net/cards/Details/0096)  
[1x Cargo Defense System](http://blueshiftcards.azurewebsites.net/cards/Details/0098)  
[1x Combustion Capacitor](http://blueshiftcards.azurewebsites.net/cards/Details/0082)  
[1x Auto-targeting Heavy Laser](http://blueshiftcards.azurewebsites.net/cards/Details/0086)  
[1x Tractor Beam Upgrade](http://blueshiftcards.azurewebsites.net/cards/Details/0105)  
</td>
</tr>
<table>