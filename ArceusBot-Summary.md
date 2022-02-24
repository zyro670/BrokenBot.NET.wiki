**ArceusBot**
-----
Bot Types:
- `Outbreak Hunter`: Automated entering/exiting town until a desired Species Outbreak is present
- `SeedAdvancer`: Automated advances for RNGing encounters
- `PlayerCoordScan`: Grabs and autofill player coordinates
- `StaticAlphaScan`: Scans all the Alpha Pokémon in the current map and return results specified
- `TimeAdvancer`: Advances time to replace camping to respawn Pokemon
- `DistortionSpammer`: Spams distortions

-----

- Uses `Invincible Trainer` cheat so your player does not faint from attacks or falling while performing advances
- Works in tandem with [Lincoln-LM's](https://github.com/Lincoln-LM) [LiveMap](https://github.com/Lincoln-LM/PLA-Live-Map) for easy automated shiny hunting

**If you wish to scan `ALL` Pokémon on the map, it is better to use the `LiveMap`.**

-----

To perform `Outbreak Hunter`:

Bot Setup:
- Set the `ScanLocation` to the desired map you want to enter/exit.

**If you want to use Teleportation, toggle `TeleportToHunt` as `True` under `SpecialConditions`, otherwise leave false. If false you need to ensure `Wyrdeer` is the mount currently set when in a map. The bot will _dash_ to exit out of the map. Increase `HoldBMs` if the default time is not long enough.**

- In game talk to the guard and hover your cursor over the desired map, then press B to back out into the overworld.
- Set your `SpeciesToHunt` under `Special Conditions Settings` Ex: Eevee Braviary Rotom.
**When a match is found the bot will clear the `SpeciesToHunt` section and set it to the species found.**
- Rotate the camera so that you are facing the camera/the guard's back is visible.
- Hit start and bot will stop once a desired species is present.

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