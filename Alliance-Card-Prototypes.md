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
**G.R.A.I.L.**  (yes this name is horrible, don't worry I'll change it)  
[draw 5][reserve 2][infrastructure 5][deck 45]  

*Operational Stipend*
>The first time you Exploit each turn, gain 1R.

*Phase 2*
>If you control at least 1 exhausted location at the end of your turn, place 1 VP on G.R.A.I.L.

##CAPITAL SHIPS
**Accalon**  
*XM-9800 Experimental Surveyor*  
[hull 8][command 2][logistics 4]  

*Orbital Scanning*  
>When you explore a location, Exploit.  

*Prototype Jump Drive*
>**System - Engine**  
>When the game begins, place 3 tokens on Prototype Jump Drive.
>
>Activate, Burn, 1 token: Choose a location PWR distance away and Maneuver to it. If there are no locations to choose, take 1 damage. 

*Low Orbit Plasma Cannon*
>**System - Weapon - Energy**  
>Activate: Destroy one **installation**. You may not use High Orbit Laser for the rest of the turn.
>
>Activate, Burn: Your opponent Burns. Deal damage equal to the highest PWR among both players. You may not use High Orbit Laser for the rest of the turn.


**Esclabor**  
*AM-4500 Light Cruiser*  
[hull 10][command 4][logistics 3]

*Interdiction*  
>Your opponent must discard one card as an additional cost to Maneuver while occupying this location.

*Heavy Armor Plating*
>**Armor**  
>[hull 5]  
>When you would take damage, you may prevent the damage and deal that much damage to Heavy Armor Plating.
>  
>When your turn begins, you may discard 1 card to remove 1 damage from Heavy Armor Plating.

*Mass Driver*
>**System - Weapon - Kinetic**  
>Activate, Burn: Add PWR tokens to Mass Driver  
>
>Activate, Burn, 1 token: Deal PWR damage.

*Flak Guns*
>**System - Weapon - Kinetic**  
>  
>Activate, Burn: Deal 1 damage each to up to PWR targets


**Gaheris**  
*AM-3200B Fast Response Carrier*  
[hull 12][command 3][logistics 3]  

*Rapid Deployment*  
>Once per turn, when a **squadron** is played, you may play an additional **squadron**, paying all costs.

*Modular Hangar*  
>**Facility - Hangar**  
>When you Maneuver, you may move up to three **squadrons** to the destination location.  

*Light Cannon*  
>**System - Weapon - Kinetic**  
>[hull 3]  
>Activate: Deal 2 damage.

*Scatter Cannons*  
>**System - Weapon - Energy**  
>Activate, Burn: Deal PWR damage split as you choose among any **ships** or **squadrons**.


##ASSETS
**Skyhook**  
ASSET: Station    
[][][]  
[][cost 4][hull 4]  
At the start of your turn, 
When you Exploit, gain 2 resources.  

**!Podsvetie**  
ASSET: Installation  
[][][]  
[][][hull 10][control 2]  
Podsvetie can have up to two non-engine upgrades attached to it.  
When you would kill a non-squad crew that your opponent controls, you may instead place it beneath Podsvetie and place 1 VP on Podsvetie.

##CREW
!**Captain William Jakande**

**!Admiral Trenton Blake**  
CREW: Admiral  
[][][]  
[][cost 3]    
You may only have one **admiral** in play at once.  

All your capital ships at this location gain: "The first time you Burn when using an ability on a **weapons system** each turn, place the burned card in your hand instead of your discard pile."

**!Admiral Chelsie Lockheart**  
CREW: Admiral  
[][][]  
[][cost 2]   
You may only have one **admiral** in play at once.

For the purposes of determining control of this location, ignore one capital ship controlled by your opponent.


**!Morgana**  
CREW: Assassin  
[][][]  
[][cost 3][crew cost 0]  
Activate, 2R: Move Morgana to an opponent's capital ship.  
Activate, end your turn: Only use this ability when Morgana is on an opponent's capital ship. Choose a non-squad crew on that ship. Kill that crew and place 1 VP on Morgana. Move Morgana back to your capital ship.

**Loyal Retainer**  
CREW: Soldier  
[][][]  
[][cost 2][crew cost: 1]  
Activate, Burn: Use only if your opponent has a Crew occupying this capital ship. Your opponent Burns. If your PWR is equal to or greater than your opponent's PWR, kill an opponent's Crew on this capital ship.

When a unique Crew you control on this capital ship would be killed, you may kill Loyal Retainer to prevent the effect.

**Disgraced Captain**  
[][][]  
[][]  
CREW: Officer  
Play only at a location you control. Play on an opponent's capital ship.  
Your opponent's presence is reduced by 1 at this location.

**Incompetent Officer**  
[][][]  
[][]  
CREW: Officer  
Play only at a location you control. Play on an opponent's capital ship.  
When your opponent is resolving an Activate ability on this ship, reduce PWR by 1.

**Fugitive Noble**  
[][][]  
[][]  
CREW: Noble  
Play only at a location you control. Play on an opponent's capital ship.  
The first time each turn your opponent would gain any resources at this location, place 1 resource on Fugitive Noble.  
When Fugitive Noble is killed, take all resources from him.

##EVENTS
**Albion Academy Graduation**  
[][][]  
[][]  
EVENT: Celebration  
Look at the top ten cards of your deck and choose up to three officers. Play them in any order, paying all costs. Shuffle your deck.

**Tactical Kinetic Assault**    
[][][]    
[][cost 3]  
Choose a kinetic weapon system. Deal 3 unpreventable damage to a station and 3 unpreventable damage to a ship. You may not use this system for the rest of the turn. 

**Sleeper Agent**  
[][][]  
[][cost 1]  
Play only when your opponent has at least 10 VP. Kill a unique crew. Shuffle Sleeper Agent back into your deck.

**Requisitioning**
[][][]  
[][cost 0]    
Play only when you control this location. Choose a **hostile** **station** and remove all resources from it. Gain that many resources. -- I assume this can be rephrased to be shorter

**Body Double**  
[][][]  
[][cost 0]  
Play only when a unique Crew you controlled was killed this turn. Remove a Crew that was killed this turn from your dead pile and place it in your hand.

**Hostile Takeover**  
[][][]  
[][cost 1]  
Play only when you control this location. Choose a station. You control this station until you lose control of this location.

##UPGRADES
**H2-G2 Quad Laser Emplacements**  
[][][]  
[power][cost 2][hull 2]   
When your turn begins, deal 1 damage to 2 different targets.    
Activate: Deal 1 damage.  
Activate, Burn: Deal PWR damage.  