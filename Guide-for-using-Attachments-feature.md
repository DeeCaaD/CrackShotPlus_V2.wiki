# Attachments #
* [PROJECTILE_CONTROL](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Attachments-feature#projectile_control)
* [HOMING_PROJECTILES](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Attachments-feature#homing_projectiles)
* [BOUNCING_PROJECTILES](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Attachments-feature#bouncing_projectiles)
* [STATTRAK](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Attachments-feature#stattrak)
* [EXTENDED_CLIP](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Attachments-feature#extended_clip)
* [WEIGHT](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Attachments-feature#weight)
* [HEADSHOT](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Attachments-feature#headshot)
* [BACKSTAB](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Attachments-feature#backstab)
* [CRITICAL_HIT](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Attachments-feature#critical_hit)
* [HIT](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Attachments-feature#hit)
* [INCENDIARY](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Attachments-feature#incendiary)
* [ATTACHMENT_TOGGLE](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Attachments-feature#attachment_toggle)
* [ATTACHMENT](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Attachments-feature#attachment-1)
* [RAPID_FIRE](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Attachments-feature#rapid_fire)
* [SPREAD](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Attachments-feature#spread)
* [CUSTOM_SPREAD](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Attachments-feature#custom_spread)
* [SILENCER](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Attachments-feature#silencer)
* [SCOPE](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Attachments-feature#scope)

## *Applying Attachments* ##

Each attachment has item configured for that specified attachment. That item is what you're going to need. I personally prefer adding Crafting Recipe for that attachment item, but some may not. If some doesn't want to add Crafting Recipe they can always use ```/attachment all``` command to take weapon's attachment items into inventory and then make Admin Shop ingame to sell those attachments.  

After you have find your own way to get that attachment item then you can proceed.  

So you have now attachment item in your inventory, next thing you're going to do is ```/attachment``` command (while holding weapon) which opens Attachment Crafting GUI which has 9 slots. At slot 3 is button which adds the attachment from slot 5 to weapon. At slot 5 you put that attachment item. At slot 7 is button which cancels attachment adding.  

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

## *PROJECTILE_CONTROL* ##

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

Check [this](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Shoot-features#projectile_control) if you want to use this attachment.  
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

## *HOMING_PROJECTILES* ##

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

Check [this](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Shoot-features#homing_projectiles) if you want to use this attachment.  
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

## *BOUNCING_PROJECTILES* ##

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

Check [this](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Shoot-features#bouncing_projectiles) if you want to use this attachment.  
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

## *STATTRAK* ##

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

## *EXTENDED_CLIP* ##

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

## *WEIGHT* ##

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

If using ```WEIGHT``` attachment type weapon needs to have [weapon weight](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Held-features#weapon_weight) also.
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

## *HEADSHOT* ##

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

## *BACKSTAB* ##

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

## *CRITICAL_HIT* ##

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

## *HIT* ##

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
Note: This attachment affects all kind of damage cause by CrackShot (explosions, energy, projectiles).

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

## *INCENDIARY* ##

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

## *ATTACHMENT_TOGGLE* ##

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

Check [this](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Attachments-feature#disable_using_cs_attachment_without_csp_attachment) if you want to use this attachment.  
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

## *ATTACHMENT* ##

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

## *RAPID_FIRE* ##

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

## *SPREAD* ##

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

## *CUSTOM_SPREAD* ##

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

## *SILENCER* ##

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

## *SCOPE* ##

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