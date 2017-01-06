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
