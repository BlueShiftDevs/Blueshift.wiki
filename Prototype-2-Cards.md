## Rules
[New Timing Structure](#new-timing-structure)  
[New Text Block Templates](#new-text-block-templates)  
[Abbreviations](#abbreviations)

## Cards
[Locations](#locations)  
[Strategies](#strategies)  
[Fleets](#fleets)  
[Capital Ships](#capital-ships)  
[Assets](#assets)  
[Crew](#crew)  
[Events](#events)  
[Upgrades](#upgrades)  

## Decklists
[Control Deck](#control-deck)  
[Mining Deck](#mining-deck)

***

## New Timing Structure
### Cycle

>#### Cycle Begins
>1. Players discard all action tokens and draw 2 + number of discarded tokens. 
>2. Cycle effects resolve according to previous initiative order?

>#### Strategy Phase
>1. Players choose strategy cards secretly
>2. Players reveal strategy cards
>3. Players burn for initiative
>4. Reveal effects resolve
>5. First turn only: players lay out locations

>#### Action Phase
>1. Players take action tokens
>2. Starting with first player, players alternate taking actions until both pass

>#### Deployment Phase
>1. Starting with first player, players alternate deploying cards until both pass

>#### Maintenance Phase
>1. All offline cards are brought online
>2. Both players discard down to their maximum hand sizes
>3. Both players discard their active strategies. If there are three discarded strategies, reset the strategy decks.

## New Text Block Templates

**Constant Effect**  
*[Effect]*  
*A.*  
A applies constantly.

**Triggered Effect**  
*[Trigger] -> [Effect]*  
*When A, B.*  
When A occurs, resolve B.

**Paid Effect**  
*[Cost]: [Effect]*  
*A: B*  
Player may pay A to resolve B.  A always includes Activate or Exploit.

**Triggered Paid Effect**  
*[Trigger] -> [Cost]: [Effect]*  
*When A, B: C*  
When A occurs, player may pay B to resolve C.

Forms of [Effect]:  
* *[Effect]*: Resolve the effect text
* *(Condition) [Effect]*: If the condition is true, resolve the effect text
* *(Condition) \[Effect-A\] \(Else\) [Effect-B]*: If the condition is true, resolve the effect A text, otherwise resolve the effect B text
* *(Choose X): {Effect-List}*: Resolve X effects from the list, in the order of your choice. You may not pick the same effect more than once.

## Abbreviations
* $: Resource(s)
* BRN: Burn a card, or reference a burned card's value
* OFF: Take a card offline, turning it sideways. If a card is offline, it cannot pay OFF costs.
* TKN: Token(s)
* VP: Victory point(s)
* DMG: Damage point(s)

## Locations  

#### **Asteroid A**  
*[Exploit 3][Control 1]*  
>Explore -> The exploring ship may take 1 DMG. If it does, gain $2.
>
>Exploit: Gain $3.

#### **Asteroid B**  
*[Exploit 3][Control 1]*  
>Explore -> The exploring ship may take 1 DMG. If it does, draw a card.
>
>Exploit: Gain $2 and remove 1 DMG from a card you control at this location.

#### **Asteroid C**  
*[Exploit 2][Control 1]*  
>Arrive -> Arriving ship takes 1 DMG.
>
>Exploit: Gain $4.

#### **Planet A**  
*[Exploit 5][Control 3]*  
>Exploit: Gain $1 and draw 1 card.  
>
>Cycle -> If you control this location and it is depleted, place 1 VP on your fleet.  

#### **Planet B**  
*[Exploit 4][Control 2]*  
>Exploit: Gain $2.  
>
>Cycle -> If you control this location, gain $1.

#### **Planet C**  
*[Exploit 4][Control 2]*  
>Explore -> Draw 1 card, or return a card from your discard to your hand.
>
>Exploit: Gain $2. If you control this location, you may choose not to remove an exploit counter.

#### **Gas Giant A**  
*[Exploit 5][Control 1]*  
>Exploit, $2: Gain $5. If you have less than 3 control here, the exploiting ship takes 1 DMG.
>
>Deplete -> Draw three cards.

#### **Gas Giant B**  
*[Exploit 5][Control 1]*  
>Exploit, $3: Gain $5. Draw a card.  
>
>Deplete -> Gain $4.

#### **Gas Giant C**  
*[Exploit 5][Control 2]*  
>Depart -> Departing ship takes 2 DMG.
>
>Exploit, $4: Gain $5. Draw two cards and discard a card.

#### **Anomaly A**  
*[Exploit 1][Control 4]*  
>You may only exploit this location if you control it.  
>
>Assets may not be played here.
>
>Exploit: Place 3 VP on the ship that exploited. Draw two cards.

#### **Anomaly B**  
*[Exploit 1][Control -]*  
>Anomaly B can only be exploited by capital ships that started the cycle here.  
>
>Cycle -> All targets take 4 DMG. Each player with a capital ship here places 1 VP on their fleet and draws a card.
>
>Exploit: Place 2 VP on the ship that exploited. Draw two cards.

#### **Anomaly C**  
*[Exploit 3][Control 1]*  
>While you control this and it is not depleted, your hand size is increased by 3.
>
>Activate: Draw two cards and discard a card.  
>
>Exploit: Place 1 VP on your fleet.

## Strategies

#### **Recruit Strategy**  
*[A, E, M][Cards 2][BRN 2]*  
>Reveal -> Search your fleet deck for a Crew card and place it in your hand.

#### **Assault Strategy**  
*[A, A, A, M][Cards 1][BRN 2]*  
>Whenever you destroy an Asset controlled by your opponent, gain $2.

#### **Deplete Strategy**  
*[A, E, E, M][Cards 1][BRN]*  
>Whenever you deplete a location this cycle, draw 2 cards.

#### **Refit Strategy**  
*[A, M, M][Cards 2][BRN 1]*  
>Reveal -> Play up to two Upgrades from your hand and/or discard, paying all costs.

#### **Repair Strategy**  
*[A, E, E][Cards 2][BRN 1]*  
>Reveal -> BRN, BRN: Remove BRN DMG shared among any capital ships you control.

#### **Maneuver Strategy**  
*[A, E][Cards 1][BRN 3]*  
>Reveal ->  You may maneuver each capital ship you control that is not in hyperspace to an explored location.  

#### **War Room Strategy**  
*[A, E, M]*  
>Reveal -> Draw 3 cards.
>
>You gain initiative next turn.

**NOTE: MOVE THIS INTO PROTOTYPE 3 PROBABLY**  
#### **Trade Summit Strategy**  
*[E, M, M][Cards 2][BRN 2]*  
>Reveal -> Shuffle any number of cargo and  assets from your discard into your deck.

#### **Commercialization Strategy**  
*[A, A, E, E][Cards 1][BRN 1]*  
>Reveal -> Gain $3 or $1 for each asset you control with any amount of $ on it.

## Fleets

#### **Control Fleet**  
*[Strategy 3/6][Fleet 45]*
>Cycle -> If you control the most locations, place 1 VP on this.
>
>Reduce the cost of the first asset you deploy each cycle by $1.

#### **Exploration Fleet**  
*[Strategy 3/6][Fleet 45]*
>Explore -> OFF: Gain $2.
>
>Cycle -> If all locations are explored, place 2 VP on this.
>
>When a capital ship would take DMG from a location, $X: Prevent X DMG.

#### **Colonization Fleet**  
*[Strategy 3/6][Fleet 45]*
>Explore -> OFF: Draw 2 cards.
>
>When this is OFF, reduce the cost of all **installations** by $2.
>
>Cycle -> Place 1 VP on an **installation** you control without any VP.

#### **Deplete Fleet**  
*[Strategy 3/6][Fleet 45]*
>Deplete -> OFF: Place 2 VP.
>
>Exploit -> BRN, OFF: Gain BRN $.  

## Capital Ships

#### **Control Ship**  
*[Hull 12][Control 2]*  
>If you control this location, your opponent may not exploit it.
>
>Activate: If you control this location, play an Asset from your hand, reducing the cost by your control value.
>
>Activate, $1: Deal 1 DMG.  

#### **Scout Ship**  
*[Hull 8][Control 1]*  
>Explore -> Gain $1.  
>
>Maneuver -> $2: Increase your distance by 1.  
> 
>Maneuver -> Remove all TKN from this and place 1 TKN on this.
>
>Activate, TKN: Deal 2 DMG.

#### **Guardian Ship** 
*[Hull 10][Control 1]*  
>When a friendly Asset at this location takes DMG, you may prevent that DMG and have this take the DMG instead.

#### **Mining Ship**  
*[Hull 10][Control 1]*  
>Cycle -> BRN: If BRN card has an exploit icon, exploit.
> 
>Exploit -> Place 1 TKN on Mining Ship.
>
>Activate, TKN: Deal 1 DMG and gain $1.  

#### **Construction Ship**  
*[Hull 14][Control 2]*  
>Your hand size is increased by 2.
>
>When you deploy an asset here, place 1 TKN on this. 
>
>Activate, X TKN: Deploy an asset. X is the cost of the asset.

#### **Repair Ship**  
*[Hull 8][Control 1]*  
>Cycle -> Remove 1 damage from up to two cards you control here or place 1 TKN on this.
>
>Activate, BRN, TKN: Remove BRN damage from a card you control here. 
>
>Activate, TKN: Deal 1 DMG, or 2 DMG if the target has no DMG.

## Assets

#### **Damage Asset**  
*[A E][Burn 2][Max 2]*  
*[Cost 3][Hull 3][Control 1]*  
>Arrival -> $1: Deal 1 DMG to arriving ship.  
>
>Cycle -> Deal 1 DMG.

#### **Attack Asset**  
*[A M][Burn 2][Max 2]*  
*[Cost 4][Hull 5][Control 1]*  
>Activate, $2, BRN: Deal BRN DMG. 

#### **Repair Asset**  
*[E M][Burn 1][Max 2]*  
*[Cost 2][Hull 5]*  
>Activate, BRN: Remove BRN DMG from a card you control at this location.

#### **! Control Asset**  
*[A E M][Burn 3][Max 1]*  
*[Cost 3][Hull 6][Control 2]*  
>Asteroid or Terrestrial only.
>
>Cycle -> Remove 2 DMG from Control Asset.

#### **^ Tax Asset A**  
*[A M][Burn 1][Max 3]*  
*[Cost 1][Hull 4][Control 1]*  
>Asteroid or Terrestrial only.
>
>Cycle -> If you control this location, gain $1.

#### **^ Tax Asset B**  
*[A E][Burn 2][Max 3]*  
*[Cost 1][Hull 4][Control 1]*  
>Asteroid or Terrestrial only.
>
>Cycle -> If you control this location and it is not depleted, gain $2.

#### **^ Exploit Asset A**  
*[E M][Burn 2][Max 2]*  
*[Cost 1][Hull 3]*  
>Giant only.  
>
>Exploit -> Place 1 TKN on this.  
>
>When this has 2 TKN on it, it is worth 1 VP.

#### **Exploit Asset B**  
*[A, E][Burn 1][Max 2]*  
*[Cost 2][Hull 4]*  
>Cargo 10.  
>
>Activate, OFF, $2: Exploit, store $5 or draw two cards.

#### **Exploit/Control Asset**  
*[A, E][Burn 1][Max 2]*  
*[Cost 2][Hull 4][Control 1]*  
>Cargo 8.
>
>Activate, OFF: Exploit if you control this location.  
>Cycle -> Store $2. Unload.

#### **Cargo Asset A**  
*[A, M][Burn 1][Max 2]*  
*[Cost 1][Hull 2]*  
>Cargo 3. 
>  
>Cycle -> Move this up to distance 3. Unload.

#### **Cargo Asset B**  
*[A, M][Burn 1][Max 2]*  
*[Cost 2][Hull 4]*  
>Cargo 5.  
>
>Cycle -> Move this up to distance 2. Unload.

#### **Collector Asset A**  
*[A, E][Burn 2][Max 2]*  
*[Cost 0][Hull 3]*  
>Cargo 6. 
>
>Cycle -> Store $1. If this location is a Giant, store $1. Unload.

#### **Collector Asset B**  
*[E, M][Burn 1][Max 2]*  
*[Cost 1][Hull 3]*  
>Cargo 4, or Cargo 8 if this location is an Asteroid.
>
>Cycle -> $2: Store $4. Unload.

#### **!Trade Asset**  
*[A, E, M][Burn 2][Max 1]*  
*[Cost 3][Hull 6][Control 1]*  
>Cargo 10.
>
>Cycle -> Play a cargo asset from discard. Unload.

## Crew

#### **! Victory Crew**  
*[A E M][Burn 2][Max 1]*  
*[Cost 3][Control 1]*
>Merit 3.
>  
>Cycle -> If you control this location and it is not depleted, Victory Crew earns 1 VP.

#### **! Gunner Crew**  
*[A M][Burn 2][Max 1]*  
*[Cost 4]*  
>When you would deal DMG to a capital ship, OFF: Destroy one (weapon) upgrade.

#### **Engineering Crew**  
*[E][Burn 1][Max 2]*  
*[Cost 2]*  
>Cycle -> $1: Remove 1 DMG from this ship.

#### **!Merchant Crew**  
*[E, M][Burn 2][Max 1]*  
*[Cost 2]*  
>When you play an event, reduce the cost by $1.

#### **!Science Crew**  
*[A][Burn 2]*  
*[Cost 3]*  
>X -> If this location is terrestrial, you may choose not to remove an exploit counter.

#### **Mining Crew**  
*[A, M][Burn 2]*  
*[Cost 2]*  
>X -> Off: Draw 1 card.

## Events

#### **Maneuver Event A**  
*[A E][Burn 3][Max 2]*  
*[Cost 3]*  
>When you maneuver, you may play this.  
>
>Increase your maneuver distance by 1. You may ignore any triggered effects you choose.

#### **Maneuver Event B**  
*[A E][Burn 3][Max 2]*  
*[Cost 3]*  
>When you maneuver, you may play this.  
>
>Move to an unexplored location. If it is an asteroid, exploit.

#### **Attack Event**  
*[E M][Burn 1][Max 2]*  
*[Cost 2]*  
>When you deal any amount of DMG, you may play this.  
>
>Your opponent discards two random cards.

#### **Exploit Event**  
*[A E][Burn 1][Max 2]*  
*[Cost 2]*  
>When you exploit, you may play this.
>
>Draw a card for each $ you gain.

#### **Deplete Event**  
*[E M][Burn 2][Max 2]*  
*[Cost 0]* 
>When your opponent depletes a location, you may play this.
>
>Gain $7 and remove 1 VP from your fleet.

#### **Burn Event**  
*[A M][Burn 3][Max 2]*  
*[Cost 0]*  
>When you burn, you may play this.
>
>Place the card you burned into your hand after resolving the effect that burned it.

#### **Victory Event**  
*[A E M][Burn 3][Max 2]*  
*[Cost 3]*  
>When you destroy an Asset your opponent controls, you may play this.
> 
>Gain 1 VP and draw a card.

#### **Defense Event**  
*[M][Burn 1][Max 2]*  
*[Cost 4]*  
>When a capital ship would take DMG, you may play this.
>
>BRN: Prevent up to BRN DMG. You may maneuver the ship to an adjacent explored location.

#### **Repair Event**  
*[A E][Burn 3][Max 2]*  
*[Cost 4]*  
>When the deployment phase begins, you may play this.
>
>BRN, BRN: Remove BRN DMG shared among any cards you control.

#### **Coolant Event**  
*[A][Burn 1][Max 2]*  
*[Cost 0]*  
>After you take an upgrade offline, you may play this.  
>  
>Bring the upgrade online.

#### **Replenish Event**  
*[E M][Burn 2][Max 2]*  
*[Cost 0]*  
>Play this when you deplete an Asteroid or Giant.  
>  
>Add 2 exploit tokens to the depleted location.

#### **Mining Event A**  
*[E M][Burn 2][Max 2]*  
*[Cost 5]*  
>Play this when you exploit an Asteroid. 
>
>Gain $8.  

#### **Mining Event B**  
*[E M][Burn 2][Max 2]*  
*[Cost 2]*  
>Play this when you exploit.
>
>Draw cards equal to the remaining exploit tokens on the location.

#### **Mining Event C**  
*[A M][Burn 2][Max 2]*  
*[Cost 1]*  
>Play this when you exploit a giant.
>
>Exploit.

#### **Prosperity Event A**  
*[A, E, M][Burn 1][Max 2]*  
*[Cost 0]*  
>Play this at the start of the Strategy phase.
>
>If you gained at least $6 from cycle effects, you and your opponent gain 1 VP.

#### **Prosperity Event B**  
*[A, E, M][Burn 1][Max 2]*  
*[Cost 10]*  
>Play this at the start of the Strategy phase.
>
>You gain 1 VP. Your opponent gains $5. 

#### **Construction Event**  
*[A][Burn 1][Max 2]*  
*[Cost 0]*  
>Play when you deploy an asset.
>
>Reduce the cost of the asset by 2. It takes 1 DMG.

## Upgrades

#### **Exploration Upgrade**  
*[M][Burn 2][Max 2]*  
*[Cost 1]*
> Explore -> Gain $1.  
>
> When all locations have been explored, Exploration Upgrade has 1 Control. 

#### **Weapon Upgrade A**  
*[A E][Burn 3][Max 2]*  
*[Cost 2][Hull 3]*
>Attack -> TKN: Deal 1 DMG.
>
>Cycle -> $2: Place 4 TKN on Weapon Upgrade A.

#### **Weapon Upgrade B**  
*[E M][Burn 1][Max 2]*  
*[Cost 1][Hull 2]*  
>Attack -> $3, OFF: Deal 2 DMG.

#### **Weapon Upgrade C**  
*[A M][Burn 3][Max 2]*  
*[Cost 2][Hull 4]*  
>Activate, BRN, OFF: Deal BRN DMG. 

#### **Weapon Upgrade D**  
*[E M][Burn 2][Max 2]*  
*[Cost 2][Hull 3]*  
>Activate, $1, OFF: Deal 3 DMG to an asset. 

#### **Shield Upgrade A**  
*[A, M][Burn 1][Max 2]*  
*[Cost 3]*  
>Prevent up to 3 DMG, OFF.
>
>You must pay $3 as an additional cost to ON this.

#### **Shield Upgrade B**   
*[A, M][Burn 3][Max 2]*  
*[Cost 1]*  
>Prevent 1 DMG if you pay $3.

#### **Shield Upgrade C**  
*[A][Burn 2][Max 2]*  
*[Cost 3]*  
>Prevent 2 DMG if you OFF another upgrade on this ship.

#### **Exploit Upgrade**  
*[E, M][Burn 1][Max 2]*  
*[Cost 2]*  
>Exploit -> Gain $1.

#### **Exploit/Weapon Upgrade**  
*[M][Burn 1][Max 2]*  
*[Cost 2]*  
>Activate, OFF -> Exploit, shuffle one card from discard into deck.  
>Activate, $2, OFF, BRN -> Deal BRN DMG.

#### **Tractor Beam Upgrade**  
*[E, M][Burn 3][Max 2]*  
*[Cost 1]*  
>Maneuver -> All assets you control at the destination may unload.

***
## Decklists

#### Control Deck

<table>
<th colspan="3">Control Deck</th>
<tr>
<td style="vertical-align:top">
FLEET (1)  
[Control Fleet](# control-fleet)   
</td>
<td colspan="2" style="vertical-align:top">
SHIPS (3)  
[Control Ship](# control-ship)  
[Guardian Ship](# guardian-ship)  
[Scout Ship](# scout-ship)  
</td>
</tr>
<tr>
<td style="vertical-align:top">
STRATEGIES (6)  
[Assault Strategy](# assault-strategy)  
[Maneuver Strategy](# maneuver-strategy)  
[Recruit Strategy](# recruit-strategy)  
[Refit Strategy](# refit-strategy)  
[Repair Strategy](# repair-strategy)  
[War Room Strategy](# war-room-strategy)  
</td>
<td style="vertical-align:top">
ASSETS (9)  
1x [Control Asset](#-control-asset)  
2x [Damage Asset](# damage-asset)  
3x [Tax Asset A](#-tax-asset-a)  
3x [Tax Asset B](#-tax-asset-b)  
</td>
<td style="vertical-align:top">
EVENTS (7)  
2x [Attack Event](# attack-event)  
2x [Coolant Event](# coolant-event)  
1x [Maneuver Event A](# maneuver-event-a)  
2x [Repair Event](# repair-event)  
</td>
</tr>
<tr>
<td style="vertical-align:top">
LOCATIONS (5)  
[Planet A](# planet-a)  
[Planet B](# planet-b)  
[Planet C](# planet-c)  
[Gas Giant A](# gas-giant-a)  
[Anomaly A](# anomaly-a)  
</td>
<td style="vertical-align:top">
CREW (4)  
2x [Engineering Crew](# engineering-crew)  
1x [Science Crew](#-science-crew)  
1x [Victory Crew](#-victory-crew)  
</td>
<td style="vertical-align:top">
UPGRADES (10)  
2x [Exploration Upgrade](# exploration-upgrade)   
2x [Shield Upgrade A](# shield-upgrade-a)  
2x [Weapon Upgrade A](# weapon-upgrade-a)  
2x [Weapon Upgrade B](# weapon-upgrade-b)  
2x [Weapon Upgrade C](# weapon-upgrade-c)  
</td>
</tr>
<table>

#### Mining Deck  

<table>
<th colspan="3">Mining Deck</th>
<tr>
<td style="vertical-align:top">
FLEET (1)  
[Deplete Fleet](# deplete-fleet)   
</td>
<td colspan="2" style="vertical-align:top">
SHIPS (3)  
[Mining Ship](# mining-ship)  
[Construction Ship](# construction-ship)  
[Repair Ship](# repair-ship)  
</td>
</tr>
<tr>
<td style="vertical-align:top">
STRATEGIES (6) --UPDATE--  
[Commercialization Strategy](# commercialization-strategy)  
[Maneuver Strategy](# maneuver-strategy)  
[Recruit Strategy](# recruit-strategy)  
[Repair Strategy](# repair-strategy)  
[Trade Summit Strategy](# trade-summit-strategy)  
[War Room Strategy](# war-room-strategy)  
</td>
<td style="vertical-align:top">
ASSETS (11)  
1x [Exploit Asset A](#-exploit-asset-a)  
2x [Exploit Asset B](# exploit-asset-b)  
2x [Exploit/Control Asset](# exploitcontrol-asset)  
2x [Cargo Asset A](# cargo-asset-a)  
1x [Cargo Asset B](# cargo-asset-b)  
2x [Collector Asset B](# collector-asset-b)  
1x [Trade Asset](#-trade-asset)  
</td>
<td style="vertical-align:top">
EVENTS (8)  
2x [Mining Event A](# mining-event-a)  
2x [Mining Event B](# mining-event-b)  
1x [Mining Event C](# mining-event-c)  
1x [Prosperity Event A](# prosperity-event-a)  
1x [Prosperity Event B](# prosperity-event-b)  
1x [Replenish Event](# replenish-event)  
</td>
</tr>
<tr>
<td style="vertical-align:top">
LOCATIONS (5)  
[Asteroid A](# asteroid-a)  
[Asteroid B](# asteroid-b)  
[Asteroid C](# asteroid-c)  
[Gas Giant B](# gas-giant-b)  
[Gas Giant C](# gas-giant-c)  
</td>
<td style="vertical-align:top">
CREW (3)  
1x [Merchant Crew](# merchant-crew)  
2x [Mining Crew](# mining-crew)  
</td>
<td style="vertical-align:top">
UPGRADES (8)  
2x [Exploit Upgrade](# exploit-upgrade)  
2x [Shield Upgrade B](# shield-upgrade-b)  
1x [Shield Upgrade C](# shield-upgrade-c)  
2x [Exploit/Weapon Upgrade](# exploitweapon-upgrade)  
1x [Tractor Beam Upgrade](# tractor-beam-upgrade)  
</td>
</tr>
<table>