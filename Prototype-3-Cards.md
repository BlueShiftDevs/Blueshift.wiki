##New/Updated Keywords and Symbols  
**Friendly**: Targeting filter that selects only entities controlled by the resolving player.  
**Hostile**: Targeting filter that selects only entities controlled by the resolving player's opponent.  
**This**: Self-referential keyword. Refers to the card that owns has the text containing **this**.  
**This location**: Self-referential keyword. Refers to the location that the text containing **this location** occupies.  
**!**: Unique. Only one card by this name may be in play at once. Should this apply to both players or be per player?  
**^**: One per location. Only one card by this name may be in play at this location. Should this apply to both players or be per player?

##Locations
###Asteroids
* Asteroids generally provide high income per exploit with a low number of exploits
* Asteroids generally have low control values
* Asteroids might have Explore effects that allow ships to optionally take damage for some positive effect (contention here)

**Asteroid Base**  
*[Exploit -][Control 2]*  
>Explore -> You may play an installation from your hand or discard, paying all costs.
>
>Installations here gain +2 hull.

##Assets
###Installations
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

###Stations  
* Stations represent a manned orbital presence around a location
* Stations can enhance capital ship actions at their locations
* Stations can also commonly have Activate effects

**Smelter Station**  
*[Cost ][Hull ][Control 1]*  
ASSET: Station  
>Exploit -> OFF: Gain $1 and draw a card.

**Mining Station**  
*[Cost ][Hull ][Control 1]*  
ASSET: Station  
>Activate, OFF: Exploit.

