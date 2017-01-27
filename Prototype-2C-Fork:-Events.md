#System Changes
###Events replace actions
Instead of events having a triggering play condition, they replace whatever action type they have assigned. When a player takes an action, he may choose to take the action as normal, or play an event matching the action from hand, paying its cost.

###Development types for events
These types are only for internal use; they will not be used as subtypes
* Enhancement: these events will give back the action used to play them and enhance that action
* Conversion: these events will give the player a different action than the one used to play it
* Replacement: these events will not give the player an action back, instead having a powerful, unique effect
* Tempo: these events will grant at least two actions, typically with an additional cost

###Removal of one per location
One per location is unnecessary with 2-per deck limit. If needed in rare circumstances, these effects will reside in the text box. (example: Admirals and Captains)

###Outstanding questions
Do event cards need action icons?  Should they instead feature the icon(s) of the actions that use them?  
Can we bring the cost down on most events since they don't grant extra actions/plays now?  
How do events interact with wildcard action tokens? Can you use a wildcard action token to play any event, or do you have to discard a card to choose an action, then play an event to replace it?

#Card Rewrites
###Template
####**Card Name**  
*[ICON(S)][Burn X][Max X (Default 2)]*  
*[Cost X][TYPE: Subtypes]*  
>Card Text.

###Neutral
####**Opportunism**  
*[E][Burn 3]*  
*[Cost 1][EVENT]*  
>Maneuver, then unload an asset at the destination. You may choose to unload an asset you don't control if you control the destination.

####**Palladium Rush**
*[E][Burn 2]*  
*[Cost 1][EVENT: Job]*    
>Discard your hand, then maneuver to an unexplored location. If it is an asteroid, exploit.

####**Gravity Assist**
*[M][Burn 2]*  
*[Cost 4][EVENT: Tactic]*     
>Maneuver a ship twice. Your first maneuver must not be to a location occupied by your opponent.

####**Engage Warp Drive**
*[M][Burn 1]*  
*[Cost 3][EVENT: Order]*  
>Place a ship in hyperspace and attach this to your fleet. When you reveal a strategy, you may maneuver the ship to any explored location and discard this.

####**Full Power to Weapons!**  
*[A][Burn 1]*  
*[Cost 0][EVENT: Order]*   
>Activate a weapon and increase any damage it deals by 2. OFF the weapon.

####**Coolant Flush**  
*[A][Burn 0]*  
*[Cost 0][EVENT]*  
>Activate an ability on a ship, then ON a card attached to that ship.

####**Full Burn** 
*[M][Burn 3]*  
*[Cost 1][EVENT]*  
>Maneuver, increasing distance by 1. You may ignore any departure or arrival effects.
[NOTE: formerly Maneuver Event A]

####**Windfall**  
*[E][Burn 1]*  
*[Cost 2][EVENT]*  
>Exploit, then draw a card for each $ you gain.
[NOTE: formerly exploit event A)

####**Conservation Study**  
*[A][Burn 2]*  
*[Cost 0][EVENT]* 
>Gain $7, then lose 1 VP unless your opponent depleted a location this cycle.
[NOTE: formerly exploit event]

####**Rear Admiral Marcus Garrick**   
*[A M][Burn 2][Max 1]*  
*[Cost 5][CREW: Admiral]*  
>You may only have one admiral.
>
>When you burn a card, you may place it your hand after resolving the effect, then OFF this.
[NOTE: formerly burn event, move this to crew]

####**CWO Jorge Rodriguez** 
*[A E M][Burn 1][Max 1]*  
*[Cost 3][CREW: Officer]*  
>When this ship would take damage, you may maneuver to an adjacent explored location, then OFF this.
[NOTE: formerly defense event, move this to crew]

####**Emergency Repairs** 
*[A][Burn 3]*  
*[Cost 3][EVENT]*  
>BRN up to three cards, then remove BRN damage from your ships.
[NOTE: formerly repair event]

####**Unexpected Discovery** 
*[E][Burn 2]*  
*[Cost 0][EVENT]*  
>Exploit an asteroid or giant, then if this location is depleted place two exploit tokens on it.
[NOTE: formerly deplete event]

###Synedrion
####**Logistical Ramifications**  
*[A][Burn 1]*  
*[Cost 2][EVENT]*  
>Activate a weapon, then if you dealt any damage, your opponent discards two cards at random.
[NOTE: formerly attack event]

####**Manifest Destiny** (formerly victory event)
*[M][Burn 3][Max 1]*  
*[Cost 5][EVENT]*  
>Maneuver, then if you destroyed an asset your opponent controlled this cycle, gain 1 VP.
>Shuffle this into your deck.

####**Albion Academy Graduation**  
*[E][Burn 2][Max 1]*  
*[Cost 3][EVENT: Celebration]*  
>Look at the top ten cards of your deck and choose up to three officers, then add them to your hand. Shuffle your deck.

