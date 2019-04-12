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
* [List Of Trails (effect)](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus#list-of-effects)
* [List Of Trails (particle)](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus#list-of-particles)
* [List Of Entity Types](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus#list-of-entity-types)
* [List Of Potion Effect Types](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus#list-of-potion-effect-types)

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
Resource pack is free and its included inside CrackShotPlus.jar. If you want the resource pack only you can just ask it from DeeCaaD. Resource pack is made by Nullblox.  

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
 * **csp.use.(weaponName/all)**
   * Being able to use weapon's features.
 * **csp.attachment.(attachmentName/all)**
   * Being able to add attachments for weapon.
 * **csp.ammo.(weaponName/all)**
   * Being able to remove ammo for weapon.
 * **csp.visualreload.(visualReloadName/all)**
   * Being able to change visual reload and use current one.
   * Note: If player doesn't have permissions for visual reload he will have ```Default_Visual_Reload``` visual reload.
 * **csp.trail.(trailName/all)**
   * Being able to change trail and use current one.
   * Note: If player doesn't have permissions for trail he will have ```Default_Trail``` trail.
 * **csp.skin.(skinName/all)**
   * Being able to change skin and use current one.
   * Note: If player doesn't have permissions for skin he will have ```Default_Skin``` skin.
 * **csp.see.killfeed**
   * Being able to see killfeed.

# *CrackShotPlus API* #
```
CSPapi csp = new CSPapi();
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
 * ```setWeaponAmmoAmount(ItemStack gun, int amount)``` - Returns weapon with changed amount of ammo as itemstack. **DOES NOT WORK FOR DUALWIELDED WEAPONS**
 * ```getAttachmentsForWeapon(String WeaponTitle)``` - Returns all configured attachments for weapon as string list. Null if not found.
 * ```getRandomAttachmentForWeapon(String WeaponTitle, Random Random)``` - Returns random attachment from weapon's configured attachments. Null if not found.
 * ```getSkinsForWeapon(String weaponName)``` - Returns all configured skins for weapon as string list. Null if not found.
 * ```getRandomSkinForWeapon(String WeaponTitle, Random Random)``` - Returns random skin from weapon's configured skins. Null if not found.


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

# *List Of Effects* #

Note: This is trail list for 1.11.  
Note: Effects can be used in any version and can be enabled by changing ```Use_To_Spawn_Trails``` in ```basic.yml``` to  ```EFFECT```. Effects doesn't contain newest particles in minecraft.  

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
POTION_SWIRL
POTION_SWIRL_TRANSPARENT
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

# *List Of Particles* #

Note: This is trail list for 1.12.  
Note: Particles can be used in 1.9 and above and can be enabled by changing ```Use_To_Spawn_Trails``` in ```basic.yml``` to  ```PARTICLE```  

```
BARRIER 
BLOCK_DUST 
CLOUD 
CRIT 
CRIT_MAGIC 
DAMAGE_INDICATOR 
DRAGON_BREATH 
DRIP_LAVA 
DRIP_WATER 
ENCHANTMENT_TABLE 
END_ROD 
EXPLOSION_HUGE 
EXPLOSION_LARGE 
EXPLOSION_NORMAL 
FALLING_DUST 
FIREWORKS_SPARK 
FLAME 
FOOTSTEP 
HEART 
LAVA 
MOB_APPEARANCE 
NOTE 
PORTAL 
REDSTONE (Can be used with particleColor)
SLIME 
SMOKE_LARGE 
SMOKE_NORMAL 
SNOW_SHOVEL 
SNOWBALL 
SPELL 
SPELL_INSTANT 
SPELL_MOB 
SPELL_MOB_AMBIENT 
SPELL_WITCH 
SPIT 
SUSPENDED 
SUSPENDED_DEPTH 
SWEEP_ATTACK 
TOWN_AURA 
VILLAGER_ANGRY 
VILLAGER_HAPPY 
WATER_DROP 
WATER_WAKE 
```

# *List Of Entity Types* #

Note: This is entity type list for 1.12.

```
BAT 
BLAZE 
CAVE_SPIDER 
CHICKEN 
COMPLEX_PART 
COW 
CREEPER 
DONKEY 
ELDER_GUARDIAN 
ENDER_CRYSTAL 
ENDER_DRAGON 
ENDERMAN 
ENDERMITE 
EVOKER 
EVOKER_FANGS 
GHAST 
GIANT 
GUARDIAN 
HORSE 
HUSK 
ILLUSIONER 
IRON_GOLEM 
LLAMA 
LLAMA_SPIT 
MAGMA_CUBE 
MINECART 
MINECART_CHEST 
MINECART_COMMAND 
MINECART_FURNACE 
MINECART_HOPPER 
MINECART_MOB_SPAWNER 
MINECART_TNT 
MULE 
MUSHROOM_COW 
OCELOT 
PARROT 
PIG 
PIG_ZOMBIE 
PLAYER 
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
WEATHER 
WITCH 
WITHER 
WITHER_SKELETON 
WITHER_SKULL
WOLF 
ZOMBIE 
ZOMBIE_HORSE 
ZOMBIE_VILLAGER 
```

# *List Of Potion Effect Types* #

Note: This is potion effect type list for 1.12.

```
ABSORPTION
BLINDNESS
CONFUSION
DAMAGE_RESISTANCE
FAST_DIGGING
FIRE_RESISTANCE
GLOWING
HARM
HEAL
HEALTH_BOOST
HUNGER
INCREASE_DAMAGE
INVISIBILITY
JUMP
LEVITATION
LUCK
NIGHT_VISION
POISON
REGENERATION
SATURATION
SLOW
SLOW_DIGGING
SPEED
UNLUCK
WATER_BREATHING
WEAKNESS
WITHER
```