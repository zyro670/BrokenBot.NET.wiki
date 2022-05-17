**ArceusBot**
-----
Bot Types:
- [Massive Mass Outbreak Hunter Bot](https://github.com/zyro670/NotForkBot.NET/wiki/1.-Massive-Mass-Outbreak-Bot): Automated entering/exiting town until a desired Species Outbreak is present. Permutation of paths also possible thanks to [PermuteMMO](https://github.com/kwsch/PermuteMMO).
- [StaticAlphaScanBot](https://github.com/zyro670/NotForkBot.NET/wiki/2.-Static-Alpha-Scan): Scans all the Static Alpha Pokémon in the current map and return results specified.
- [SeedAdvancerBot](https://github.com/zyro670/NotForkBot.NET/wiki/3.-Seed-Advancer-&-Time-Seed-Advancer): Automated advances for RNGing encounters.
- [DistortionBot](https://github.com/zyro670/NotForkBot.NET/wiki/4.-Distortion-Bot): Spams distortions.
- [MultiSpawnerPathing](https://github.com/zyro670/NotForkBot.NET/wiki/5.-MultiSpawner-Pathing): Permutations for various MultiSpawner RNG.
- `PlayerCoordScan`: Grabs and autofill player coordinates.

-----

_Important Note_: Automatic build currently does not build x64 and x86 folders that contain the Interop.dlls needed to run other aspects of this fork. You can download the automatic build of ForkBot.NET [here](https://dev.azure.com/koigithub3088/SysBot_KoiFork/_build/results?buildId=404&view=artifacts&pathAsName=false&type=publishedArtifacts) then copy the x64 and x86 folders over.

- Works in tandem with [Lincoln-LM's](https://github.com/Lincoln-LM) [LiveMap](https://github.com/Lincoln-LM/PLA-Live-Map) for easy automated shiny hunting

**If you wish to scan `ALL` Pokémon on the map, it is better to use the `LiveMap`.**

-----

- For each bot you can paste a discord channel to post an embed with the encounter you find under `ArceusEmbedChannels`. Type `$ae` or `$arceusembed` in a discord channel the bot acknowledges.

![image](https://user-images.githubusercontent.com/62817135/155654291-6e2d2785-315f-40fd-94fa-8f127a4f5094.png)

If you do not want to set up a discord bot, you can see logs of your shinies in the `Results` tab. Continue and Toss buttons have been added as well.

![image](https://user-images.githubusercontent.com/62817135/158381735-b2758ed4-41d1-417b-8b6c-5dca0435e8ba.png)

![image](https://user-images.githubusercontent.com/62817135/158714641-8824e4dd-298f-4394-9ad8-fd06a096ac43.png)


-----

Special Thanks:
- Lincoln-LM for initial RNG logic on PLA release
- SantaCrab2 for initial RNG logic implementation into C#
- Capitalism for initial Distortion logic
- Kurt and Anubis for PermuteMMO & EtumrepMMO
- Mysticial for the PLA_SeedFinder magic
- Koi for always assisting with optimizations and refactoring
- Elvis for stress testing and reporting bugs