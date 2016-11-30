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

##FLEETS  
**Jim's Planet Cracking Service**  
*We Grind Your Crust To Make Our Bread*  
[draw 5][reserve 1][infrastructure 3][deck 45]  

*Core Extraction*  
>At the end of your turn, if you control an exhausted location and have a capital ship there, flip the location over and place 3 VP on Jim's Planet Cracking Service.

*Repurpose*  
>At the start of your turn, you may choose an Asset you control and return it to your hand. If you do, you may play an Asset at any location with a capital ship you control, reducing the cost by the cost of the Asset you returned to your hand.  

*Franchising*  
>For each flipped over location on the board, you gain +1 Infrastructure.


##ASSETS
**Magnetic Raker**  
ASSET: Station  
[][]  
[][cost 3][hull 2]  
Deploy only at a **rocky** or **asteroid** location.  
At the start of the turn, place $3 on Magnetic Raker.

**Reclaimer**  
ASSET: Ship - Mining  
[][]  
[][][hull 5]  
At the start of the turn, gain 1 Resource if there is a face down card at this location. -- Seems underpowered, especially given cost.  
At the start of the turn, if this location is **debris**, gain 1 Resource. --This almost never happens, seems way underpowered.  

**!The Moby** -- UPDATE ME  
ASSET: Ship - Cargo  
[][][]  
[][hull 6]  
When your turn begins, you may Burn and move Moby Dick up to PWR distance.  
Activate: Remove any number of resources from an Asset you control at this location and place them on Moby Dick.  
Activate: Use only when a capital ship you control occupies this location. Take any number of resources from Moby Dick.  

**Pelican Class Hauler**  
ASSET: Ship - Cargo  
[][][]  
[][hull 4]  
When your turn begins, you may move Pelican Class Hauler to any location occupied by an installation or station asset you control.  
When your turn ends, if this location is occupied by a capital ship you control, you may take any number of resources from Pelican Class Hauler.  
Activate, Burn: Remove PWR resources from any Assets you control at this location and place them on Pelican Class Hauler.  

##CREW
**! Captain Morris Bridger**  
CREW: Officer - Veteran  
[][][]  
[][]  
When you play a weapons system upgrade, you may attach it to a ship asset you control at this location that has no upgrades.

##EVENTS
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

##UPGRADES
**Atmospheric Siphon**  
UPGRADE: System - Mining
[Activate][Exploit]  
[power 0][cost 2][hull 1]  
Activate, destroy Atmospheric Siphon: Exploit. Exploit. Only use when at a gas giant location. -- Seems weak, two activates for a double exploit with no other benefit? Can only be used on a specific location? Upgrade dies? Needs redo

**Liquefactor Mk III**  
UPGRADE: System - Weapon - Energy  
[][]  
[][cost 1]  
Activate: Exploit. Shuffle one card from your discard pile into your deck.  
Activate, Burn: Deal 2 damage.