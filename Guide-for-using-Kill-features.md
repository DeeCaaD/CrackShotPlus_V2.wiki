```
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
        Killfeed:
            Only_Player_Kills: <Boolean>
            Title: <String>
            Time: <Integer>
```

### StatTrak ###

 * Only_Player_Kill
   * If ```true``` then only player kills will be counted to weapon's StatTrak stats.
   * Note: Use [Update_Lore](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Held-features#update_lore) and #STATTRAK# variable in it to let players see their StatTrak points.
			
### Title_And_Subtitle ###

 * Only_Player_Kill
   * If ```true``` then title and/or subtitle will only be showen if killed is player.
 * Title
   * Determines the title on kill.
   * Note:
     * ```#KILLED#``` is replaced to victim's name.
     * ```#KILLER#``` is replaced to killer's name.
 * Subtitle
   * Determines the subtitle on kill.
   * Note:
     * ```#KILLED#``` is replaced to victim's name.
     * ```#KILLER#``` is replaced to killer's name.
			
### Custom_Sounds ###

 * Shooter_Location
   * Plays custom sound at shooter's location.  
   * Note: ```<Sound>,<Volume>,<Pitch>```  
 * Victim_Location
   * Plays custom sound at victim's location.  
   * Note: ```<Sound>,<Volume>,<Pitch>```  

### Killfeed ###

DOES NOT WORK IN 1.8!  
Note: To see killfeed player needs permission ```csp.see.killfeed```  

 * Only_Player_Kills
   * If ```true``` then killfeed will only be showen if killed is player.
   * Note: Suggested to have this true to prevent unwanted spam.
 * Title
   * Bossbar's title
   * Note: Don't add spaces into title.
    * They're added automatically to make title be as much as it can be in right corner.
   * Note:
     * ```#KILLED#``` is replaced to victim's name.
     * ```#KILLER#``` is replaced to killer's name.
 * Time
   * Time in ticks how long bossbar stays.
   * Note: Recommended to have maxium of ```60``` ticks.