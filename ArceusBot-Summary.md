**ArceusBot**
-----
Bot Types:
- `Outbreak Hunter`: Automated entering/exiting town until a desired Species Outbreak is present.
- `MMOHunter`: Automated entering/exiting town until a desired Species from a MMO is present. Scans the map for all encounters and checks for Shiny or Alpha Shiny.
- `SeedAdvancer`: Automated advances for RNGing encounters.
- `TimeAdvancer`: Advances time to replace camping to respawn Pokemon.
- `StaticAlphaScan`: Scans all the Alpha Pokémon in the current map and return results specified.
- `DistortionSpammer`: Spams distortions.
- `DistortionReader`: Scans the map for rare spawns only.
- `PlayerCoordScan`: Grabs and autofill player coordinates.

-----

- Uses `Invincible Trainer` cheat so your player does not faint from attacks or falling while performing advances
- Works in tandem with [Lincoln-LM's](https://github.com/Lincoln-LM) [LiveMap](https://github.com/Lincoln-LM/PLA-Live-Map) for easy automated shiny hunting

**If you wish to scan `ALL` Pokémon on the map, it is better to use the `LiveMap`.**

-----

To perform `Outbreak Hunter` or `MMO Hunter`:

Bot Setup:
- Set the `ScanLocation` to the desired map you want to enter/exit.

**If you want to use Teleportation, toggle `TeleportToHunt` as `True` under `SpecialConditions`, otherwise leave false. If false you need to ensure `Wyrdeer` is the mount currently set when in a map. The bot will _dash_ to exit out of the map. Increase `HoldBMs` if the default time is not long enough.**

- In game talk to the guard and hover your cursor over the desired map, then press B to back out into the overworld.
- Set your `SpeciesToHunt` separated by commas. Ex: Eevee,Turtwig,Rotom
- If hunting for MMOs, under `Special Conditions` toggle MMOAlphaShinyOnly if you only want to search for an alpha shiny.

Note: MMOHunter currently only scans the first 4 spawns and the respawns. It does not account for possible bonus rounds yet. If you only want to search for and STOP on a species, toggle `HuntAndScan` to true under `Special Conditions`

![image](https://user-images.githubusercontent.com/62817135/155654358-28a8bbf5-2f8d-49aa-ac9b-111f0b9fdc71.png)

**When a match is found the bot will clear the `SpeciesToHunt` section and set it to the species found.**
- Rotate the camera so that you are facing the camera/the guard's back is visible.
- Hit start and bot will stop once a desired species is present.

Additional MMO Hunter Notes: If a shiny is found the bot will enter their coordinates and wait for you to type **$continue** then teleport you to their location. If you have more than one shiny found, it will take the coordinates of the last found shiny.

-----

To perform `StaticAlphaScan`:

Bot Setup:
- Set `Scan Location` to the appropriate map
- Stand in the map you wish to hunt in.
- When DUP menu is open it should be on the Save Game tab.
- When map is open with the Minus (-) button the cursor should be hovered over this map.
- Start the bot in the overworld.

**Under `StaticAlphaScanConditions`**
- Set `MaxAdvancesToSearch` (ex: If set to 50, will search for a shiny within 50 advances).
- If you have a specific IV spread in mind, fill it out under `SearchForIVs`. Otherwise leave this empty.
- Set how many shiny rolls to do (ex: 2 if you have Research Level 10 for a specific encounter).
- Set `InItSpawn` to true if you just entered the map and did not physically spawn any Pokémon.
- Toggle `SpawnIsStaticAlpha` to True if searching with `StaticAlphaScan`, otherwise leave false.
- Start the bot in the overworld of the map you are on.
- The bot will automate entering and leaving the area until a match is found. Then you may proceed below.
- If you have a match that fits your parameters, you will see results like below:

![image](https://user-images.githubusercontent.com/80290936/153784792-e8f11122-526e-46c1-a86f-ed5c217ffffc.png)

When you are done with both tasks above:
- Set `BotType` to `SeedAdvancer`.
- Set `Advances` to the amount given. The bot will stop if it enters battle with a shiny, so you do not need to worry about overshooting.
- You can then use [LiveMap](https://github.com/Lincoln-LM/PLA-Live-Map) to teleport to that specific SpawnerID.
- Once again set `BotType` to `PlayerCoordScan` and `AutoFillCoords` to `SpawnZone` to grab your coordinates for the Spawn.
- Knockout the present encounter, head back to camp, rest until nightfall.
- Start the bot.

-----

Setup before starting the advancer:
- Ensure menu is on the `Save Game` section if `DUP` is pressed. The bot will save the game after every knockout.
- Ensure your X menu is on your battle fighter.

**Note: To ensure a smooth and quicker battling experience, your battle fighter should be able to knockout the encounter with the first move as the bot will mash A until out of battle. Preferably a tanky, Level 100 Pokémon with a strong first move is the best option. Currently no logic to handle your Pokémon fainting.**

When the steps above are done:
- Set `BotType` to `SeedAdvancer` and hit start.
- Bot will teleport to and from the CampZone to the SpawnZone to knockout the encounter at that location until desired advances have been met.

-----

To perform `TimeAdvancer`:

Notes: This mode uses `InvincibleTrainer` and `PP Never Decreases` cheats in order to do a large number of advances.

**Important: This will cause your game to display a lot of distorted colors while the game is trying to catch up to what you have done. It will correct itself eventually, or restart the game to have it return to normal.**

- Teleport to the location of your desired spawn using the `LiveMap`.
- Set BotType to `PlayerCoordScan` first and `AutoFillCoords to `SpawnZone`.
- Run the bot to fill in the spawn coords.
- Ensure `X` menu is on the desired Pokémon you will use to fight.
- Ensure `DUP` menu is hovered over the `SaveGame` tab when it is opened, bot will save the game every 50 advances in case of a game crash.
- If the spawn is one of the 100% static Alphas, set `SpawnIsStaticAlpha` to true under `AlphaScanConditions`.
- Set number of advances to do. The bot will stop when it is in battle with any shiny, so you do not need to worry about overshooting the advances.
- Knockout/Catch/Despawn the present encounter, sleep to Morning/Nightfall whichever is opposite of what current time is, tp back to spawn zone.
- Start the bot.

**Note: To ensure a smooth and quicker battling experience, your battle fighter should be able to knockout the encounter with the first move as the bot will mash A until out of battle. Preferably a tanky, Level 100 Pokémon with a strong first move is the best option. Currently no logic to handle your Pokémon fainting.**

-----

To perform `DistortionSpammer`

Note: Uses `Instant Distortion` cheat

- Stand in your desired map
- Set `WaitTimeDistortion` to how many minutes to wait before ending current and spawning a new distortion.
- Restart bot if a distortion doesn't appear properly the first time.

**Currently has no shiny or in battle checks. Literally just spams distortions after X amount of time.**

-----

To perform `DistortionReader`

**This mode only scans for the RARE spawns of each location.**

- Stand in a desired map and set the `ScanLocation` to this map.
- Set your `Shiny Rolls`.
- Set your `SpeciesToHunt` separated by commas or leave blank.
- If you only want to hunt for `Alphas`, toggle `DistortionAlphaOnly` to true under `Special Conditions`

![image](https://user-images.githubusercontent.com/62817135/155654483-1daa164e-809d-4a5d-b906-f59f0489a673.png)

- Additionally you can paste a discord channel to post an embed with the encounter you find. Type `$ae` or `$arceusembed` in a discord channel the bot acknowledges

![image](https://user-images.githubusercontent.com/62817135/155654291-6e2d2785-315f-40fd-94fa-8f127a4f5094.png)

- Save the game then start the bot. 
- When a match is found the bot will pause, allowing you to decide if you wish to keep it or not. If the match is not desired, type `$toss` and it will ignore the match and continue the routine.
- Take note of the location of the match, as you will need to wait for a distortion to spawn there in order to find the shiny encounter. It will not spawn in a different location.
