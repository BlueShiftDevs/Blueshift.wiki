## Mechanics Changes
Upgrades are primarily played face down unless they are being used immediately. When a face down upgrade is going to be used, the user must pay the install cost immediately, or else it remains face down. Once a card is flipped face up, it stays face up unless by the effects of another card. The owner of the upgrade wants it to remain face up so they don't have to pay the install cost again. This adds a layer of strategy and bluffing between players, as a ship loaded up with face down upgrades from a player with a heap of resources can be intimidating, but may well be a bluff. This also allows for scanning effects on upgrades or stock capital ships to peak at face down upgrades, meaning upgrades shouldn't be shuffled around. Crew will remain always face up. Upgrades now have a number of ways to be denied:
* Forced OFF (even if they aren't normally OFFable)
* Destroyed / sent to discard
* Returned to owner's hand (can't be played again until build phase or by effects of another card)
* Returned to top of owner's deck (unlikely?)
* Flipped face down again

## New/Updated Keywords and Symbols  
**Friendly**: Targeting filter that selects only entities controlled by the resolving player.  
**Hostile**: Targeting filter that selects only entities controlled by the resolving player's opponent.  
**This**: Self-referential keyword. Refers to the card that owns has the text containing **this**.  
**This location**: Self-referential keyword. Refers to the location that the text containing **this location** occupies.  
**!**: Unique. Only one card by this name may be in play at once. Should this apply to both players or be per player?  
**^**: One per location. Only one card by this name may be in play at this location. Should this apply to both players or be per player?

## Locations
### Asteroids
* Asteroids generally provide high income per exploit with a low number of exploits
* Asteroids generally have low control values
* Asteroids might have Explore effects that allow ships to optionally take damage for some positive effect (contention here)

**Asteroid Base**  
*[Exploit -][Control 2]*  
>Explore -> You may play an installation from your hand or discard, paying all costs.
>
>Installations here gain +2 hull.

## Assets
### Installations
* Installations represent manned, often fortified and/or significantly populated presences on the surface of locations
* Income effects on installations should trigger during Maintenance (I think this feels thematic, and lets them always trigger at least once)
* Installations make heavy use of **^**; this is to ensure that players have to spread out and put them on different locations
* We may want to add this text to all installations: *Play on asteroid or terrestrial locations only.* It makes sense thematically and creates more counter-play.
* Unique (**!**) installations should affect their location and all adjacent
* One per location (**^**) and normal installations should affect only their location
* The *Civilian* subtype will most likely belong to a single faction (Independents or Alliance) and cause 1 VP loss when destroyed; to balance these will typically not provide control
* Also considering a *Seedy* subtype that could belong to Independents, not sure if it needs any mechanics

**^ Guardian Installation**  
*[Cost ][Hull ][Control 2]*  
ASSET: Installation  
>Damage to friendly installations at this location is reduced by 1.  
>
>When a friendly installation at this location is destroyed, including this, deal 2 damage.

**^ Tax Installation A**  
*[Cost ][Hull ]*  
ASSET: Installation - Civilian  
>Maintenance -> If you control this location, gain $2.  

**^ Tax Installation B**   
*[Cost ][Hull ][Control 1]*  
ASSET: Installation 
>Maintenance -> If you control this location, gain $1.  

**^ Tax Installation C**  
*[Cost ][Hull ]*  
ASSET: Installation - Civilian  
>Maintenance -> If you control this location and it is depleted, gain $1 and place 1 VP on this.

**! Propaganda Installation**  
*[Cost ][Hull ][Control 2]*  
ASSET: Installation  
>Maintenance -> If you control this location and all adjacent locations, place 2 VP on a capital ship of your choice.  

**! Repair Installation**  
*[Cost ][Hull ][Control 1]*  
ASSET: Installation  
>Maintenance -> $X: Choose X installations at this location or adjacent locations. Remove all damage from the chosen installations.

**! Control Installation**  
*[Cost ][Hull ][Control 1]*  
ASSET: Installation  
>The control bonus from this applies to all adjacent locations.

