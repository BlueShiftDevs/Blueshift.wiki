###Economy
'Economy' describes the various methods through which the player can acquire the revenue he needs to win the game. There are different revenue types that have varying degrees of importance to each strategy:

* Card Draw: Card draw is useful to most if not all strategies. More cards means more options and in most cases allows a player to establish a dominating board state faster.
* Resource Gain: Resources are needed to play most cards, and frequently needed to pay for card effects. Some decks may run resource-light, while some may need massive amounts of resources to remain effective.
* Energy Gain: Energy is needed to use most abilities on capital ships, including firing weapons and powering shields. Some decks may hardly use energy at all, while some may only need energy on one or two capital ships, and few may even needs lots of energy across all three capital ships.
* Action Acceleration: Effects that provide extra actions on top of those already provided by strategy cards can have wildly varying value based on both players' board states, and whether the extra actions are actually useful. They are, however, rarely useless, and can in the right circumstances be so powerful that they are game-deciding.

###Economy Models
'Economy models' are the raw mechanics through which the above revenue types are accrued. These models do not have to be distinct, but clear, discrete examples of each are given. Many of the models typically associate a cost and/or limitation with its gain; this is both for mechanical balance as well as thematic association.

####Exploitation
The first and most easily available economy model is accessed by using the Exploit action on a location with remaining exploits. This is an abstraction of quick, dirty, and potentially dangerous harvesting of the most easily accessible resources at a location. Thematic examples include surface mineral deposits, asteroid strip-mining, and storm-skimming. The major limitation of the exploitation model is that it is limited to the number of exploits remaining on a location; once all tokens are gone the location is considered depleted and can no longer be exploited.

#####Base Examples
**Generic Asteroid**  
*[Location: Asteroid]*  
*[Exploit 3][Control 1][Small]*  
>Exploit: Gain $2.  

#####Variation - Exploit Triggers

In this example, there are two triggered effects that can be paid when this location is exploited. This mechanic is common to asteroid locations, and allows a player to invest resources of one type to get resources of another, improving the efficiency of a single exploit action for an increased cost.

**Uranium Asteroid**  
*[Location: Asteroid]*  
*[Exploit 3][Control 2][Small]*  
>Exploit: Gain $3.  
>Exploit -> $1: Gain %2.  
>Exploit -> $1: Gain %1.

#####Variation - Cycle and Explore Triggers

In this example, players who control this location benefit from its cycle effect. This mechanic is common to terrestrial planet locations, and provides action-free 'drip' economy to players who invest in establishing and maintaining control at these locations.

In addition, the first player to explore this location has the one-time opportunity to resolve an additional effect.

####**Garden Planet**  
*[Location: Terrestrial Planet]*  
*[Exploit 4][Control 3][Medium]*  
>Explore -> Discard a crew on the exploring ship: Place one VP on the exploring ship.  
>Exploit: Gain $1 or %1, then draw one card.  
>Cycle -> If you control this, gain $1 for each installation you control here.

####Taxation

The taxation model requires players to establish a presence on a location via control or some other persistent mechanic and up-front resource investment. Once accomplished, taxation model cards typically provide their gains once a cycle. If the state of the persistent mechanic changes (ie: control of the location is lost), taxation income typically ceases to function.

#####Base Examples

**Type-4 Civilian Habitation**  
*[ASSET: Installation]*   
*[A M][Burn 1][Max 3][Cost 1]*  
*[Hull 4][Control 1]*  
>Terrestrial only.  
>Cycle -> If you control this location, gain $1.

####Trade

The trade model utilizes two pieces: location-locked assets that generate and store resources, and movable 'cargo' assets that transport and deliver resources. The generator assets function without the cargo assets, but capital ships must move to the asset's location to collect its resources. Cargo assets allow resources to be collected remotely, albeit with a delay and with vulnerability in transit. There is also a 'sweet spot' that players should attempt to hit with the generator assets; they produce each cycle but it typically costs an Activate to unload their resources. The trade model tends to be the highest-yield long-term economy model.

#####Base Examples

**Helium-3 Refinery**  
*[ASSET: Station]*  
*[A E][Burn 1]*  
*[Cost 1][Hull 4]*  
>Gas giant only. Cargo 10.  
>Activate, OFF: Unload.  
>Cycle -> Store %3.

**Warbler-class Freighter**  
*[ASSET: Ship - Trader]*
*[A, M][Burn 1]*  
*[Cost 0][Hull 2]*  
>Cycle -> Move this up to distance 3. Unload.

####Discoveries
The discovery model cards are played to a location, and are effectively a separate pool of exploit opportunities added to the location. Examples include underground caches of valuable minerals, pockets of rare gasses, or temporary electrical storms. These take Exploit actions to relieve of their resources, and can be coupled with Exploit triggers on their hosting location. This makes them action expensive, but otherwise very efficient. Again, they have the limitation imposed by the exploitation model; once depleted, they cannot be exploited. They are also vulnerable to use by other players, since they are controlled by whichever player controls the hosting location.

#####Base Examples

**Irradiated Mountain Cores**  
*[ASSET: Discovery]*
*[E M][Burn 1]*  
*[Cost 0]*  
>Has 4 exploits. Terrestrial only.   
>The player controlling this location controls this.  
>Exploit: Gain %2 and $2.

####Events
The event model allows players to gain burst economy from hand. These cards typically have a very high gain for their cost, but only resolve once to offset the gain. A deck that relies solely on event economy will be powerful as long as they can draw cards and fulfill their play costs, but will fall behind and struggle to recover later into the game. Event economy should typically supplement other econ options.

#####Base Examples

####**Dividends**  
*[E $10][Burn 3]*  
*[EVENT: Commercial]*  
>Gain $15.

####**Scheming**  
*[E $0][Burn 1]*  
*[EVENT: Plot]*  
>Draw 3 cards.  
>Your opponent may draw up to three cards; gain $1 for each card your opponent drew.