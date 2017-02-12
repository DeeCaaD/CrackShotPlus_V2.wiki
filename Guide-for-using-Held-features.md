```
    Held:
        Custom_Held_Sound: <String>-<Double>-<Double>,<etc.>
        Weapon_Weight: <Double>
        Hide_Attributes: <Boolean>
        Update_Lore:
        - <String>
        - <etc.>
        Copy_Weapon_To_Off_Hand: <Boolean>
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
Note: You might want to use [variables](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Variable-feature-%7C%7C-Variables-are-used-with-update-lore-feature) with this node.  
Note: Supports PlaceholderAPI.

### Copy_Weapon_To_Off_Hand ###

If true weapon is copied to offhand. I recommend to use [Require Both Hands](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Shoot-features#require_both_hands).  
Note: Doesn't copy weapon to offhand if offhand has item.  
Note: Used with dual wield weapons. Take example from default weapon Desert Eagle.  