# Modules #
* [Shoot](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#shoot)
* [Scope](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#scope)
* [Damage](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#damage)
* [Hit Block](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#hit_block)
* [Reload](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#reload)
* [Held](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#held)
* [Explode](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#explode)
* [Kill](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#kill)
* [Skin](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#skin)
* [Attachment](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#attachment)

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
        Bouncing_Projectiles:
            Decrese_Velocity_Per_Bounce: <Double>
            Minium_Velocity: <Double>
            Bounce_Amount: <Integer>
        Increasing_Fire_Rate:
            Starting_Rate: <Integer>
            Add_Rate_Per_Shot: <Integer>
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
```

#### Invisible_Projectiles ####

If ```true``` shot projectiles will be hidden.  
Note: Only works for projectiles such as ```arrow```, ```snowball```, ```egg```.  

#### Custom_Prepare_Shoot_Sound ####

Plays custom sound at player's location.  
Note: ```<Sound>,<Volume>,<Pitch>```  
Example: ```Custom_Prepare_Shoot_Sound: "prepare.shoot.ak-1-2"```

#### Custom_Pre_Shoot_Sound ####

Plays custom sound at player's location.  
Note: ```<Sound>,<Volume>,<Pitch>```  
Example: ```Custom_Pre_Shoot_Sound: "pre.shoot.ak-2-2"```

#### Custom_Shoot_Sound ####

Plays custom sound at player's location.  
Note: ```<Sound>,<Volume>,<Pitch>```  
Example: ```Custom_Shoot_Sound: "shoot.ak-5-1"```

### Trails ###

 * Use_GUI_To_Select_Trails
  * If ```true``` trail will be ```Default_Trail``` if not changed.  
  * Note: Using this node players can change weapon's trail using GUI.

 * Default_Trail
  * Determines weapon's default trail.  
  * Note: Trail names are chosen inside trails folder.

 * GUI_Name
  * Determines trail GUI's name.  
  * Note: Don't never use same GUI name in any node.  
  * **TIP;** You can change GUI names without making actual seeable change by changing this ```GUI_Name: "&c- &7Trail Inv &c-"``` to ```GUI_Name: "&c&c- &7Trail Iv &c-"```

 * Trail
  * Determines weapon's trail(s).  
  * Note: If you want to use multiple trails put ```,``` between them. For example ```Trail: "Trail1,Trail2,Trail3"```  
  * Note: If ```Use_GUI_To_Select_Trails``` is ```true``` then trails listed in this node will be added into GUI to choosing.

### Projectile_Control ###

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

 * Radius_To_Nearest_Entity
  * 1
 * Crosshair_To_Lock
  * 1
 * Message_To_Shooter
  * 1
 * Message_To_Victim
  * 1

### Bouncing_Projectiles ###

 * Decrese_Velocity_Per_Bounce
  * 1
 * Minium_Velocity
  * 1
 * Bounce_Amount
  * 1

### Increasing_Fire_Rate ###

 * Starting_Rate
  * 1
 * Add_Rate_Per_Shot
  * 1
 * Maxium_Rate_For_Shot
  * 1
 * Decrease_Back_to_Starting_Rate
  * Minium_Milliseconds
    * 1
  * Minium_Milliseconds
    * 1

### Custom_Bullet_Spread ###

 * Maxium_Y_Spread_Lower
  * 1
 * Maxium_Y_Spread_Higher
  * 1
 * Minium_Starting_Y_Spread
  * 1
 * Maxium_Starting_Y_Spread
  * 1
 * Decrease_Spread_Back_to_Normal
  * Minium_Milliseconds
    * 1
  * Maxium_Milliseconds
    * 1
 * While_Zooming
  * ZX_Spread
    * 1
  * Increase_Y_Spread_Per_Shot
    * 1
 * While_Sneaking
  * ZX_Spread
    * 1
  * Increase_Y_Spread_Per_Shot
    * 1
 * While_Standing_Or_Walking
  * ZX_Spread
    * 1
  * Increase_Y_Spread_Per_Shot
    * 1
 * While_Sprinting
  * ZX_Spread
    * 1
  * Increase_Y_Spread_Per_Shot
    * 1
 * While_Not_Touching_Ground
  * ZX_Spread
    * 1
  * Increase_Y_Spread_Per_Shot
    * 1

# *Scope* #
```
    Scope:
        Pumpkin_On_Zoom: <Boolean>
        Scope_Skin: <Boolean>
        Custom_Scope_Sound: <String>-<Double>-<Double>,<etc.>
        Fog: <Boolean>
        Second_Zoom:
            Amount: <Integer>
            Fog: <Boolean>
            Night_Vision: <Boolean>
```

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
```
# *Reload* #
```
    Reload:
        Custom_Pre_Reload_Sound: <String>-<Double>-<Double>,<etc.>
        Custom_Reload_Sound: <String>-<Double>-<Double>,<etc.>
        Custom_Reload_Complete_Sound: <String>-<Double>-<Double>,<etc.>
        Reload_Skin: <Boolean>
        Visual_Reload:
            GUI:
                Use_GUI_To_Select_Visual_Reload: <Boolean>
                Default_Visual_Reload: <String>
                GUI_Name: <String>
            Visual_Reload: <String>
```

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
```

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

# *Skin* #
```
    Skin:
        GUI_Name: <String>
        Default_Skin: <String>
        Skins: <String>,<etc.>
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