**CARD NAME**: FACTION TYPE - SUBTYPES, ICONS, power POWER, cost COST, TEXT, hull HULL

* CARD NAME: Name of the card. If the card is unique, preface with !
* FACTION: Faction card belongs to. For now, Neutral, Alliance, Browncoats, or Technozealots.
* TYPE: Fleet card type. For now, Asset, Crew, Event, or Upgrade.
* SUBTYPES: Hyphen-separated subtype list. Examples: Ship, Pilot, Weapon, Station.
* ICONS: Hyphen-separated list of 0-3 icons, in order: Activate - Exploit - Maneuver
* POWER: Numeric value from 0-X. I'm thinking X is 3 for all normal cases. Referenced by card effects.
* COST: Numeric value from 0-X. I'm thinking X is 3 for all normal cases. Cost to play this card using its text.
* TEXT: Mechanics used by this card when it is played paying its COST.
* HULL: Exists only on Assets. Assets can take this much damage before they are destroyed.

##ASSETS
**Solar Collector**  
ASSET - Satellite  
[hull 2?][control -]  
[Activate][Move] -- how many icons should assets get?  
[power 1][cost 2] -- If cost 1, change to start of each turn.  
At the end of each turn, place one token on Solar Collector.  

##CREW
**! "Razor" McKenzie**: Neutral Crew - Pilot, Activate - Exploit - Maneuver, power 2, cost 1: You are immune to damage caused by locations.

**! Reznus Graves, Bounty Hunter**  
Deactivate an enemy crew until bounty paid

##EVENTS
**Opportunism**  
EVENT  
[Exploit][Maneuver]  
[power 3][cost 1]  
Play only when you control this location. Choose a **station**, **satellite** or **installation** you do not own. You gain control of it until the end of the turn.

**Palladium Rush**   
EVENT: Job  
[Activate][Maneuver]  
[power 2][cost 1]  
Maneuver up to two times. Your final Maneuver must be to an unexplored location. If it is an **asteroid**, Exploit.

**Gravity Assist**  
EVENT: Tactic  
[Activate][Maneuver]  
[power 2][cost 2]   
Maneuver two times. Your first Maneuver must not be to a location occupied by your opponent.

**Engage Warp Drive**  
EVENT: Order  
[Activate][Maneuver]  
[power 1][cost 3]  
Remove your capital ship from this location. It is considered to be in hyperspace. When your turn begins, Maneuver the ship to any explored location.

**Full Power to Weapons!**   
EVENT: Order  
[Activate]  
[cost 1][power 1]  
Activate a **weapon system**. Increase any damage dealt by 2. -- Do we need to include "Paying all costs" ?

**Coolant Flush**  
EVENT  
[Activate]  
[cost 0][[power ]  
Activate an ability that said it can't be used again this turn, paying all costs.

##UPGRADES
**Fusion Manifold**: Neutral Upgrade - Engine, Activate - Exploit, power 0, cost 3: Activate: Maneuver. You may take up to 2 unpreventable damage. If you do, draw cards equal to the damage you took.

**De-Orbiter**  
Upgrade  
[hull 3]  
[][]  
[power 1][cost 5]  
Activate, Burn, $2: In Burn turns, a station is destroyed (at the beginning of turn or end?). -- Is this underpowered? To answer we'll need to know average station hull and average damage per activate and per $, paired with how much benefit the opponent gets while the station is still active.