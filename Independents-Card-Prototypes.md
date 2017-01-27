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

##ASSETS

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