####**Banshee Loop** (formerly Tactical Kinetic Assault, move to Independents?)   
*[M][Burn 2][Max 1]*  
*[Cost 3][EVENT: Tactic - Piloting]*  
>Maneuver a ship, then deal 3 unblockable damage at its location. OFF all cards attached to the ship and end your action phase. 

####**Sleeper Agent**  
*[A][Burn 2][Max 1]*  
*[Cost 1][EVENT: Espionage]*  
>Play only when your opponent has at least 8 VP.  
>Kill a unique crew, then shuffle this into your deck.

<hr/>
RESUME FROM HERE
<hr/>

####**Requisitioning**
*[X][Burn 2]*  
*[Cost 2][EVENT: Orders]*  
>Exploit, then if you control the exploited location, unload 1 from all assets at the location (including assets you don't control).

####**Body Double**  
*[E][Burn 2]*  
*[Cost 0][EVENT: Espionage]*  
>Take a unique crew from your discard and play it, ignoring all costs.
[NOTE: fair because you aren't getting the exploit]

####**Hostile Takeover**  
*[E][Burn 2]*  
*[Cost 1][EVENT: Piracy]*  
>Attach this to an asset. You control this asset.
>
>Cycle -> If you do not control this location, discard this.

###Independents
####**Rare Minerals**  
*[E][Burn 2]*  
*[Cost 5][EVENT: Commercial]*  
>Exploit an asteroid, then gain $8.  
[NOTE: formerly Mining Event A]

####**Supply and Demand**  
*[E][Burn 2]*  
*[Cost 2][EVENT: Commercial]*  
>Exploit, then draw cards equal to the remaining exploit tokens on the location.
[NOTE: formerly Mining Event B]

####**Overtime**  
*[E][Burn 2]*  
*[Cost 0][EVENT: Commercial]*  
>Exploit, then if the location is a giant, exploit.
[NOTE: formerly Mining Event C]

####**Prosperity**  
*[A][Burn 1]*  
*[Cost 0][EVENT: Celebration]*  
>Attach this to your fleet. Whenever you gain at least $2, place $1 on this.
>
>Cycle -> If this has $10 on it, gain 1 VP, then discard this.
[NOTE: formerly Prosperity Event A]

####**Wheeling and Dealing**  
*[A][Burn 1][Max 2]*  
*[Cost 10]*  
>Play this at the start of the Strategy phase.
>
>You gain 1 VP. Your opponent gains $5. 
[NOTE: formerly Prosperity Event B, and please god rename this]

####**Construction Event**  
*[A][Burn 1][Max 2]*  
*[Cost 0]*  
>Play when you deploy an asset.
>
>Reduce the cost of the asset by 2. It takes 1 DMG.

**Human Shield**  
EVENT: Tactic
[][]  
[][cost 0]  
Choose a **station**. Until the end of the turn, prevent all damage to this capital ship as long as the chosen **station** is active.

**Salvage**  
(**Restore Power** ?)  
Event: Job
[][]  
[][cost 0]  
Choose a face down card and flip it over. Place damage on it equal to half its hull value, rounding down. You control this Asset.

**Long Haul**  
Event: Job  
[][][]  
[][]  
Choose a ship asset you control. Activate the chosen ship. Move the chosen ship to a location you control, or a location occupied by a capital ship you control. Activate the chosen ship.

**Hasty Construction**  
EVENT: Job  
[][]  
[][cost 0]  
Deploy an Asset with a printed hull value of 2 or more, reducing the cost by 2. Place one damage on it.

**Parley**  
EVENT  
[][]  
[][cost 3]  
Neither player may resolve an effect at this location that would deal any amount of damage for the remainder of this turn.

###Technozealots
**Predictive Markets**  
[][][]  
[][cost 0]  
Look at the bottom five cards of your deck. Put any amount on the top of your deck, in the order you choose. Discard the rest.

**Rapid Prototyping**
[][][]  
[][cost 3]    
Resolve one: 
* place one token each on two different **projects**
* place one token on one **project** and return Rapid Prototyping to your hand.

**Holodeck Malfunction**  
**Routine Holodeck Maintenance**  
[][][]  
[][cost 2]  
Resolve one:
* Activate. Exploit.
* Play two crew, reducing the cost of each by 2.

**Picard Maneuver**(Trek reference)  
**Hyperspace Ambush**  
[][][]  
[][cost 1]  
Maneuver. You may ignore any on arrival effects controlled by your opponent. You may immediately take another action.

**Overclocked**  
[][][]  
[][]  
Choose a weapons system and resolve one: 
* The system takes damage equal to the number of tokens on it.
* Remove all tokens from the system. It cannot be used for the rest of the turn.

**Feedback**  
[][][]  
[][]  
Choose a capital ship and resolve one:
* For the rest of the turn, this capital ship takes 1 additional damage every time it takes damage.
* For the rest of the turn, this capital ship deals 1 damage every time it takes damage.

**All Must Rest**  
[][][]  
[][]  
End the turn.  
