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