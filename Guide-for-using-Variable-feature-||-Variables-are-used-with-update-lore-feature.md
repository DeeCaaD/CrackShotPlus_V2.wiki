```
    Variables:
        Minium_Weapon_Weight: <Double>
        Maxium_Weapon_Weight: <Double>
        Minium_Headshot: <Integer>
        Maxium_Headshot: <Integer>
        Minium_Backstab: <Integer>
        Maxium_Backstab: <Integer>
        Minium_Crit: <Integer>
        Maxium_Crit: <Integer>
        Minium_Hit: <Integer>
        Maxium_Hit: <Integer>
        Minium_Scope: <Integer>
        Maxium_Scope: <Integer>
        Minium_Second_Scope: <Integer>
        Maxium_Second_Scope: <Integer>
        Minium_Spread: <Double>
        Maxium_Spread: <Double>
        Minium_Sneak_Spread: <Double>
        Maxium_Sneak_Spread: <Double>
        Minium_Scope_Spread: <Double>
        Maxium_Scope_Spread: <Double>
        Minium_Fire_Rate: <Integer>
        Maxium_Fire_Rate: <Integer>
        Minium_Reload_Amount: <Integer>
        Maxium_Reload_Amount: <Integer>
        Minium_Reload_Duration: <Integer>
        Maxium_Reload_Duration: <Integer>
        Minium_Projectile_Speed: <Integer>
        Maxium_Projectile_Speed: <Integer>
```

Note: If you want to use stats bar with something it needs to have calculated minium or maxium value for it.  
Note: Take examples from default weapons ```AK-47_CSP```, ```Olympia_CSP``` and ```Carbine_CSP```  
Below is a list of variables you can use in ```Update_Lore```.  
Note: You can use only other Maxium or Minium per "thing". Not both.  

 * #ATTACHMENTS# - Returns weapon's attachments.
 * #SKIN# - Returns weapon's skin.
 * #VISUALRELOAD# - Returns weapon's visual reload.
 * #TRAIL# - Returns weapon's trail.
 * #STATTRAK# - Returns weapon's StatTrak points.
 * #WEIGHT# - Returns weapon's weight.
 * #HEADSHOT# - Returns amount of damage added to normal damage if headshot.
 * #BACKSTAB# - Returns amount of damage added to normal damage if backstab.
 * #CRITICAL_HIT# - Returns amount of damage added to normal damage if critical hit.
 * #DAMAGE# - Returns amount of normal damage.
 * #AMMO_TYPE# - Returns weapon's ammo type.
 * #ZOOM_AMOUNT# - Returns weapon's zoom amount.
 * #SECOND_ZOOM_AMOUNT# - Returns weapon's second zoom amount.
 * #SPREAD# - Returns weapon's spread.
 * #SNEAK_SPREAD# - Returns weapon's spread while sneaking.
 * #SCOPE_SPREAD# - Returns weapon's spread while zooming.
 * #FIRE_RATE# - Returns weapon's fire rate.
 * #ENERGY_DISTANCE# - Returns weapon's energy projectile distance.
 * #PROJECTILE_SPEED# - Returns weapon's projectile speed.
 * #RELOAD_DURATION# - Returns weapon's reload duration.
 * #RELOAD_AMOUNT# - Returns weapon's reload amount.
 * #DAMAGE_MULTIPLIER# - Returns weapon's explosion damage multiplier.
 * #EXPLOSION_RADIUS# - Returns weapon's explosion radius.
 * #BURST_FIRE_AMOUNT# - Returns weapon's burst fire amount.

# Few examples #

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