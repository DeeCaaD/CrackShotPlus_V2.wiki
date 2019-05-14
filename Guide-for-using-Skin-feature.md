```
    Skin:
        Default_Skin: <String>
        Skins: <String>,<etc.>
```

New GUI system requested and paid by [ultrapunisher97](https://www.spigotmc.org/members/152482/). Server ip: **mcaim.com**  

## Understading how skins work ##

#### When using durability ####
Basically CrackShotPlus uses per durability texture feature in resource packs which came in 1.9 to minecraft. With this feature item can have as many textures for it as item has durability. For example wood hoe can have 60 different textures because it has 60 durability levels.  

Best examples you get from CrackShotPlus's resource pack and CrackShotPlus's weapons.  
[Here is great tutorial to help you setupping your resource pack and skins in CrackShotPlus. Read this tutorial well, because this thing you need to get yourself. I wont help you with setupping resource packs.](https://www.spigotmc.org/wiki/custom-item-models-in-1-9-and-up/)  

```Change_Item_Type``` simply changes item type. Use that to either organize your resource pack or to use skins in 1.8. If you use skins in 1.8 don't use ```Durability```.  

#### When using Custom model Data? ####
Basically CrackShotPlus uses Custom Model Data feature which came in 1.14 to minecraft. With this feature ANY item can have as many textures you want.  

For this you can't currently find examples from default weapons of resource pack of CrackShotPlus, but with quick googling you can find out how it works.  

It is recommended to not use ```Durability``` or ```Change_Item_Type``` when using this unless you know what you're doing.  

## *Changing Skins* ##

In case weapon has default skin it will be applied instantly when hovered over weapon slot in inventory.  

Changing skins is made easy. As long as weapon's skins are properly configured, you'll only have to do command /skin to open main GUI and in that GUI click weapon which skin you want to change. Skin changes are stored into database to be used later on. Make sure to check ```cosmetic_gui.yml```.  

**This video shows how skin, trail and visual reload changing works. It also shows how to attach and detach attachments. Also it shows how to remove ammo from weapon. https://youtu.be/guSflC7MX4w**  

### Default_Skin ###

Determines weapon's default skin.  
Note: Durability is taken from skins folder from skin ```(WeaponTitle)_(Skin)```.  

Example ```Default_Skin``` is ```"NoSkin"``` and weapon's name is ```AK-47``` and weapon doesn't have skins added then CSP takes new durability for weapon from skin ```AK-47_NoSkin```.
For example player zooms with weapon named ```Hunting``` which has skin ```Red``` then CSP takes new durability for weapon from skin ```Hunting_Red_Scope```.

### Skins ###

Determines the skins which can be added for weapon.  
Note: For multiple skins put ```,``` between them. For example ```Skins: "Skin1,Skin2,Skin3"```  
Note: Skin names are decided inside skins folder.  

#### Skin Folder ####

```
Skins:
    Durability: <Integer>
    Custom_Model_Data: <Integer>
    Change_Item_Type: <Integer>:<Byte>
    Crafting:
        Amount: <Integer>
        Shaped_Recipe: <Boolean>
        Recipe: <String>
    Item:
        Item_Type: <String>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

This were an example of things which weapon can have using skins.  
Note: ```Durability``` determines weapon's durability while using skin.  
Note: ```Custom_Model_Data``` determines weapon's custom model data which was introduced in 1.14 while using skin.  
Note: ```Change_Item_Type``` determines weapon's new item type while using skin.  
Note: You can use both ```Durability``` and ```Change_Item_Type``` or just one of them, you choose. I personally prefer organizing stuff so I use both.  
Crafting works like in [CrackShot](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#crafting):  
 * Amount = Quantity  
 * Shaped_Recipe = Shaped  
 * Recipe = Ingredients  

Item is always necessary for skins. However ```Default_Skin```(s) doesn't need to have chosen Item. Only actual skins.  