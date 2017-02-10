## *Applying Skins* ##

In case weapon has default skin it will be applied instantly when hovered over weapon slot in inventory.

Each skin has item configured for that specified skin. That item is what you're going to need. I personally prefer adding Crafting Recipe for that skin item, but some may not. If some doesn't want to add Crafting Recipe they can always use ```/skin all``` command to take weapon's skin items into inventory and then make Admin Shop ingame to sell those skins.  

After you have find your own way to get that skin item then you can proceed.  

So you have now skin item in your inventory, next thing you're going to do is ```/skin``` command (while holding weapon) which opens Skin Crafting GUI which has 9 slots. At slot 3 is button which adds the skin from slot 5 to weapon. At slot 5 you put that skin item. At slot 7 is button which removes weapon current skin.  

```
    Skin:
        GUI_Name: <String>
        Default_Skin: <String>
        Skins: <String>,<etc.>
        Change_Trail: <Boolean>
        Change_Visual_Reload: <Boolean>
```

## Understading how skins durability work ##

Basically CrackShotPlus uses per durability texture feature in resource packs which came in 1.9 to minecraft. With this feature item can have as many textures for it as item has durability. For example wood hoe can have 60 different textures because it has 60 durability levels.  

Best examples you get from CrackShotPlus's resource pack and CrackShotPlus's weapons.  
[Here is great tutorial to help you setupping your resource pack and skins in CrackShotPlus. Read this tutorial well, because this thing you need to get yourself. I wont help you with setupping resource packs.](https://www.spigotmc.org/wiki/custom-item-models-in-1-9-and-up/)  

```Change_Item_Type``` simply changes item type. Use that to either organize your resource pack or to use skins in 1.8. If you use skins in 1.8 don't use ```Durability```.  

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
    Change_Item_Type: <Integer>:<Byte>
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
Note: ```Change_Item_Type``` determines weapon's new item type while using skin.  
Note: You can use both ```Durability``` and ```Change_Item_Type``` or just one of them, you choose. I personally prefer organizing stuff so I use both.  
Crafting works like in [CrackShot](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#crafting):  
 * Amount = Quantity  
 * Shaped_Recipe = Shaped  
 * Recipe = Ingredients  

Item is always necessary for skins. However ```Default_Skin```(s) doesn't need to have chosen Item. Only actual skins.  

Examples:
```
AK-47_NoSkin:
    Durability: 15
    Change_Item_Type: "291"
```

```
AK-47_Blue:
    Durability: 16
    Change_Item_Type: "275"
    Item:
        Item_Type: "359"
        Item_Name: "&3Blue skin"
        Item_Lore:
        - "&7Change your weapon skin to &3Blue&7!"
```

```
AK-47_Pink:
    Durability: 17
    Change_Item_Type: "274"
    Item:
        Item_Type: "359"
        Item_Name: "&dPink skin"
        Item_Lore:
        - "&7Change your weapon skin to &dPink&7!"
```

```
AK-47_Red:
    Durability: 18
    Change_Item_Type: "273"
    Item:
        Item_Type: "359"
        Item_Name: "&4Red skin"
        Item_Lore:
        - "&7Change your weapon skin to &4Red&7!"
```