### Stations  
* Stations represent a manned orbital presence around a location
* Stations can enhance capital ship actions at their locations
* Stations can also commonly have Activate effects, most of which should have OFF costs  

**Smelter Station**  
*[Cost ][Hull ][Control 1]*  
ASSET: Station  
>Exploit -> OFF: Gain $1 and draw a card.

**Mining Station**  
*[Cost ][Hull ][Control 1]*  
ASSET: Station  
>Activate, OFF: Exploit.

### Satellites  
* Satellites represent unmanned orbital objects around a location
* Satellites normally have passive effects and/or cycle trigger effects
* Satellites accumulate resources that need to be gathered by assets/cap ships
* Their effects don't require control but they have low hull str
* Need to define collect and transfer keywords to keep cards from getting too verbose
* Collect: If you have a capital ship at this location, move collected $ directly to your $ pool
* Transfer: Move transferred $ to a friendly asset at this location that can store $

**Collector Satellite**  
*[Cost 0][Hull ][Control ]*  
ASSET: Satellite  
>Cycle -> Place $2 on this.
>
>Maintenance -> Collect and/or transfer. 

### Cargo Ships
* Cargo ships represent freighters and merchantmen 
* Allow players to create a high-yield but easily disruptable resource pipeline
* Cargo ships can always store $
* They move during Maintenance
* They can be collected from, and possibly transfer $
* Should be cheap and have a lot of mechanics that let them be played out of discard

**Fast Cargo Ship**  
*[Cost 0][Hull 2]*  
ASSET: Ship - Cargo  
>This can store up to $4.
>
>Maintenance -> Move this up to distance 4, then collect and/or transfer.

**Big Cargo Ship**  
*[Cost 0][Hull 4]*  
ASSET: Ship - Cargo  
>This can store up to $10.
>
>Maintenance -> Move this up to distance 1, then collect and/or transfer.
>
>Maintenance -> Move this up to distance 1, then collect and/or transfer.

### Wings
* Wings represent small craft like fighters and bombers
* They use a return to hand mechanic to simulate flying sorties
* Return to hand normally occurs on start of Deployment phase, so they are vulnerable for a whole turn
* They use on-play (deploy) effects
* They do high amounts of damage to narrow targets
* They need locations to return to at the end of the turn

**Interceptor Wing**  
*[Cost ][Hull 2]*  
ASSET: Wing - Fighter  
>Deploy -> Deal 1 damage, or 3 damage to a wing.
>
>Deployment -> If there is a capital ship or hangar here, return this to your hand, otherwise discard it.

**Anti-ship Wing**  
*[Cost ][Hull 2]*  
ASSET: Wing - Bomber  
>Deploy -> Deal 3 damage to a ship.
>
>Deployment -> If there is a capital ship or hangar here, return this to your hand, otherwise discard it.

**Bomber Wing**  
*[Cost ][Hull 3]*  
ASSET: Wing - Bomber  
>Deploy -> Deal 2 damage to a capital ship or installation.
>
>Deployment -> If there is a capital ship or hangar here, return this to your hand, otherwise discard it.

### Military Ships
* These come in several classes, and move with capital ships
* Some can attack on arrival (corvette)
* Some attack when friendly capital ships attack (frigate)
* Some can act as hangars for wings
* Need a way to break up attacks from activate

**Frigate Ship**  
*[Cost ][Hull 5]*  
ASSET: Ship - Frigate  
>When a friendly ship maneuvers from here, you may move this to the destination.
>
>Attack -> OFF: Deal 1 damage each to two targets.

**Corvette Ship**  
*[Cost ][Hull 3]*  
ASSET: Ship - Corvette  
>When a friendly ship maneuvers from here, you may move this to the destination, then deal 2 damage.

**Fast Carrier Ship**  
*[Cost ][Hull 6]*  
ASSET: Ship - Frigate  
>When a friendly ship maneuvers from here, you may return one wing here to your hand, then move this to the destination.
>
>Attack -> OFF: Deal 2 damage to a wing.