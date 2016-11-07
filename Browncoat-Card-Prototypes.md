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
**Magnetic Raker** - Station  
[][]  
[][cost 3][hull 2]  
Deploy only at a **rocky** or **asteroid** location.

At the start of the turn, place 3 Resources on Magnetic Raker.

Activate, Burn: Take PWR Resources from Magnetic Raker. 

**Reclaimer**
ASSET: Ship - Mining
[][]  
[][][hull 5]  
At the start of the turn, gain 1 Resource if there is a face down card at this location.  
At the start of the turn, if this location is **space junk**, gain 1 Resource.  

##CREW
**! Captain Morris Bridger**

##EVENTS
**Human Shield**
[][]  
[][]  
.(hide behind enemy station card, no idea how to word this to fit with the Tactical Kinetic Assault card in the Alliance) (note, this shouldn't be a "surprise" card that causes the enemy to accidentally shoot their own station)

**Salvage**
[][]  
[][]  
Take control of a destroyed asset, give it half damage.

**Hasty Construction**
[][]  
[][]  
Play an asset for -1 cost but at -1 hull.

##UPGRADES
**Atmospheric Siphon**  
[Activate][Exploit]  
[power 0] [cost 2]  
Activate, Destroy: Exploit. Exploit. Only use when at a gas giant location.

**Liquefactor Mk III**
Upgraded laser weapon, good for mining, meh for attacking