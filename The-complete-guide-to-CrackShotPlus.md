# Modules #
* [Attachment](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#attachment)
* [Damage](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#damage)
* [Shoot](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#shoot)
* [Scope](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#scope)
* [Hit Block](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#hit-block)
* [Reload](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#reload)
* [Held](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#held)
* [Explode](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#explode)
* [Kill](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#kill)
* [Skin](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#skin)
* [Variables](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus/#variables)

# Other #
* [Frequently Asked Questions](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus#frequently-asked-questions)
* [Permissions](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus#permissions)
* [CrackShotPlus API](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus#crackshotplus-api)
* [List Of Trails](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus#list-of-trails)
* [List Of Entity Types](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus#list-of-entity-types)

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

#### Features ####

There are some features which doesn't work in 1.8.  
 * Resource Pack
 * Skins

# *Frequently Asked Questions* #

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

CrackShotPlus's resource pack is inside CrackShotPlus.jar. It generates itself into CrackShotPlus folder if ```Generate_Resource_Pack``` is ```true``` in ```config.yml```.  

# *Permissions* #

Suggested to add permissions like this:

 * **Admin**: ```csp.reload``` permissions.
 * **VIP**: ```csp.visualreload.(visualReloadName)``` and/or ```csp.visualreload.all```, ```csp.trail.(trailName)``` and/or ```csp.trail.all``` and ```csp.skin.(skinName)``` and/or ```csp.skin.all```.
 * **Everyone**: ```csp.use.(weaponName)``` and/or ```csp.use.all```, ```csp.attachment.(attachmentName)``` and/or ```csp.attachment.all``` and ```csp.ammo.all``` and/or ```csp.ammo.(weaponName)```.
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

# *List Of Trails* #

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