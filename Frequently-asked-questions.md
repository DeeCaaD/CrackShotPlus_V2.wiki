## Do I need CrackShot for this to work? ##

Yes. CrackShotPlus is an addon for CrackShot so you need them both.

## Where do I put CrackShotPlus modules? ##

CrackShotPlus modules goes into CrackShotPlus own folder.
CrackShot modules goes into CrackShot own folder.

## CrackShotPlus fails to load? ##

You don't have CrackShot
   * Install CrackShot

You are running wrong version
   * Make sure you are running right version.

Else you need to contact DeeCaaD in CrackShotPlus discussions.

## CrackShotPlus configurations fails to load? ##

Same reason as in [CrackShot](https://github.com/Shampaggon/CrackShot/wiki/Frequently-Asked-Questions#-the-configuration-fails-to-load-).

## How can I get CrackShotPlus weapons? ##

You can't. They're same weapons as CrackShot weapons. Basically if you add something in CrackShotPlus folder for weapon "Grenade" it will automatically added for CrackShot's "Grenade".

## Where is CrackShotPlus's resource pack? ##

CrackShotPlus's resource pack is inside CrackShotPlus.jar. It generates itself into CrackShotPlus folder if ```Generate_Resource_Pack``` is ```true``` in ```config.yml```.

## What permissions does each thing need? ##

Suggested to add permissions like this:

 * **Admin**: ```csp.reload``` permissions.
 * **VIP**: ```csp.visualreload.(visualReloadName)``` and/or ```csp.visualreload.all```, ```csp.trail.(trailName)``` and/or ```csp.trail.all``` and ```csp.skin.(skinName)``` and/or ```csp.skin.all```.
 * **Everyone**: ```csp.use.(weaponName)``` and/or ```csp.use.all``` and ```csp.attachment.(attachmentName)``` and/or ```csp.attachment.all```.
 * **csp.reload**
  * Reloading CrackShotPlus, getting notification from updates... etc.
 * **csp.use**
  * Being able to use weapon's features.
 * **csp.attachment**
  * Being able to add attachments for weapon.
 * **csp.visualreload**
  * Being able to change visual reload and use current one.
  * Note: If player doesn't have permissions for visual reload he will have ```Default_Visual_Reload``` visual reload.
 * **csp.trail**
  * Being able to change trail and use current one.
  * Note: If player doesn't have permissions for trail he will have ```Default_Trail``` trail.
 * **csp.skin**
  * Being able to change skin and use current one.
  * Note: If player doesn't have permissions for skin he will have ```Default_Skin``` skin.