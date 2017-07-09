# Modules #
* [Attachment](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Attachments-feature)
* [Damage](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Damage-features)
* [Explode](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Explode-features)
* [Held](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Held-features)
* [Hit Block](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Hit-Block-features)
* [Kill](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Kill-features)
* [Reload](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Reload-features)
* [Scope](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Scope-features)
* [Shoot](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Shoot-features)
* [Skin](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Skin-feature)
* [Variables](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Variable-feature-%7C%7C-Variables-are-used-with-update-lore-feature)

# Other #
* [Frequently Asked Questions](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus#frequently-asked-questions)
* [Permissions](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus#permissions)
* [CrackShotPlus API](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus#crackshotplus-api)
* [List Of Trails](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus#list-of-trails)
* [List Of Entity Types](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus#list-of-entity-types)
* [List Of Modules](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus#list-of-modules)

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

# *Frequently Asked Questions* #

### Are you developer of CrackShot? ###

No, Im not developer of CrackShot. CrackShot's developer is Shampaggon and CrackShotPlus developer is DeeCaaD. We don't work together, I have simply created an addon for Shampaggon's CrackShot plugin.  

### Do I need CrackShot for this to work? ###

Yes. CrackShotPlus is an addon for CrackShot so you need them both.

### Where do I put CrackShotPlus modules? ###

CrackShotPlus modules goes into CrackShotPlus own folder.
CrackShot modules goes into CrackShot own folder.

### CrackShotPlus fails to load? ###

You don't have CrackShot
  * Install CrackShot

You are running wrong version
  * Make sure you are running right version.

Else you need to contact DeeCaaD in CrackShotPlus discussions.

### CrackShotPlus configurations fails to load? ###

Same reason as in [CrackShot](https://github.com/Shampaggon/CrackShot/wiki/Frequently-Asked-Questions#-the-configuration-fails-to-load-).

### How can I get CrackShotPlus weapons? ###

You can't. They're same weapons as CrackShot weapons. Basically if you add something in CrackShotPlus folder for weapon "Grenade" it will automatically added for CrackShot's "Grenade".

### Where is CrackShotPlus's resource pack? ###

CrackShotPlus's resource pack is inside CrackShotPlus.jar. It generates itself into CrackShotPlus folder if ```Generate_Resource_Pack``` is ```true``` in ```basic.yml```.  

# *Permissions* #

 * **List of permissions**
   * csp.reload
   * csp.use.all
   * csp.attachment.all
   * csp.ammo.all
   * csp.visualreload.all
   * csp.trail.all
   * csp.skin.all
   * csp.see.killfeed

 * **List of permissions granted by default**
   * csp.use.all
   * csp.attachment.all
   * csp.ammo.all
   * csp.visualreload.all
   * csp.trail.all
   * csp.skin.all
   * csp.see.killfeed
     * Because those permissions are granted by default you must negate them incase you want to specify which weapons your players can use.
	 * Negating permissions is easy, simply add that same permission, but with dash. Ex. -csp.use.all
	 
 * In this example player wouldn't be able to use any other skin expect ```Blue``` and ```Red``` because ```-csp.skin.all``` permission is added to negate default granted permission ```csp.skin.all```.
```
permissions:
- -csp.skin.all
- csp.skin.Blue
- csp.skin.Red 
```

 * **csp.reload**
   * Reloading CrackShotPlus, getting notification from updates... etc.
 * **csp.use**
   * Being able to use weapon's features.
 * **csp.attachment**
   * Being able to add attachments for weapon.
 * **csp.ammo**
   * Being able to remove ammo for weapon.
 * **csp.visualreload**
   * Being able to change visual reload and use current one.
   * Note: If player doesn't have permissions for visual reload he will have ```Default_Visual_Reload``` visual reload.
 * **csp.trail**
   * Being able to change trail and use current one.
   * Note: If player doesn't have permissions for trail he will have ```Default_Trail``` trail.
 * **csp.skin**
   * Being able to change skin and use current one.
   * Note: If player doesn't have permissions for skin he will have ```Default_Skin``` skin.
 * **csp.see.killfeed**
   * Being able to see killfeed.

# *CrackShotPlus API* #
```
CSPAPI csp = new CSPAPI();
```

 * ```getSkinItemStack(String WeaponTitle, String Skin)``` - Returns weapon's skin as itemstack.  
 * ```getAttachmentItemStack(String Attachment)``` - Returns attachment's itemstack.  
 * ```changeTrail(ItemStack gun, String Trail)``` - Returns weapon with changed trail as itemstack.  
 * ```removeTrail(ItemStack gun)``` - Returns weapon with removed trail as itemstack.  
 * ```getTrail(ItemStack gun)``` - Returns weapon's trail as string.  
 * ```changeSkin(ItemStack gun, Player p, String WeaponTitle, String Skin)``` - Returns weapon with changed skin as itemstack.  
 * ```removeSkin(ItemStack gun, Player p, String WeaponTitle)``` - Returns weapon with removed skin as itemstack.  
 * ```getSkin(ItemStack gun)``` - Returns weapon's skin as string.  
 * ```addAttachment(ItemStack gun, String Attachment)``` - Returns weapon with added attachment as itemstack.  
 * ```removeAttachment(ItemStack gun, String Attachment)``` - Returns weapon with removed attachment as itemstack.  
 * ```getAttachments(ItemStack gun)``` - Returns weapon's attachments as string.  
 * ```changeVisualReload(ItemStack gun, String VisualReload)``` - Returns weapon with changed visual reload as itemstack.  
 * ```removeVisualReload(ItemStack gun)``` - Returns weapon with removed visual reload as itemstack.  
 * ```getVisualReload(ItemStack gun)``` - Returns weapon's visual reload as string.  
 * ```updateItemStackFeatures(String WeaponTitle, ItemStack Gun, Player p)``` - Returns weapon with updated CrackShotPlus features such as gun weight, skin, hide attributes... as itemstack.  

## *WeaponAttachmentEvent* ##
 * setCancelled() - Sets event's cancellation state.
 * isCancelled() - Returns event's cancellation state.
 * getWeaponTitle() - Returns event's weapon's weapon title.
 * getPlayer() - Returns event's player.
 * getItemStack() - Returns event's weapon as itemstack.
 * isAddingAttachment() - Returns ```true``` if adding attachment and ```false``` if detaching.
 * getAttachment() - Returns event's attachment name.

## *WeaponHeldEvent* ##
 * getPlayer() - Returns event's player.
 * getItemStack() - Returns event's weapon as itemstack.
 * getWeaponTitle() - Returns event's weapon's weapon title.
 * getNewSlot() - Returns event's new slot.

## *WeaponKillEvent* ##
 * getKiller() - Returns event's killer.
 * getKilled() - Returns event's killed.
 * getItemStack() - Returns event's weapon as itemstack.
 * getWeaponTitle() - Returns event's weapon's weapon title.

## *WeaponNoKnockbackEvent* ##
 * setCancelled() - Sets event's cancellation state.
 * isCancelled() - Returns event's cancellation state.
 * getEntity() - Returns event's victim from which knockback is going to be "removed".
 * getWeaponTitle() - Returns event's weapon's weapon title.
 * isPlayers() - Returns ```true``` if event is for players.
 * isMobs()- Returns ```true``` if event is for mobs.

## *WeaponPreReloadEvent* ##
 * getPlayer() - Returns event's player.
 * getWeaponTitle() - Returns event's weapon's weapon title.

## *WeaponSecondScopeEvent* ##
 * setCancelled() - Sets event's cancellation state.
 * isCancelled() - Returns event's cancellation state.
 * getPlayer() - Returns event's player.
 * getWeaponTitle() - Returns event's weapon's weapon title.
 * setSecondZoomAmount() - Sets event's second zoom amount.
 * getSecondZoomAmount()- Returns event's second zoom amount.
 * getSlot() - Returns event's player held slot.
 * isZoomIn() - Returns ```true``` if zooming second scope in.

## *WeaponSkinEvent* ##
 * setCancelled() - Sets event's cancellation state.
 * isCancelled() - Returns event's cancellation state.
 * getWeaponTitle() - Returns event's weapon's weapon title.
 * getPlayer() - Returns event's player.
 * getItemStack() - Returns event's weapon as itemstack.
 * isAddingSkin() - Returns ```true``` if adding skin and ```false``` if detaching.
 * getNewSkin() - Returns event's new skin.

## *WeaponSkinUpdateEvent* ##
 * setCancelled() - Sets event's cancellation state.
 * isCancelled() - Returns event's cancellation state.
 * getWeaponTitle() - Returns event's weapon's weapon title.
 * getSkin() - Returns event's skin.
 * setSkin() - Sets event's skin.
 * isAddingSkin() - Returns ```true``` if adding skin and ```false``` if detaching.
 * getNewSkin() - Returns event's new skin.
 * getPlayer() - Returns event's player.
 * getItemStack() - Returns event's weapon as itemstack.

## *WeaponTrailEvent* ##
 * setCancelled() - Sets event's cancellation state.
 * isCancelled() - Returns event's cancellation state.
 * getWeaponTitle() - Returns event's weapon's weapon title.
 * getPlayer() - Returns event's player.
 * getItemStack() - Returns event's weapon as itemstack.
 * isAddingTrail() - Returns ```true``` if adding trail and ```false``` if detaching.
 * getNewTrail() - Returns event's new trail.

## *WeaponVisualReloadEvent* ##
 * setCancelled() - Sets event's cancellation state.
 * isCancelled() - Returns event's cancellation state.
 * getWeaponTitle() - Returns event's weapon's weapon title.
 * getPlayer() - Returns event's player.
 * getItemStack() - Returns event's weapon as itemstack.
 * isAddingVisualReload() - Returns ```true``` if adding visual reload and ```false``` if detaching.
 * getNewVisualReload() - Returns event's new visual reload.

## *WeaponPickupEvent* ##
 * setCancelled() - Sets event's cancellation state.
 * isCancelled() - Returns event's cancellation state.
 * getWeaponTitle() - Returns event's weapon's weapon title.
 * getPlayer() - Returns event's player.
 * getItemStack() - Returns event's weapon as itemstack.

# *List Of Trails* #

Note: This is trail list for 1.11.  

```
CLOUD
COLOURED_DUST (Can be used with particleColor)
CRIT
ENDER_SIGNAL
EXPLOSION
EXPLOSION_HUGE
EXPLOSION_LARGE
FIREWORKS_SPARK
FLAME
FLYING_GLYPH
FOOTSTEP
HAPPY_VILLAGER
HEART
INSTANT_SPELL
LARGE_SMOKE
LAVA_POP
LAVADRIP
MAGIC_CRIT
MOBSPAWNER_FLAMES
NOTE
PARTICLE_SMOKE
PORTAL
POTION_BREAK
POTION_SWIRL (Can be used with particleColor)
POTION_SWIRL_TRANSPARENT (Can be used with particleColor)
SLIME
SMALL_SMOKE
SMOKE
SNOW_SHOVEL
SNOWBALL_BREAK
SPELL
SPLASH
VILLAGER_THUNDERCLOUD
VOID_FOG
WATERDRIP
WITCH_MAGIC
```

# *List Of Entity Types* #

Note: This is entity type list for 1.11.  

```
BAT
BLAZE
CAVE_SPIDER
CHICKEN
COW
CREEPER
DONKEY
ELDER_GUARDIAN
ENDER_DRAGON
ENDERMAN
ENDERMITE
EVOKER
GHAST
GIANT
GUARDIAN
HORSE
HUSK
LLAMA
LLAMA_SPIT
MAGMA_CUBE
MULE 
MUSHROOM_COW 
OCELOT
PIG
PIG_ZOMBIE
POLAR_BEAR
RABBIT
SHEEP
SHULKER
SILVERFISH
SKELETON
SKELETON_HORSE
SLIME
SNOWMAN
SPIDER
SQUID
STRAY
VEX
VILLAGER
VINDICATOR
WITCH
WITHER
WITHER_SKELETON
WOLF
ZOMBIE
ZOMBIE_HORSE
ZOMBIE_VILLAGER
```

# *List Of Modules* #

Note: This is just an list of every module CrackShotPlus can have in ```weapons``` folder. This list doesn't contain anything from ```attachments```, ```otherconfig```, ```skins```, ```trails``` or ```visualreload``` folders. Only from ```weapons``` folder. This isn't always up-to-date.  

```
WeaponName:
    Attachment:
        Disable_Using_CS_Attachment_Without_CSP_Attachment: <Boolean>
        Unable_To_Change_To_CS_Attachment_Message: <String>
        Add_Attachment_GUI_Name: <String>
        Detach_Attachment_GUI_Name: <String>
        Attachments: <String>,<etc.>
        Maxium_Amount_Of_Attachments: <Integer>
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
    Held:
        Custom_Held_Sound: <String>-<Double>-<Double>,<etc.>
        Weapon_Weight: <Double>
        Hide_Attributes: <Boolean>
        Update_Lore:
        - <String>
        - <etc.>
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
    Skin:
        GUI_Name: <String>
        Default_Skin: <String>
        Skins: <String>,<etc.>
        Change_Trail: <Boolean>
        Change_Visual_Reload: <Boolean>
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