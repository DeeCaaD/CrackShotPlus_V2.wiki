# Modules #
* [Shoot](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#shoot)
* [Scope](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#scope)
* [Damage](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#damage)
* [Hit Block](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#hit-block)
* [Reload](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#reload)
* [Held](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#held)
* [Explode](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#explode)
* [Kill](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#kill)
* [Skin](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#skin)
* [Attachment](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#attachment)
* [Variables](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#variables)

# *Getting started* #

#### Strings and lists ####

If node is asking string or list it is always necessary to put it into brackets.  
For example node is asking this ```Message_To_Shooter: <String>``` so you put it like ```Message_To_Shooter: "My message to shooter"``` not like this ```Message_To_Shooter: My message to shooter```.

#### Double ####

If node is asking double it is always necessary to put it's value like some of these examples ```0.05```, ```1.695```, ```1.0``` and so on...

#### Integer ####

If node is asking integer it is always necessary to put it's value like some of these examples ```7```, ```1```, ```51``` and so on...

#### Boolean ####

If node is asking boolean it is always necessary to put it's value to ```true``` or ```false```.

# *Shoot* #
```
    Shoot:
        Invisible_Projectiles: <Boolean>
        Disabled_Regions: <String>,<String>,<etc.>
        Delayed_Shoot_Skin: <String>-<Integer>,<etc.>
        Custom_Prepare_Shoot_Sound: <String>-<Double>-<Double>,<etc.>
        Custom_Pre_Shoot_Sound: <String>-<Double>-<Double>,<etc.>
        Custom_Shoot_Sound: <String>-<Double>-<Double>,<etc.>
        Trails:
            GUI:
                Use_GUI_To_Select_Trails: <Boolean>
                Default_Trail: <String>
                GUI_Name: <String>
            Trail: <String>,<etc.>
        Projectile_Control:
            Velocity_Update_Interval: <Integer>
            Control_Access_After: <Integer>
            Lose_Control_Distance: <Integer>
            Lose_Control_Time: <Integer>
            Lost_Control_Message: <String>
        Homing_Projectiles:
            Radius_To_Nearest_Entity: <Integer>
            Crosshair_To_Lock: <Boolean>
            Message_To_Shooter: <String>
            Message_To_Victim: <String>
            Lose_Control_Time: <Integer>
            Lost_Control_Message: <String>
        Bouncing_Projectiles:
            Decrese_Velocity_Per_Bounce: <Double>
            Minium_Velocity: <Double>
            Bounce_Amount: <Integer>
        Increasing_Fire_Rate:
            Starting_Rate: <Integer>
            Add_Rate_Per_Shot: <Integer>
            Minium_Rate_For_Shot: <Integer>
            Maxium_Rate_For_Shot: <Integer>
            Decrease_Back_to_Starting_Rate:
                Minium_Milliseconds: <Integer>
                Maxium_Milliseconds: <Integer>
        Custom_Bullet_Spread:
            Maxium_Y_Spread_Lower: <Double>
            Maxium_Y_Spread_Higher: <Double>
            Minium_Starting_Y_Spread: <Double>
            Maxium_Starting_Y_Spread: <Double>
            Decrease_Spread_Back_to_Normal:
                Minium_Milliseconds: <Integer>
                Maxium_Milliseconds: <Integer>
            While_Zooming:
                ZX_Spread: <Double>
                Increase_Y_Spread_Per_Shot: <Double>
            While_Sneaking:
                ZX_Spread: <Double>
                Increase_Y_Spread_Per_Shot: <Double>
            While_Standing_Or_Walking:
                ZX_Spread: <Double>
                Increase_Y_Spread_Per_Shot: <Double>
            While_Sprinting:
                ZX_Spread: <Double>
                Increase_Y_Spread_Per_Shot: <Double>
            While_Not_Touching_Ground:
                ZX_Spread: <Double>
                Increase_Y_Spread_Per_Shot: <Double>
        Bullet_Drop:
            Maxium_Distance_To_Targeted_Block: <Integer>
            Drop_Bullet_Above_Amount: <Integer>
        Delay_Bar:
            Left_Color: <String>
            Right_Color: <String>
            Symbol: <String>
            Symbol_Amount: <Integer>
            Action_Bar: <String>
            Title: <String>
            Subtitle: <String>
            End_Action_Bar: <String>
            End_Title: <String>
            End_Subtitle: <String>
```

#### Invisible_Projectiles ####

If ```true``` shot projectiles will be hidden.  
Note: Only works for projectiles such as ```arrow```, ```snowball```, ```egg```.  

#### Disabled_Regions ####

Determines in which regions weapon can't shoot.  
Note: WorldGuard regions  

#### Delayed_Shoot_Skin ####

Makes delayed skins changing after shot.  
Example weapon's name is ```AK-47``` and it has ```Blue``` skin. ```Delayed_Shoot_Skin``` value is ```First-10,Second-20,Third-30```.  

Then inside skins folder its like this:  

```
AK-47_Blue_Shoot:
    Durability:
        First: 6
        Second: 7
        Third: 8 <- That 8 is durability after 30 ticks
```

Note: I recommend to put last one normal skin's durability.  

#### Custom_Prepare_Shoot_Sound ####

Plays custom sound at player's location.  
Note: ```<Sound>,<Volume>,<Pitch>```  

#### Custom_Pre_Shoot_Sound ####

Plays custom sound at player's location.  
Note: ```<Sound>,<Volume>,<Pitch>```  

#### Custom_Shoot_Sound ####

Plays custom sound at player's location.  
Note: ```<Sound>,<Volume>,<Pitch>```  

### Trails ###

 * Use_GUI_To_Select_Trails
  * If ```true``` trail will be ```Default_Trail``` if not changed.  
  * Note: Using this node players can change weapon's trail using GUI.

 * Default_Trail
  * Determines weapon's default trail.  
  * Note: Trail names are chosen inside trails folder.

 * GUI_Name
  * Determines trail GUI's name.  
  * Note: Don't never use same GUI name in any node expect in same.  
  * **TIP;** You can change GUI names without making actual seeable change by changing this ```GUI_Name: "&c- &7Trail &c-"``` to ```GUI_Name: "&c&c- &7Trail &c-"```

 * Trail
  * Determines weapon's trail(s).  
  * Note: If you want to use multiple trails put ```,``` between them. For example ```Trail: "Trail1,Trail2,Trail3"```  
  * Note: If ```Use_GUI_To_Select_Trails``` is ```true``` then trails listed in this node will be added into GUI to choosing.

#### Trails Folder ####

```
ProjectileTrail:
    Trail: <String>
    Trail_Color: <Integer>-<Integer>-<Integer>
    Trail_Settings:
        Speed: <Double>
        Particle_Count: <Integer>
    Item:
        Item_Type: <Integer>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

This were an example of things which weapon which is using projectiles can have for trails.  
Only ```Trail``` is necessary for projectile trail to work others are just extra.  
Item is only used and necessary if you are using Trail GUI.

Examples:

```
PiercedSmoke:
    Trail: "LARGE_SMOKE"
    Trail_Settings:
        Speed: 0.15
        Particle_Count: 3
```

```
Rainbow:
    Trail: "COLOURED_DUST"
    Trail_Color: "300-500-400"
```

```
Flame:
    Trail: "FLAME"
```

```
EnergyTrail:
    Trail: <String>
    Trail_Radius: <Integer>
    Trail_Go_Through: <String>
    Space_Between_Trails: <Double>
    Trail_Color: <Integer>-<Integer>-<Integer>
    Trail_Settings:
        Speed: <Double>
        Particle_Count: <Integer>
    Item:
        Item_Type: <Integer>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

This were an example of things which weapon which is using energy can have for trails.  
Only ```Trail``` and ```Trail_Radius``` is necessary for energy trail to work others are just extra.  
Item is only used and necessary if you are using Trail GUI.  
```Trail_Go_Through``` can be ```all```, ```none```, ```entities``` or ```walls```.  
 * ```all``` means trails can go thru entities and walls  
 * ```none``` means trails can't go thru entities or walls  
 * ```entities``` means trails can go thru entities, but not walls  
 * ```walls``` means trails can go thru walls, but not entities  

Examples:

```
PiercedMagic:
    Trail: "WITCH_MAGIC"
    Trail_Radius: 29
    Trail_Go_Through: "entities"
    Space_Between_Trails: 1.5
    Trail_Settings:
        Speed: 0.1
        Particle_Count: 3

```

```
StraightRainbow:
    Trail: "COLOURED_DUST"
    Trail_Radius: 30
    Trail_Go_Through: "entities"
    Space_Between_Trails: 0.5
    Trail_Color: "300-500-400"
```

```
Crit:
    Trail: "CRIT"
    Trail_Radius: 30
```

### Projectile_Control ###

Example taken from ```Projectile_Control``` attachment.
```
Velocity_Update_Interval: 5
Control_Access_After: 30
Lose_Control_Distance: 100
Lose_Control_Time: 140
Lost_Control_Message: "&7You have lost control to projectile!"
```

 * Velocity_Update_Interval  
  * Determines when projectile's velocity should be updated to right direction.

 * Control_Access_After  
  * Determines the time after shot player gets control to projectile.

 * Lose_Control_Distance  
  * Determines how far projectile can travel before player loses control projectile.

 * Lose_Control_Time  
  * Determines time after players loses control to projectile.

 * Lost_Control_Message  
  * Message player gets when he loses control to projectile.

### Homing_Projectiles ###

Example taken from ```Homing_Projectiles``` attachment.
```
Homing_Projectiles:
    Attachment_Type: "HOMING_PROJECTILES"
    Attachments_Which_Denies: "Projectile_Control,Bouncing_Projectiles"
    Radius_To_Nearest_Entity: 48
    Crosshair_To_Lock: false
    Message_To_Shooter: "&7You launched homing projectile to seek &c#VICTIM#&7!"
    Message_To_Victim: "&7You are being chased by &c#SHOOTER# &7homing projectile!"
    Lose_Control_Time: 100
    Lost_Control_Message: "&7Homing Projectile lost control to its target!"
```

 * Radius_To_Nearest_Entity
  * If victim is further than this radius player's homing projectiles can't try to target victim.
 * Crosshair_To_Lock
  * If ```true``` then only victims in player's crosshair can get locked to homing projectile's target.
 * Message_To_Shooter
  * Determines the message sent for shooter when homing projectiles finds target.
  * Note:
    * ```#SHOOTER#``` is replaced to shooter's name.
    * ```#VICTIM#``` is replaced to victim's name.
 * Message_To_Victim
  * Determines the message sent for victim when homing projectiles lock to him.
  * Note:
    * ```#SHOOTER#``` is replaced to shooter's name.
    * ```#VICTIM#``` is replaced to victim's name.
 * Lose_Control_Time
  * Determines after how many ticks homing projectile will stop chasing victim.
 * Lost_Control_Message
  * Determines the message sent for player when homing projectile stops chasing its target.
  * Note:
    * ```#SHOOTER#``` is replaced to shooter's name.
    * ```#VICTIM#``` is replaced to victim's name.

### Bouncing_Projectiles ###

Example taken from ```Bouncing_Projectiles``` attachment.
```
Decrese_Velocity_Per_Bounce: 0.6
Minium_Velocity: 0.6
Bounce_Amount: 3
```

 * Decrese_Velocity_Per_Bounce
  * Determines how much projectile's speed is decreased per bounce.
  * ```0.6``` is recommended. If this value is higher than ```1.0``` then projectile's speed will be increased.
 * Minium_Velocity
  * Determines minium speed for projectile on bounce to keep bouncing.
  * ```0.6``` is recommended for this also.
 * Bounce_Amount
  * Determines maxium amount of bounces for projectile.

### Increasing_Fire_Rate ###

Example taken from ```Gauss``` weapon.
```
Starting_Rate: 1
Add_Rate_Per_Shot: 1
Minium_Rate_For_Shot: 1
Maxium_Rate_For_Shot: 3
Decrease_Back_to_Starting_Rate:
    Minium_Milliseconds: 700
    Maxium_Milliseconds: 1000
```

 * Starting_Rate
  * Determines starting fire rate
  * Note: Value needs to be between ```1``` and ```16```.
 * Add_Rate_Per_Shot
  * Determines how much fire rate is added per shot.
  * Note: Use negative values to decrease fire rate per shot.
 * Minium_Rate_For_Shot
  * Determines minium fire rate for weapon.
  * Note: Value needs to be between ```1``` and ```16```.
 * Maxium_Rate_For_Shot
  * Determines maxium fire rate for weapon.
  * Note: Value needs to be between ```1``` and ```16```.
 * Decrease_Back_to_Starting_Rate
  * Minium_Milliseconds
    * Determines minium time in milliseconds after weapon's fire rate is decreased back to ```Starting_Rate```.
    * Note: ```1000``` = 1 second.
  * Maxium_Milliseconds
    * Determines maxium time in milliseconds after weapon's fire rate is decreased back to ```Starting_Rate```.
    * Note: ```1000``` = 1 second.

### Custom_Bullet_Spread ###

Example taken from ```AK-47``` weapon.
```
Maxium_Y_Spread_Lower: 0.4
Maxium_Y_Spread_Higher: 0.5
Minium_Starting_Y_Spread: 0.001
Maxium_Starting_Y_Spread: 0.003
Decrease_Spread_Back_to_Normal:
    Minium_Milliseconds: 1200
    Maxium_Milliseconds: 1800
While_Zooming:
    ZX_Spread: 0.02
    Increase_Y_Spread_Per_Shot: 0.004
While_Sneaking:
    ZX_Spread: 0.04
    Increase_Y_Spread_Per_Shot: 0.006
While_Standing_Or_Walking:
    ZX_Spread: 0.06
    Increase_Y_Spread_Per_Shot: 0.008
While_Sprinting:
    ZX_Spread: 0.08
    Increase_Y_Spread_Per_Shot: 0.01
While_Not_Touching_Ground:
    ZX_Spread: 0.1
    Increase_Y_Spread_Per_Shot: 0.012
```

 * Maxium_Y_Spread_Lower
  * Determines maxium amount of Y spread for lower value.
  * Note: This needs to be lower than ```Maxium_Y_Spread_Higher```.
 * Maxium_Y_Spread_Higher
  * Determines maxium amount of Y spread for higher value.
  * Note: This needs to be higher than ```Maxium_Y_Spread_Lower```.
 * Minium_Starting_Y_Spread
  * Determines minium amount for Y starting spread.
 * Maxium_Starting_Y_Spread
  * Determines maxium amount for Y starting spread.
 * Decrease_Spread_Back_to_Normal
  * Minium_Milliseconds
    * Determines minium time in milliseconds after weapon's spread is decreased back to ```Minium_Starting_Y_Spread``` and ```Maxium_Starting_Y_Spread```.
    * Note: ```1000``` = 1 second.
  * Maxium_Milliseconds
    * Determines maxium time in milliseconds after weapon's spread is decreased back to ```Minium_Starting_Y_Spread``` and ```Maxium_Starting_Y_Spread```.
    * Note: ```1000``` = 1 second.
 * ZX_Spread
  * Determines width spread per circumstance.
 * Increase_Y_Spread_Per_Shot
  * Determines height spread increase per circumstance.

### Bullet_Drop ###

 * Maxium_Distance_To_Targeted_Block
  * Determines maxium distance from where block can be taken for bullet to drop.
 * Drop_Bullet_Above_Amount
  * Determines how many blocks above bullet is droppen from chosen block.

### Delay_Bar ###

This works almost exactly like visual reload(take a look into it if you haven't yet), but time is taken from weapon's CrackShot node ```Delay_Between_Shots```.  
Note these in ```Action_Bar```, ```Title``` and ```Subtitle```:  
 * These messages are sent during delay is active.
 * ```#WEAPON#``` is replaced to weapon's name.
 * ```#BAR#``` is replaced to your chosen ```Symbol```, ```Symbol_Amount```, etc.
 * ```#TIME#``` is replaced to time left in delay.  

Note these in ```End_Action_Bar```, ```End_Title``` and ```End_Subtitle```:  
 * These messages are sent when delay has ended.
 * ```#WEAPON#``` is replaced to weapon's name.
 * ```#SLOT#``` is replaced to integer of slot where weapon's delay ended.

# *Scope* #
```
    Scope:
        Pumpkin_On_Zoom: <Boolean>
        Scope_Skin: <Boolean>
        Delayed_Scope_Skin: <String>-<Integer>,<etc.>
        Custom_Scope_Sound: <String>-<Double>-<Double>,<etc.>
        Fog: <Boolean>
        Second_Zoom:
            Amount: <Integer>
            Fog: <Boolean>
            Night_Vision: <Boolean>
```

### Pumpkin_On_Zoom ###

If ```true``` pumpkin will be placed on player's head on zoom.  
Note: Used to make realistic scope using resource pack.

### Scope_Skin ###

If ```true``` weapon's skin will be changed on zoom.  
Note: Durability is taken from skins folder from skin ```(WeaponTitle)_(Skin)_Scope```.  
For example player zooms with weapon named ```Hunting``` which has skin ```Red``` then CSP takes new durability for weapon from skin ```Hunting_Red_Scope```.

#### Delayed_Scope_Skin ####

Makes delayed skins changing after zoom.  
Example weapon's name is ```AK-47``` and it has ```Blue``` skin. ```Delayed_Scope_Skin``` value is ```First-10,Second-20,Third-30```.  

Then inside skins folder its like this:  

```
AK-47_Blue_Scope:
    Durability:
        First: 6
        Second: 7
        Third: 8 <- That 8 is durability after 30 ticks
```

Note: I recommend to put last one normal skin's durability.  

### Custom_Scope_Sound ###

Plays custom sound at player's location.  
Note: ```<Sound>,<Volume>,<Pitch>```  

### Fog ###

Makes fast fog for player on zoom to prevent player from instantly shooting targets far away.  

### Second_Zoom ###

Actication by rezooming while zoom is activated.

 * Amount
  * Determines second zoom amount.
  * Note: This should be higher than in CrackShot configurations.
 * Fog
  * Makes fast fog for player on zoom to prevent player from instantly shooting targets far away.
 * Night_Vision
  * If ```true``` gives player night vision while second zooming

# *Damage* #
```
    Damage:
        Damage_Hologram_Format: <String>
        No_Knockback:
            Affect_Players: <Boolean>
            Affect_Mobs_And_Animals: <Boolean>
        Title_And_Subtitle:
            Shooter:
                Headshot:
                    Title: <String>
                    Subtitle: <String>
                Backstab:
                    Title: <String>
                    Subtitle: <String>
                Critical_Hit:
                    Title: <String>
                    Subtitle: <String>
                Hit:
                    Title: <String>
                    Subtitle: <String>
            Victim:
                Headshot:
                    Title: <String>
                    Subtitle: <String>
                Backstab:
                    Title: <String>
                    Subtitle: <String>
                Critical_Hit:
                    Title: <String>
                    Subtitle: <String>
                Hit:
                    Title: <String>
                    Subtitle: <String>
        Spawn_Firework:
            Shape: <String>
            Color: <Integer>-<Integer>-<Integer>
            Flicker: <Boolean>
        Custom_Sounds:
            Shooter_Location:
                Headshot: <String>-<Double>-<Double>,<etc.>
                Backstab: <String>-<Double>-<Double>,<etc.>
                Critical_Hit: <String>-<Double>-<Double>,<etc.>
                Hit: <String>-<Double>-<Double>,<etc.>
            Victim_Location:
                Headshot: <String>-<Double>-<Double>,<etc.>
                Backstab: <String>-<Double>-<Double>,<etc.>
                Critical_Hit: <String>-<Double>-<Double>,<etc.>
                Hit: <String>-<Double>-<Double>,<etc.>
        Damage_Increase_Based_On_Armor:
            Helmet:
                LEATHER_HELMET: <Double>
                IRON_HELMET: <Double>
                CHAINMAIL_HELMET: <Double>
                GOLD_HELMET: <Double>
                DIAMOND_HELMET: <Double>
            Chestplate:
                LEATHER_CHESTPLATE: <Double>
                IRON_CHESTPLATE: <Double>
                CHAINMAIL_CHESTPLATE: <Double>
                GOLD_CHESTPLATE: <Double>
                DIAMOND_CHESTPLATE: <Double>
            Leggings:
                LEATHER_LEGGINGS: <Double>
                IRON_LEGGINGS: <Double>
                CHAINMAIL_LEGGINGS: <Double>
                GOLD_LEGGINGS: <Double>
                DIAMOND_LEGGINGS: <Double>
            Boots:
                LEATHER_BOOTS: <Double>
                IRON_BOOTS: <Double>
                CHAINMAIL_BOOTS: <Double>
                GOLD_BOOTS: <Double>
                DIAMOND_BOOTS: <Double>
```

### Damage_Hologram_Format ###

Choose format for damage hologram.  
Note: ```#DAMAGE#``` is replaced to damage amount.

### No_Knockback ###

 * Affect_Players
  * If ```true``` then players wont get knocked from this weapon.
 * Affect_Mobs_And_Animals
  * If ```true``` then mobs or animals wont get knocked from this weapon.
  * Note: This node doesn't work perfectly for mobs and animals. It works perfectly only for players.

### Title_And_Subtitle ###

 * Shooter
  * Shows title and/or subtitle for shooter based on circumstance.
  * Note:
    * ```#DAMAGE#``` is replaced to damage amount.
    * ```#SHOOTER#``` is replaced to shooter's name.
    * ```#VICTIM#``` is replaced to victim's name.
 * Victim
  * Shows title and/or subtitle for victim based on circumstance.
  * Note:
    * ```#DAMAGE#``` is replaced to damage amount.
    * ```#SHOOTER#``` is replaced to shooter's name.
    * ```#VICTIM#``` is replaced to victim's name.

### Spawn_Firework ###

Example taken from ```Bazooka``` weapon.
```
Shape: "BALL"
Color: "5-5-5"
Flicker: false
```

 * Shape
  * Determines the shape of firework.
  * Note: Valid shapes are ```BALL```, ```BALL_LARGE```, ```BURST```, ```CREEPER``` and ```STAR```
 * Color
  * Determines firework's color from RGB
  * Note: ```R-G-B```, every value needs to be between ```0``` and ```255```.
  * [You can use this to find right colors](http://www.colorschemer.com/online.html)
 * Flicker
  * If ```true``` then firework's flicker will be enabled.

### Custom_Sounds ###

 * Shooter_Location
  * Plays custom sound based on circumstance at shooter's location.
  * Note: Note: ```<Sound>,<Volume>,<Pitch>```  
 * Victim_Location
  * Plays custom sound based on circumstance at victim's location.
  * Note: Note: ```<Sound>,<Volume>,<Pitch>```  

### Damage_Increase_Based_On_Armor ###

Example taken from ```Gauss``` weapon.
```
Helmet:
    LEATHER_HELMET: 1
    IRON_HELMET: 2
    CHAINMAIL_HELMET: 3
    GOLD_HELMET: 4
    DIAMOND_HELMET: 5
Chestplate:
    LEATHER_CHESTPLATE: 1
    IRON_CHESTPLATE: 2
    CHAINMAIL_CHESTPLATE: 4
    GOLD_CHESTPLATE: 5
    DIAMOND_CHESTPLATE: 7
Leggings:
    LEATHER_LEGGINGS: 1
    IRON_LEGGINGS: 2
    CHAINMAIL_LEGGINGS: 3
    GOLD_LEGGINGS: 4
    DIAMOND_LEGGINGS: 5
Boots:
    LEATHER_BOOTS: 1
    IRON_BOOTS: 2
    CHAINMAIL_BOOTS: 3
    GOLD_BOOTS: 4
    DIAMOND_BOOTS: 5
```

 * Helmet
  * Increases damage based on what helmet victim is wearing.
 * Chestplate
  * Increases damage based on what chestplate victim is wearing.
 * Leggings
  * Increases damage based on what leggings victim is wearing.
 * Boots
  * Increases damage based on what boots victim is wearing.

# *Hit Block* #
```
    Hit_Block:
        Block_Crack_Animation:
            Minium_Crack: <Integer>
            Maxium_Crack: <Integer>
        Block_Transform:
            Transform_To_Block: <Integer>:<Byte>
            Transform_From_Block_To_Block:
            - <Integer>:<Byte> -> <Integer>:<Byte>
            - <etc.>
        Break_Blocks:
            Blacklist: <Boolean>
            Regen_Blocks_After_Milliseconds: <Integer>
            Blocks_List:
            - <Integer>:<Byte>
            - <etc.>
            Explosion:
                Radius: <Integer>
        Monkey_Bomb:
            Entity_Type: <String>
            Lasts_Before_Dying: <Integer>
            Radius: <Integer>
            Works_For_Mobs: <Boolean>
            Works_For_Animals: <Boolean>
            Explosion_End:
                Exploding_Weapon_Name: <String>
```


### Block_Crack_Animation ###

 * Minium_Crack
  * Determines minium crack amount for blocks from this weapon.
  * Note: Value needs to be between ```1``` and ```9```.
 * Maxium_Crack
  * Determines maxium crack amount for blocks from this weapon.
  * Note: Value needs to be between ```1``` and ```9```.

### Block_Transform ###

Example taken from ```Olympia``` weapon.
```
Transform_From_Block_To_Block:
- "3:0 -> 2"
```

 * Transform_To_Block
  * If this node exists then every block which get hit by this weapon's are changed to chosen block.
  * Note: This node supports terrain protection plugins like ```WorldGuard```.
 * Transform_From_Block_To_Block
  * Determines which blocks will be changed from block X to block X.
  * Note: ``` -> ``` is needed in this node to split blocks.
  * Note: This node supports terrain protection plugins like ```WorldGuard```.

### Break_Blocks ###

Example taken from ```AK-47``` weapon.
```
Blacklist: false
Regen_Blocks_After_Milliseconds: 10000
Blocks_List:
- "20"
- "95"
- "102"
- "160"
```

Example taken from ```Bazooka``` weapon.
```
Regen_Blocks_After_Milliseconds: 10000
Blocks_List:
- "20"
- "95"
- "102"
- "160"
Explosion:
    Radius: 5
```

Example taken from ```Grenade``` weapon.
```
Regen_Blocks_After_Milliseconds: 10000
```

 * Blacklist
  * If ```false``` then blocks listed in ```Blocks_List``` can only be breaked.
  * Note: This node doesn't support explosions.
 * Regen_Blocks_After_Milliseconds
  * Determines time in milliseconds after blocks should be regenerated.
  * Note: From ```config.yml``` can be chosen how usually breaked blocks are checked using node ```Break_Blocks_Update_Interval```.
  * Note: ```1000``` = 1 second.
 * Blocks_List
  * Determines blocks which can't be breaked or can be breaked.
 * Explosion
  * Radius
    * Determines explosion's radius.
    * Use this if you want to specify which blocks can be breaked by this weapon.
      * Let CrackShot explosions have ```Explosion_No_Grief: false``` and just use ```Regen_Blocks_After_Milliseconds``` if you want each block to be destroyed and regenerated.

### Monkey_Bomb ###

Note: Entities follow monkey bombs.  

 * Entity_Type
  * Determines monkey bomb entity type.
  * Note: [Here](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/List-of-entity-types) is list of entity types.
 * Lasts_Before_Dying
  * Determines how long monkey bomb lasts before it dies.
 * Radius
  * Determines the radius from which entities are taken.
 * Works_For_Mobs
  * Determines if this should work for mobs.
 * Works_For_Animals
  * Determines if this should work for animals.
 * Exploding_Weapon_Name
  * Determines expoding weapon's name since you can't use same weapon's explosion again.
  * Note: This node is optional.

# *Reload* #
```
    Reload:
        Custom_Pre_Reload_Sound: <String>-<Double>-<Double>,<etc.>
        Custom_Reload_Sound: <String>-<Double>-<Double>,<etc.>
        Custom_Reload_Complete_Sound: <String>-<Double>-<Double>,<etc.>
        Reload_Skin: <Boolean>
        Delayed_Reload_Skin: <String>-<Integer>,<etc.>
        Visual_Reload:
            GUI:
                Use_GUI_To_Select_Visual_Reload: <Boolean>
                Default_Visual_Reload: <String>
                GUI_Name: <String>
            Visual_Reload: <String>
        Ammo:
            Enable_Ammo_Removing: <Boolean>
            GUI_Name: <String>
```

### Custom_Pre_Reload_Sound ###

Plays custom sound at player's location.  
Note: ```<Sound>,<Volume>,<Pitch>```  

### Custom_Reload_Sound ###

Plays custom sound at player's location.  
Note: ```<Sound>,<Volume>,<Pitch>```  

### Custom_Reload_Complete_Sound ###

Plays custom sound at player's location.  
Note: ```<Sound>,<Volume>,<Pitch>```  

### Reload_Skin ###

If ```true``` weapon's skin will be changed on reload.  
Note: Durability is taken from skins folder from skin ```(WeaponTitle)_(Skin)_Reload```.  
For example player zooms with weapon named ```Hunting``` which has skin ```Blue``` then CSP takes new durability for weapon from skin ```Hunting_Blue_Reload```.

#### Delayed_Reload_Skin ####

Makes delayed skins changing after reload.  
Example weapon's name is ```AK-47``` and it has ```Blue``` skin. ```Delayed_Reload_Skin``` value is ```First-10,Second-20,Third-30```.  

Then inside skins folder its like this:  

```
AK-47_Blue_Reload:
    Durability:
        First: 6
        Second: 7
        Third: 8 <- That 8 is durability after 30 ticks
```

Note: I recommend to put last one normal skin's durability.  

### Visual_Reload ###

 * Use_GUI_To_Select_Visual_Reload
  * If ```true``` visual reload will be ```Default_Visual_Reload``` if not changed.  
  * Note: Using this node players can change weapon's visual reload using GUI.

 * Default_Visual_Reload
  * Determines weapon's default visual reload.  
  * Note: Visual Reload names are chosen inside visualreload folder.

 * GUI_Name
  * Determines visual reload GUI's name.  
  * Note: Don't never use same GUI name in any node expect in same.  
  * **TIP;** You can change GUI names without making actual seeable change by changing this ```GUI_Name: "&c- &7Visual Reload &c-"``` to ```GUI_Name: "&c&c- &7Visual Reload &c-"```

 * Visual_Reload
  * Determines weapon's visual reload(s).  
  * Note: If ```Use_GUI_To_Select_Visual_Reload``` is ```true``` then visual reloads listed in this node will be added into GUI to choosing.

#### Visual Reload Folder ####

```
VisualReload:
    Left_Color: <String>
    Right_Color: <String>
    Symbol: <String>
    Symbol_Amount: <Integer>
    Reload_Message:
        Action_Bar: <String>
        Title: <String>
        Subtitle: <String>
    Reload_Complete_Message:
        Action_Bar: <String>
        Title: <String>
        Subtitle: <String>
    Item:
        Item_Type: <ID>:<BYTE>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

This were an example of things which weapon can have using visual reload.  
```Left_Color```, ```Right_Color```, ```Symbol```, ```Symbol_Amount``` and one of these ```Action_Bar```, ```Title``` and ```Subtitle``` is necessary under ```Reload_Message``` and ```Reload_Complete_Message```.  

Note these in ```Reload_Message```(s):  
 * ```#WEAPON#``` is replaced to weapon's name.
 * ```#BAR#``` is replaced to your chosen ```Symbol```, ```Symbol_Amount```, etc.
 * ```#TIME#``` is replaced to time left in reloading.

Note this in ```Reload_Complete_Message```:
 * ```#WEAPON#``` is replaced to weapon's name.

Example:
```
Gray_Reload:
    Left_Color: "&7"
    Right_Color: "&c"
    Symbol: "░"
    Symbol_Amount: 7
    Reload_Message:
        Action_Bar: "&7Reloading... #BAR# &7#TIME#s"
    Reload_Complete_Message:
        Action_Bar: "&7Reload completed&c!"
    Item:
        Item_Type: "359"
        Item_Name: "&7Rel&coad"
        Item_Lore:
        - "&7Stats&c:"
        - "&c- &7Reload colors &c- &7this &7and &cthis"
```

Item is only used and necessary if you are using Visual Reload GUI.

### Ammo ###

 * Enable_Ammo_Removing
  * If ```true``` player can remove ammo from weapon using GUI which opens by command ```ammo_remove```.
  * Note: When ammo is removed player will receive ammo as item if its set in CrackShot configurations.
 * GUI_Name
  * Determines ammo removing GUI's name.  
  * Note: Don't never use same GUI name in any node expect in same.  
  * **TIP;** You can change GUI names without making actual seeable change by changing this ```GUI_Name: "&c- &7Ammo Inv &c-"``` to ```GUI_Name: "&c&c- &7Ammo Inv &c-"```  

# *Held* #
```
    Held:
        Custom_Held_Sound: <String>-<Double>-<Double>,<etc.>
        Weapon_Weight: <Double>
        Hide_Attributes: <Boolean>
        Update_Lore:
        - <String>
        - <etc.>
```

### Custom_Held_Sound ###

Plays custom sound at player's location.  
Note: ```<Sound>,<Volume>,<Pitch>```  

### Weapon_Weight ###

Changes weapon's weight.  
Note: Value between ```0.03``` and ```-0.03``` is recommended.

### Hide_Attributes ###

Determines if weapon's attributes such as ```unbreakable``` tag should be hidden.  

### Update_Lore ###

Determines new lore for weapon.  
This node is called when changing held slot to weapon and adding/changing ```Skin```, ```Attachment```, ```Trail```, ```Visual Reload``` or when adding ```StatTrak``` point.  
Note: You might want to use [variables](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#variables) with this node.

# *Explode* #
```
    Explode:
        Custom_Sounds:
            Shooter_Location:
                Airstrike: <String>-<Double>-<Double>,<etc.>
                Split: <String>-<Double>-<Double>,<etc.>
                Explode: <String>-<Double>-<Double>,<etc.>
            Explode_Location:
                Airstrike: <String>-<Double>-<Double>,<etc.>
                Split: <String>-<Double>-<Double>,<etc.>
                Explode: <String>-<Double>-<Double>,<etc.>
        Monkey_Bomb:
            Entity_Type: <String>
            Lasts_Before_Dying: <Integer>
            Radius: <Integer>
            Works_For_Mobs: <Boolean>
            Works_For_Animals: <Boolean>
            Explosion_End:
                Exploding_Weapon_Name: <String>
```

### Custom_Sounds ###

 * Shooter_Location
  * Airstrike
    * Plays custom sound at airstrike's location.  
    * Note: ```<Sound>,<Volume>,<Pitch>```  
  * Split
    * Plays custom sound at split's location.  
    * Note: ```<Sound>,<Volume>,<Pitch>```  
  * Explode
    * Plays custom sound at explosion's location.  
    * Note: ```<Sound>,<Volume>,<Pitch>```  
 * Explode_Location:
  * Airstrike
    * Plays custom sound at airstrike's location.  
    * Note: ```<Sound>,<Volume>,<Pitch>```  
  * Split
    * Plays custom sound at split's location.  
    * Note: ```<Sound>,<Volume>,<Pitch>```  
  * Explode
    * Plays custom sound at explosion's location.  
    * Note: ```<Sound>,<Volume>,<Pitch>```  

### Monkey_Bomb ###

Note: Entities follow monkey bombs.  

 * Entity_Type
  * Determines monkey bomb entity type.
  * Note: [Here](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/List-of-entity-types) is list of entity types.
 * Lasts_Before_Dying
  * Determines how long monkey bomb lasts before it dies.
 * Radius
  * Determines the radius from which entities are taken.
 * Works_For_Mobs
  * Determines if this should work for mobs.
 * Works_For_Animals
  * Determines if this should work for animals.
 * Exploding_Weapon_Name
  * Determines expoding weapon's name since you can't use same weapon's explosion again.
  * Note: This node is optional.

# *Kill* #
```
    Kill:
        StatTrak:
            Only_Player_Kill: <Boolean>
        Title_And_Subtitle:
            Only_Player_Kill: <Boolean>
            Title: <String>
            Subtitle: <String>
        Custom_Sounds:
            Shooter_Location: <String>-<Double>-<Double>,<etc.>
            Victim_Location: <String>-<Double>-<Double>,<etc.>
```

### StatTrak ###

 * Only_Player_Kill
  * If ```true``` then only player kills will be counted to weapon's StatTrak stats.
			
### Title_And_Subtitle ###

 * Only_Player_Kill
  * If ```true``` then title and/or subtitle will only be showen if killed is player.
 * Title
  * Determines the title on kill.
  * Note:
    * ```#KILLED#``` is replaced to victim's name.
    * ```#KILLER#``` is replaced to killer's name.
 * Subtitle
  * Determines the subtitle on kill.
  * Note:
    * ```#KILLED#``` is replaced to victim's name.
    * ```#KILLER#``` is replaced to killer's name.
			
### Custom_Sounds ###

 * Shooter_Location
  * Plays custom sound at shooter's location.  
  * Note: ```<Sound>,<Volume>,<Pitch>```  
 * Victim_Location
  * Plays custom sound at victim's location.  
  * Note: ```<Sound>,<Volume>,<Pitch>```  

# *Skin* #
```
    Skin:
        GUI_Name: <String>
        Default_Skin: <String>
        Skins: <String>,<etc.>
        Change_Trail: <Boolean>
        Change_Visual_Reload: <Boolean>
```

## Understading how skins work ##

Basically CrackShotPlus uses per durability texture feature in resource packs which came in 1.9 to minecraft. With this feature item can have as many textures for it as item has durability. For example wood hoe can have 60 different textures because it has 60 durability levels.  

Best examples you get from CrackShotPlus's resource pack and CrackShotPlus's weapons.  
[Here is great tutorial to help you setupping your resource pack and skins in CrackShotPlus. Read this tutorial well, because this thing you need to get yourself. I wont help you with setupping resource packs.](https://www.spigotmc.org/wiki/custom-item-models-in-1-9-and-up/)

### GUI_Name ###

Determines skin GUI's name.  
Note: Don't never use same GUI name in any node expect in same.  
**TIP;** You can change GUI names without making actual seeable change by changing this ```GUI_Name: "&c- &7Skin Inv &c-"``` to ```GUI_Name: "&c&c- &7Skin &c-"```

### Default_Skin ###

Determines weapon's default skin.  
Note: Durability is taken from skins folder from skin ```(WeaponTitle)_(Skin)```.  

Example ```Default_Skin``` is ```"NoSkin"``` and weapon's name is ```AK-47``` and weapon doesn't have skins added then CSP takes new durability for weapon from skin ```AK-47_NoSkin```.
For example player zooms with weapon named ```Hunting``` which has skin ```Red``` then CSP takes new durability for weapon from skin ```Hunting_Red_Scope```.

### Skins ###

Determines the skins which can be added for weapon.  
Note: For multiple skins put ```,``` between them. For example ```Skins: "Skin1,Skin2,Skin3"```  
Note: Skin names are decided inside skins folder.  

### Change_Trail ###

If ```true``` weapon's trail will be changed/added on skin add.  
For example weapon's name is ```AK-47``` and player is adding ```Blue``` skin for it. Then CSP takes new trail for weapon from trail named ```AK-47_Blue_Trail```  
Note: Take example from CSP default weapon ```AK-47_CSP```.  

### Change_Visual_Reload ###

If ```true``` weapon's visual reload will be changed/added on skin add.  
For example weapon's name is ```AK-47``` and player is adding ```Red``` skin for it. Then CSP takes new visual reload for weapon from visual reload named ```AK-47_Red_Visual_Reload```  
Note: Take example from CSP default weapon ```AK-47_CSP```.  

#### Skin Folder ####

```
Skins:
    Durability: <Integer>
    Crafting:
        Amount: <Integer>
        Shaped_Recipe: <Boolean>
        Recipe: <String>
    Item:
        Item_Type: <Integer>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

This were an example of things which weapon can have using skins.  
Note: ```Durability``` determines weapon's durability while using skin.  
Crafting works like in [CrackShot](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#crafting):  
 * Amount = Quantity  
 * Shaped_Recipe = Shaped  
 * Recipe = Ingredients  

Item is always necessary for skins. However ```Default_Skin```(s) doesn't need to have chosen Item. Only actual skins.  

Examples:
```
AK-47_NoSkin:
    Durability: 15
```

```
AK-47_Blue:
    Durability: 16
    Item:
        Item_Type: "359"
        Item_Name: "&3Blue skin"
        Item_Lore:
        - "&7Change your weapon skin to &3Blue&7!"
```

```
AK-47_Pink:
    Durability: 17
    Item:
        Item_Type: "359"
        Item_Name: "&dPink skin"
        Item_Lore:
        - "&7Change your weapon skin to &dPink&7!"
```

```
AK-47_Red:
    Durability: 18
    Item:
        Item_Type: "359"
        Item_Name: "&4Red skin"
        Item_Lore:
        - "&7Change your weapon skin to &4Red&7!"
```

# *Attachment* #
```
    Attachment:
        Disable_Using_CS_Attachment_Without_CSP_Attachment: <Boolean>
        Unable_To_Change_To_CS_Attachment_Message: <String>
        Add_Attachment_GUI_Name: <String>
        Detach_Attachment_GUI_Name: <String>
        Attachments: <String>,<etc.>
        Maxium_Amount_Of_Attachments: <Integer>
```

### Disable_Using_CS_Attachment_Without_CSP_Attachment ###

If ```true``` then weapon needs attachment which attachment type is ```Attachment_Type: "ATTACHMENT_TOGGLE"``` in order to change to the attachment.  

Example weapon which has this kind of configuration for attachments.  
```
Attachment:
    Disable_Using_CS_Attachment_Without_CSP_Attachment: true
    Unable_To_Change_To_CS_Attachment_Message: "&7You have to add grenade launcher attachment&c!"
    Add_Attachment_GUI_Name: "&c- &7Add Attachment &c-"
    Detach_Attachment_GUI_Name: "&c- &7Detach Attachment &c-"
    Attachments: "Grenade_Launcher"
```

While ```Grenade_Launcher``` attachment looks like this:  
```
Grenade_Launcher:
    Attachment_Type: "ATTACHMENT_TOGGLE"
    Item:
        Item_Type: "359"
        Item_Name: "&cGrenade Launcher"
        Item_Lore:
        - "&7Stats&c:"
        - "&c- &7Access to grenade launcher &c- &7TRUE"
```

Then player needs to add Grenade_Launcher attachment for weapon to change to the actual CrackShot attachment.  

### Unable_To_Change_To_CS_Attachment_Message ###

Player gets this message when trying to change to CrackShot attachment while weapon doesn't have any attachment which ```Attachment_Type``` is ```ATTACHMENT_TOGGLE```.  
```Disable_Using_CS_Attachment_Without_CSP_Attachment``` must be enabled for this.  

### Add_Attachment_GUI_Name ###

Determines attachment add GUI's name.  
Note: Don't never use same GUI name in any node expect in same.  
**TIP;** You can change GUI names without making actual seeable change by changing this ```Add_Attachment_GUI_Name: "&c- &7Add Attachment &c-"``` to ```Add_Attachment_GUI_Name: "&c&c- &7Add Attachment &c-"```

### Detach_Attachment_GUI_Name ###

Determines attachment detach GUI's name.  
Note: Don't never use same GUI name in any node expect in same.  
**TIP;** You can change GUI names without making actual seeable change by changing this ```Detach_Attachment_GUI_Name: "&c- &7Detach Attachment &c-"``` to ```Detach_Attachment_GUI_Name: "&c&c- &7Detach Attachment &c-"```

### Attachments ###

Determines the attachments which can be added for weapon.  
Note: If you want to let players use multiple attachments put ```,``` between them. For example ```Attachments: "Attachment1,Attachment2,Attachment3"```  
Note: Attachment names are decided inside attachments folder.  

### Maxium_Amount_Of_Attachments ###

Determines the maxium amount of attachments which can be added for this gun.

#### Attachments Folder ####

Item is always necessary for attachments.  
Crafting works like in [CrackShot](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#crafting):  
 * Amount = Quantity  
 * Shaped_Recipe = Shaped  
 * Recipe = Ingredients  

Note: Node ```Attachments_Which_Denies``` is used to prevent players from adding attachment to weapon which has some of the attachments listed in ```Attachments_Which_Denies```  

```
Attachment:
    Attachment_Type: "PROJECTILE_CONTROL"
    Attachments_Which_Denies: <String>,<etc.>
    Velocity_Update_Interval: <Integer>
    Control_Access_After: <Integer>
    Lose_Control_Distance: <Integer>
    Lose_Control_Time: <Integer>
    Lost_Control_Message: <String>
    Crafting:
        Amount: <Integer>
        Shaped_Recipe: <Boolean>
        Recipe: <String>
    Item:
        Item_Type: <Integer>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

Check [this](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus#projectile_control) if you want to use this attachment.  
Note: Don't let weapons have multiple this kind of attachments.  

Example:
```
Projectile_Control:
    Attachment_Type: "PROJECTILE_CONTROL"
    Attachments_Which_Denies: "Homing_Projectiles,Bouncing_Projectiles"
    Velocity_Update_Interval: 5
    Control_Access_After: 30
    Lose_Control_Distance: 100
    Lose_Control_Time: 140
    Item:
        Item_Type: "359"
        Item_Name: "&cProjectile Control"
        Item_Lore:
        - "&7Stats&c:"
        - "&c- &7Control access after &c- &71.5s"
        - "&c- &7Lose control distance &c- &7100m"
        - "&c- &7Lose control time &c- &77s"
```


```
Attachment:
    Attachment_Type: "HOMING_PROJECTILES"
    Attachments_Which_Denies: <String>,<etc.>
    Radius_To_Nearest_Entity: <Integer>
    Crosshair_To_Lock: <Boolean>
    Message_To_Shooter: <String>
    Message_To_Victim: <String>
    Lose_Control_Time: <Integer>
    Lost_Control_Message: <String>
    Crafting:
        Amount: <Integer>
        Shaped_Recipe: <Boolean>
        Recipe: <String>
    Item:
        Item_Type: <Integer>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

Check [this](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus#homing_projectiles) if you want to use this attachment.  
Note: Don't let weapons have multiple this kind of attachments.  

Example:
```
Homing_Projectiles:
    Attachment_Type: "HOMING_PROJECTILES"
    Attachments_Which_Denies: "Projectile_Control,Bouncing_Projectiles"
    Radius_To_Nearest_Entity: 48
    Crosshair_To_Lock: false
    Message_To_Shooter: "&7You launched homing projectile to seek &c#VICTIM#&7!"
    Message_To_Victim: "&7You are being chased by &c#SHOOTER# &7homing projectile!"
    Lose_Control_Time: 100
    Lost_Control_Message: "&7Homing Projectile lost control to its target!"
    Item:
        Item_Type: "359"
        Item_Name: "&cHoming Projectiles"
        Item_Lore:
        - "&7Stats&c:"
        - "&c- &7Radius to nearest entity &c- &748m"
        - "&c- &7Crosshair to lock &c- &7FALSE"
```

```
Attachment:
    Attachment_Type: "BOUNCING_PROJECTILES"
    Attachments_Which_Denies: <String>,<etc.>
    Decrese_Velocity_Per_Bounce: <Double>
    Minium_Velocity: <Double>
    Bounce_Amount: <Integer>
    Crafting:
        Amount: <Integer>
        Shaped_Recipe: <Boolean>
        Recipe: <String>
    Item:
        Item_Type: <Integer>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

Check [this](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus#bouncing_projectiles) if you want to use this attachment.  
Note: Don't let weapons have multiple this kind of attachments.  

Example:
```
Bouncing_Projectiles:
    Attachment_Type: "BOUNCING_PROJECTILES"
    Attachments_Which_Denies: "Homing_Projectiles,Projectile_Control"
    Decrese_Velocity_Per_Bounce: 0.6
    Minium_Velocity: 0.6
    Bounce_Amount: 3
    Item:
        Item_Type: "359"
        Item_Name: "&cBouncing Projectiles"
        Item_Lore:
        - "&7Stats&c:"
        - "&c- &7Decrease velocity per bounce &c- &70.6"
        - "&c- &7Minium velocity for projectile &c- &70.6"
        - "&c- &7Bounce amount &c- &73"
```

```
Attachment:
    Attachment_Type: "STATTRAK"
    Attachments_Which_Denies: <String>,<etc.>
    Only_Player_Kill: <Boolean>
    Crafting:
        Amount: <Integer>
        Shaped_Recipe: <Boolean>
        Recipe: <String>
    Item:
        Item_Type: <Integer>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

Note: Don't let weapons have multiple this kind of attachments.  

Example:
```
StatTrak:
    Attachment_Type: "STATTRAK"
    Only_Player_Kill: true
    Item:
        Item_Type: "359"
        Item_Name: "&cStatTrak"
        Item_Lore:
        - "&7Stats&c:"
        - "&c- &7Only player kills count &c- &7TRUE"
```

```
Attachment:
    Attachment_Type: "EXTENDED_CLIP"
    Attachments_Which_Denies: <String>,<etc.>
    Increase_Capacity_Per_Clip: <Integer>
    Crafting:
        Amount: <Integer>
        Shaped_Recipe: <Boolean>
        Recipe: <String>
    Item:
        Item_Type: <Integer>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

If using ```EXTENDED_CLIP``` attachment type weapon needs to have [ammo](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#ammo) enabled.
Note: This attachment stacks with other same kind of attachments.  

Example:
```
Extended_Clip:
    Attachment_Type: "EXTENDED_CLIP"
    Increase_Capacity_Per_Clip: 6
    Item:
        Item_Type: "359"
        Item_Name: "&cExtended Clip"
        Item_Lore:
        - "&7Stats&c:"
        - "&c- &7Increases capacity &c- &76"
```

```
Attachment:
    Attachment_Type: "WEIGHT"
    Attachments_Which_Denies: <String>,<etc.>
    Decrease_Weapon_Weight: <Double>
    Crafting:
        Amount: <Integer>
        Shaped_Recipe: <Boolean>
        Recipe: <String>
    Item:
        Item_Type: <Integer>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

If using ```WEIGHT``` attachment type weapon needs to have [weapon weight](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus#weapon_weight) also.
For example weapon's ```Weapon_Weight``` is ```-0.03```. Player adds ```WEIGHT``` attachment to weapon which ```Decrease_Weapon_Weight``` is ```0.01``` then weapon's weight will be ```-0.02```.  
Note: This attachment stacks with other same kind of attachments.  

Example:
```
Lightweight:
    Attachment_Type: "WEIGHT"
    Decrease_Weapon_Weight: 0.01
    Item:
        Item_Type: "359"
        Item_Name: "&cWeight"
        Item_Lore:
        - "&7Stats&c:"
        - "&c- &7Decrease weapon weight &c- &70.01"
```

```
Attachment:
    Attachment_Type: "HEADSHOT"
    Attachments_Which_Denies: <String>,<etc.>
    Increase_Damage: <Double>
    Crafting:
        Amount: <Integer>
        Shaped_Recipe: <Boolean>
        Recipe: <String>
    Item:
        Item_Type: <Integer>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

If using ```HEADSHOT``` attachment type weapon needs to have [headshots](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#-headshots-) enabled.  
Note: This attachment stacks with other same kind of attachments.  

Example:
```
High_Caliber_Rounds:
    Attachment_Type: "HEADSHOT"
    Increase_Damage: 6.0
    Item:
        Item_Type: "359"
        Item_Name: "&cHigh Caliber Rounds"
        Item_Lore:
        - "&7Stats&c:"
        - "&c- &7Increases headshot damage &c- &76.0"
```

```
Attachment:
    Attachment_Type: "BACKSTAB"
    Attachments_Which_Denies: <String>,<etc.>
    Increase_Damage: <Double>
    Crafting:
        Amount: <Integer>
        Shaped_Recipe: <Boolean>
        Recipe: <String>
    Item:
        Item_Type: <Integer>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

If using ```BACKSTAB``` attachment type weapon needs to have [backstabs](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#-backstabs-) enabled.  
Note: This attachment stacks with other same kind of attachments.  

Example:
```
Backstabber:
    Attachment_Type: "BACKSTAB"
    Increase_Damage: 7.0
    Item:
        Item_Type: "359"
        Item_Name: "&cBackstabber"
        Item_Lore:
        - "&7Stats&c:"
        - "&c- &7Increases backstab damage &c- &77.0"
```

```
Attachment:
    Attachment_Type: "CRITICAL_HIT"
    Attachments_Which_Denies: <String>,<etc.>
    Increase_Damage: <Double>
    Crafting:
        Amount: <Integer>
        Shaped_Recipe: <Boolean>
        Recipe: <String>
    Item:
        Item_Type: <Integer>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

If using ```CRITICAL_HIT``` attachment type weapon needs to have [critical hits](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#-critical-hits-) enabled.  
Note: This attachment stacks with other same kind of attachments.  

Example:
```
Critical_Hit_Addon:
    Attachment_Type: "CRITICAL_HIT"
    Increase_Damage: 4.0
    Item:
        Item_Type: "359"
        Item_Name: "&cCritical Hit Addon"
        Item_Lore:
        - "&7Stats&c:"
        - "&c- &7Increases critical hit damage &c- &74.0"
```

```
Attachment:
    Attachment_Type: "HIT"
    Attachments_Which_Denies: <String>,<etc.>
    Increase_Damage: <Double>
    Crafting:
        Amount: <Integer>
        Shaped_Recipe: <Boolean>
        Recipe: <String>
    Item:
        Item_Type: <Integer>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

Note: This attachment stacks with other same kind of attachments.  

Example:
```
FMJ:
    Attachment_Type: "HIT"
    Increase_Damage: 2.0
    Item:
        Item_Type: "359"
        Item_Name: "&cFMJ"
        Item_Lore:
        - "&7Stats&c:"
        - "&c- &7Increases damage &c- &72.0"
```

```
Attachment:
    Attachment_Type: "INCENDIARY"
    Attachments_Which_Denies: <String>,<etc.>
    Incendiary_Time: <Integer>
    Crafting:
        Amount: <Integer>
        Shaped_Recipe: <Boolean>
        Recipe: <String>
    Item:
        Item_Type: <Integer>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

```Incendiary_Time``` determines how long enemies will burn after getting hurt from weapon which has this kind of attachment.  
Note: Don't let weapons have multiple this kind of attachments  

Example:
```
Flame_Gun:
    Attachment_Type: "INCENDIARY"
    Incendiary_Time: 80
    Item:
        Item_Type: "359"
        Item_Name: "&cFlame Gun Attachment"
        Item_Lore:
        - "&7Stats&c:"
        - "&c- &7Makes victims burn &c- &7TRUE"
```

```
Attachment:
    Attachment_Type: "ATTACHMENT_TOGGLE"
    Attachments_Which_Denies: <String>,<etc.>
    Crafting:
        Amount: <Integer>
        Shaped_Recipe: <Boolean>
        Recipe: <String>
    Item:
        Item_Type: <Integer>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

Check [this](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus#disable_using_cs_attachment_without_csp_attachment) if you want to use this attachment.  
Note: If weapon has many this kind of attachments, it doesn't matter, but it isn't recommended to let weapons have multiple this kind of attachments. One is already enough to let players change to CrackShot attachment.  

Example:
```
Grenade_Launcher:
    Attachment_Type: "ATTACHMENT_TOGGLE"
    Item:
        Item_Type: "359"
        Item_Name: "&cGrenade Launcher"
        Item_Lore:
        - "&7Stats&c:"
        - "&c- &7Access to grenade launcher &c- &7TRUE"
```

```
Attachment:
    Attachment_Type: "ATTACHMENT"
    Attachments_Which_Denies: <String>,<etc.>
    CS_Attachment: <String>
    Crafting:
        Amount: <Integer>
        Shaped_Recipe: <Boolean>
        Recipe: <String>
    Item:
        Item_Type: <Integer>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

This attachment lets players add attachment which changes their CrackShot attachment to other CrackShot attachment.  
For example weapon ```Carbine``` has by default attachment from CrackShot named ```Grenade_Laucnher```. Player adds attachment which attachment type is ```ATTACHMENT``` and that attachment's ```CS_Attachment``` is ```Bouncing_Gun```. After that whenever player changes to CrackShot attachment its ```Bouncing_Gun``` and not ```Grenade_Launcher``` anymore.  
Note: Don't let weapons have multiple this kind of attachments  

Example:
```
Bouncing_Gun:
    Attachment_Type: "ATTACHMENT"
    CS_Attachment: "Bouncing_Gun_CSP"
    Item:
        Item_Type: "359"
        Item_Name: "&cBouncing Gun Attachment"
        Item_Lore:
        - "&7Stats&c:"
        - "&c- &7Access to bouncing gun attachment &c- &7TRUE"
```

```
Attachment:
    Attachment_Type: "RAPID_FIRE"
    Increase_Fire_Rate: <Integer>
    Crafting:
        Amount: <Integer>
        Shaped_Recipe: <Boolean>
        Recipe: <String>
    Item:
        Item_Type: <Integer>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

Note: Don't let fire rate go above ```16``` or below ```1```.  
Note: This attachment stacks with other same kind of attachments.  

Example:
```
Rapid_Fire:
    Attachment_Type: "RAPID_FIRE"
    Increase_Fire_Rate: 2
    Item:
        Item_Type: "359"
        Item_Name: "&cRapid Fire"
        Item_Lore:
        - "&7Stats&c:"
        - "&c- &7Increases fire rate &c- &72"
```

```
Attachment:
    Attachment_Type: "SPREAD"
    Decrease_Spread_While_Not_Touching_Ground: <Double>
    Decrease_Spread_While_Sprinting: <Double>
    Decrease_Spread_While_Sneaking: <Double>
    Decrease_Spread_While_Zooming: <Double>
    Decrease_Spread_While_Standing_Or_Walking: <Double>
    Crafting:
        Amount: <Integer>
        Shaped_Recipe: <Boolean>
        Recipe: <String>
    Item:
        Item_Type: <Integer>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

Note: This attachment stacks with other same kind of attachments.  
Note: This attachment affects only to CrackShot's bullet spread, not CrackShotPlus's custom bullet spread.

Example:
```
Grip:
    Attachment_Type: "SPREAD"
    Decrease_Spread_While_Not_Touching_Ground: 0.0
    Decrease_Spread_While_Sprinting: 0.005
    Decrease_Spread_While_Sneaking: 0.01
    Decrease_Spread_While_Zooming: 0.1
    Decrease_Spread_While_Standing_Or_Walking: 0.15
    Item:
        Item_Type: "359"
        Item_Name: "&cGrip"
        Item_Lore:
        - "&7Stats&c:"
        - "&c- &7Decrease spread &c-"
        - " &c- &7While not touching ground &c- &70.0"
        - " &c- &7While sprinting &c- &70.005"
        - " &c- &7While sneaking &c- &70.01"
        - " &c- &7While zooming &c- &70.1"
        - " &c- &7While standing or walking &c- &70.15"
```

```
Attachment:
    Attachment_Type: "CUSTOM_SPREAD"
    Decrease_Y_Spread_While_Not_Touching_Ground: <Double>
    Decrease_ZX_Spread_While_Not_Touching_Ground: <Double>
    Decrease_Y_Spread_While_Sprinting: <Double>
    Decrease_ZX_Spread_While_Sprinting: <Double>
    Decrease_Y_Spread_While_Sneaking: <Double>
    Decrease_ZX_Spread_While_Sneaking: <Double>
    Decrease_Y_Spread_While_Zooming: <Double>
    Decrease_ZX_Spread_While_Zooming: <Double>
    Decrease_Y_Spread_While_Standing_Or_Walking: <Double>
    Decrease_ZX_Spread_While_Standing_Or_Walking: <Double>
    Crafting:
        Amount: <Integer>
        Shaped_Recipe: <Boolean>
        Recipe: <String>
    Item:
        Item_Type: <Integer>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

Note: This attachment stacks with other same kind of attachments.  
Note: This attachment affects CrackShotPlus's custom bullet spread, not CrackShot's bullet spread.

Example:
```
Laser_Sight:
    Attachment_Type: "CUSTOM_SPREAD"
    Decrease_Y_Spread_While_Not_Touching_Ground: 0.012
    Decrease_ZX_Spread_While_Not_Touching_Ground: 0.05
    Decrease_Y_Spread_While_Sprinting: 0.01
    Decrease_ZX_Spread_While_Sprinting: 0.04
    Decrease_Y_Spread_While_Sneaking: 0.006
    Decrease_ZX_Spread_While_Sneaking: 0.02
    Decrease_Y_Spread_While_Zooming: 0.004
    Decrease_ZX_Spread_While_Zooming: 0.01
    Decrease_Y_Spread_While_Standing_Or_Walking: 0.008
    Decrease_ZX_Spread_While_Standing_Or_Walking: 0.03
    Item:
        Item_Type: "359"
        Item_Name: "&cLaser Sight"
        Item_Lore:
        - "&7Stats&c:"
        - "&c- &7Decrease spread &c-"
        - " &c- &7While not touching ground &c- &Y 0.012 ZX 0.05"
        - " &c- &7While sprinting &c- &7Y 0.01 ZX 0.04"
        - " &c- &7While sneaking &c- &7Y 0.006 ZX 0.006"
        - " &c- &7While zooming &c- &7Y 0.004 ZX 0.01"
        - " &c- &7While standing or walking &c- &7Y 0.008 ZX 0.03"
```

```
Attachment:
    Attachment_Type: "SILENCER"
    Hide_Trails: <Boolean>
    Reduce_Sound_Volume: <Double>
    Change_Sounds: <String>
    Reduce_Damage: <Double>
    Crafting:
        Amount: <Integer>
        Shaped_Recipe: <Boolean>
        Recipe: <String>
    Item:
        Item_Type: <Integer>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

Note: This attachment stacks with other same kind of attachments.  
Note: Supports custom sounds also.  
Note: ```Change_Sounds``` changes custom shoot sound if used else it uses CrackShot [own](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#customizable-sounds-) sound playing system.  

Example:
```
Silencer:
    Attachment_Type: "SILENCER"
    Hide_Trails: true
    Reduce_Sound_Volume: 1.0
    Reduce_Damage: 3.0
    Item:
        Item_Type: "359"
        Item_Name: "&cSilencer"
        Item_Lore:
        - "&7Stats&c:"
        - "&c- &7Hides trails &c- &7TRUE"
        - "&c- &7Reduced sound volume &c- &71.0"
        - "&c- &7Reduces damage &c- &73.0"
```

```
Attachment:
    Attachment_Type: "SCOPE"
    Increase_Zoom: <Integer>
    Night_Vision: <Boolean>
    Crafting:
        Amount: <Integer>
        Shaped_Recipe: <Boolean>
        Recipe: <String>
    Item:
        Item_Type: <Integer>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

Note: This attachment stacks with other same kind of attachments.  

Example:
```
Zoom_Increase:
    Attachment_Type: "SCOPE"
    Increase_Zoom: 2
    Night_Vision: false
    Item:
        Item_Type: "359"
        Item_Name: "&cZoom Increase"
        Item_Lore:
        - "&7Stats&c:"
        - "&c- &7Increase zoom &c- &72"
        - "&c- &7Night vision &c- &7false"
```

# *Variables* #
```
    Variables:
        Maxium_Weapon_Weight: <Double>
        Maxium_Headshot: <Integer>
        Maxium_Backstab: <Integer>
        Maxium_Crit: <Integer>
        Maxium_Hit: <Integer>
        Maxium_Scope: <Integer>
        Maxium_Second_Scope: <Integer>
        Minium_Spread: <Double>
        Minium_Sneak_Spread: <Double>
        Minium_Scope_Spread: <Double>
        Maxium_Fire_Rate: <Integer>
        Maxium_Reload_Amount: <Integer>
```

Note: If you want to use stats bar with something it needs to have calculated minium or maxium value for it.  
Note: Take examples from default weapons ```AK-47_CSP```, ```Olympia_CSP``` and ```Carbine_CSP```  
Below is a list of variables you can use in ```Update_Lore```.  

 * #ATTACHMENTS# - Returns weapon's attachments.
  * Returns ```No_Attachments_On_Lore_Update``` if no attachments.
 * #SKIN# - Returns weapon's skin.
  * Returns ```No_Skin_On_Lore_Update``` if no skin.
 * #VISUALRELOAD# - Returns weapon's visual reload.
  * Returns ```No_Visual_Reload_On_Lore_Update``` if no visual reload.
 * #TRAIL# - Returns weapon's trail.
  * Returns ```No_Trail_On_Lore_Update``` if no trail.
 * #STATTRAK# - Returns weapon's StatTrak points.
 * #WEIGHT# - Returns weapon's weight.
  * Requires ```Maxium_Weapon_Weight``` if you want to use stats bar.
 * #HEADSHOT# - Returns amount of damage added to normal damage if headshot.
  * Requires ```Maxium_Headshot``` if you want to use stats bar.
 * #BACKSTAB# - Returns amount of damage added to normal damage if backstab.
  * Requires ```Maxium_Backstab``` if you want to use stats bar.
 * #CRITICAL_HIT# - Returns amount of damage added to normal damage if critical hit.
  * Requires ```Maxium_Crit``` if you want to use stats bar.
 * #DAMAGE# - Returns amount of normal damage.
  * Requires ```Maxium_Hit``` if you want to use stats bar.
 * #AMMO_TYPE# - Returns weapon's ammo type.
 * #ZOOM_AMOUNT# - Returns weapon's zoom amount.
  * Requires ```Maxium_Scope``` if you want to use stats bar.
 * #SECOND_ZOOM_AMOUNT# - Returns weapon's second zoom amount.
  * Requires ```Maxium_Second_Scope``` if you want to use stats bar.
 * #SPREAD# - Returns weapon's spread.
  * Requires ```Minium_Spread``` if you want to use stats bar.
 * #SNEAK_SPREAD# - Returns weapon's spread while sneaking.
  * Requires ```Minium_Sneak_Spread``` if you want to use stats bar.
 * #SCOPE_SPREAD# - Returns weapon's spread while zooming.
  * Requires ```Minium_Scope_Spread``` if you want to use stats bar.
 * #FIRE_RATE# - Returns weapon's fire rate.
  * Requires ```Maxium_Fire_Rate``` if you want to use stats bar.
 * #ENERGY_DISTANCE# - Returns weapon's energy projectile distance.
 * #PROJECTILE_SPEED# - Returns weapon's projectile speed.
 * #RELOAD_DURATION# - Returns weapon's reload duration.
 * #RELOAD_AMOUNT# - Returns weapon's reload amount.
  * Requires ```Maxium_Reload_Amount``` if you want to use stats bar.
 * #DAMAGE_MULTIPLIER# - Returns weapon's explosion damage multiplier.
 * #EXPLOSION_RADIUS# - Returns weapon's explosion radius.
 * #BURST_FIRE_AMOUNT# - Returns weapon's burst fire amount.

Few examples:  

This would only have numbers and not stats bar.  
```
AK-47:
    Held:
        Update_Lore:
        - "&c- &7Skin &c- &7#SKIN#"
        - "&c- &7Fire Rate &c- &7#FIRE_RATE#"
        - "&c- &7Projectile Speed &c- &7#PROJECTILE_SPEED#"
        - "&c- &7Reload Duration &c- &7#RELOAD_DURATION#"
        - "&c- &7Reload Amount &c- &7#RELOAD_AMOUNT#"
    Skin:
        GUI_Name: "&c- &7Skin &c-"
        Default_Skin: "NoSkin"
        Skins: "Blue,Pink,Red"
    Attachment:
        Add_Attachment_GUI_Name: "&c- &7Add Attachment &c-"
        Detach_Attachment_GUI_Name: "&c- &7Detach Attachment &c-"
        Attachments: "Extended_Clip,Rapid_Fire"
        Maxium_Amount_Of_Attachments: 1
```

This would have stats bar for Fire Rate and Reload Amount.  
```
AK-47:
    Held:
        Update_Lore:
        - "&c- &7Skin &c- &7#SKIN#"
        - "&c- &7Fire Rate &c- &7#FIRE_RATE#"
        - "&c- &7Projectile Speed &c- &7#PROJECTILE_SPEED#"
        - "&c- &7Reload Duration &c- &7#RELOAD_DURATION#"
        - "&c- &7Reload Amount &c- &7#RELOAD_AMOUNT#"
    Skin:
        GUI_Name: "&c- &7Skin &c-"
        Default_Skin: "NoSkin"
        Skins: "Blue,Pink,Red"
    Attachment:
        Add_Attachment_GUI_Name: "&c- &7Add Attachment &c-"
        Detach_Attachment_GUI_Name: "&c- &7Detach Attachment &c-"
        Attachments: "Extended_Clip,Rapid_Fire"
        Maxium_Amount_Of_Attachments: 1
    Variables:
        Maxium_Fire_Rate: 8
        Maxium_Reload_Amount: 36
```

Calculated maxium fire rate like this: inside CrackShot folder ```AK-47```'s ```Fire_Rate``` is ```6```. And since ```AK-47``` can have ```Rapid_Fire``` attachment which ```Increase_Fire_Rate``` is ```2``` then ```AK-47```'s maxium fire rate is ```8```.  

Calculated maxium reload amount like this: inside CrackShot folder ```AK-47```'s ```Reload_Amount``` is ```30```. And since ```AK-47``` can have ```Extended_Clip``` attachment which ```Increase_Capacity_Per_Clip``` is ```6``` then ```AK-47```'s maxium reload amount is ```36```.  