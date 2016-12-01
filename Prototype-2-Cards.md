##New Text Block Templates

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

##Fleets

**Control Fleet**  
*[Strategy 5][Fleet 45]*
> End of turn -> If you control the most locations, Control Fleet gains 1 VP.
>
> The first time you play an Event each turn, gain $1.

##Capital Ships

**Control Ship**  
*[Hull 12][Control 2]*  
> If you control this location, your opponent may not exploit it.
>
> Activate: If you control this location, play an Asset from your hand, reducing the cost by your control value.
>
> Activate, $1: Deal 1 damage.  

**Scout Ship**  
*[Hull 8][Control 1]*  
> Maneuver -> $2: Increase your distance by 1.  
> 
> Explore -> Gain $2.
>
> Activate, $1: Use only if you maneuvered here this turn. Deal 2 damage.

**Mining Ship**  
*[Hull 10][Control 1]*  
> Start of Turn -> BRN: If BRN card has an exploit icon, exploit.
> 
> Exploit -> Place two tokens on Mining Ship.
>
> Activate, token: Deal 1 damage or gain $1.

##Assets

**Damage Asset**  

**Repair Asset**  

**Control Asset**

**Tax Asset**

##Crew

##Events

##Upgrades

**Exploration Upgrade**  
*[Cost 1]*
> Explore -> Gain $2.  
>
> When all locations have been explored, Exploration Upgrade gains 1 control. 

**Weapon Upgrade A**  
*[Cost][Hull]*
>Activate -> 1 token: Deal 1 damage.
>
>End of Turn -> $4: Put 4 tokens on Weapon Upgrade A.

**Weapon Upgrade B**  
*[Cost][Hull]*  
>Activate -> $3, EXT: Deal 2 damage.

**Weapon Upgrade C**  
*[Cost][Hull]*  
>Activate, BRN, EXT: Deal BRN damage. 
