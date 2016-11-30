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
**Vanguard of the Youthful Mind**  
[draw 7][reserve 0][infrastructure 4][deck 50]  
*Nascent AI*  
>When your opponent passes, you must use your next action to pass. During maintenance, place all cards you would discard beneath Vanguard of the Youthful Mind. 

*Learned Behavior*  
>You may play cards beneath Vanguard of the Youthful Mind as if they were in your hand.

*Generation Complete*  
>At the start of your turn, if you have ten or more cards under Vanguard of the Youthful Mind, place them in your discard and place 2 VP on Vanguard of the Youthful Mind.

##ASSETS
**[Von Neumann Probe](http://futurism.com/von-neumann-probe/)** 
[][]  
[power][cost 3][hull 1]  
ASSET: Ship - Drone  
Activate: Move Von Neumann Probe to an adjacent, unexplored location and explore it. Search your deck for a copy of Von Neumann Probe and place it on top of your deck. -- Should this be rewritten to use end of turn rules instead? Given you know your top card now, should the power be 1, 2, or 3?  

##CREW
**! FEDAFA**  
CREW: AI  
At the beginning of the turn, choose an **officer** or **AI**. FEDAFA gains the contents of its text box until the end of the turn. All text that would refer to the owner of the text box refers to FEDAFA instead.

**Old War Reconstruction** - Android  
[][][]  
[][]  
https://en.wikipedia.org/wiki/I_Dated_a_Robot (but for General Washington or something.) Generic bonus to combat? Sorry I don't know what crew do yet  
**I need a bit more context for this card. I'll read the link later.**

**! Zeno**  
CREW: AI  
The first time you maneuver each turn, you may place one token on a project.

**! Diogenes**
CREW: AI  
Crew controlled by your opponent at this location have their text boxes blanked.

##EVENTS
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

##UPGRADES
**Solid State Buffer** (Trek reference)  
[][][]  
[][cost 3]    
When a unique crew you control is killed, you may place it on top of your deck instead of on your dead pile.

**[The Cole Protocol](http://65.media.tumblr.com/f452fa7c12fcc4b03c688a0d63cbfc8b/tumblr_inline_nlgpkvmZOn1t8dqwe_1280.png)**  
UPGRADE: Project - Superweapon (Halo reference)  
[][][]
[][cost 3][upgrade cost 1]
When you Exploit, instead of triggering an Exploit effect on a location, you may place 1 token on The Cole Protocol.  
When you Maneuver, remove all tokens from The Cole Protocol.

At the start of the turn, when The Cole Protocol is completed, you may flip it over. If you do, choose a location. Deal 4 damage to all targets at the location, and flip it over.

Activate, 4 tokens: Complete The Cole Protocol and place 3 VP on it.

**Quantum Observation**  
UPGRADE: Project  
[][][]  
[][]  
When you take an action, if it is the same action as your opponent's previous action, place 1 token on Quantum Observation.  

At the start of the turn, when Quantum Observation is completed, you may look at your opponent's hand.

Activate, 8 tokens: Complete Quantum Observation, and place 2 VP on it.