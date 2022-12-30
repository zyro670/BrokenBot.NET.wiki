
[Wiki for EggBotSV](https://github.com/zyro670/PokeViewer.NET/wiki/Scarlet-&-Violet-Egg-Bot)

-----

RaidBot SVSetup:

- You need to be using [Koi's fork of SysBot.Base](https://github.com/Koi-3088/sys-usb-botbase) to able to get screenshots via in-game.
- Stand in front of your raid crystal and save.
- In game Options make sure Give Nicknames is Off. Just incase if it catches the mon instead of backing out from catching.
- Enter raid description, title, and footer as you like.
- Enter EmbedChannelIDs to allow the bot to post embeds for Raid Hosting.
- Set Raid Species for a thumbnail in the embed. (Don't have the raid mon pointer yet so have to do it this way)
- TimeToWaitPerSlot: Set this low if your raids fill within 30s. It waits the amount you set here * 3.
- Code the raid to true if you want a coded raid.
- MaxJoinsPerRaid: If 0 will be ignored, otherwise will autoban people that go beyond the max joins limit.
- Rollback Time to prevent day from changing.
- Rollback Time after X many raids.
- TimeToScrollDownForRollover: For this you want to OVERSHOOT the Date/Time setting. Once it overshoots it will click DUP twice. From my testing 800 is for Lites, 950 for OLEDs, and 920 for V1s. Time will vary for everyone.
- Start bot.
- To ban naughty raiders from participating, paste their ID in the BannedRaiders collection. Can add their OT under NAME or any notes for yourself.

![image](https://user-images.githubusercontent.com/62817135/209497400-d6d8cd71-040f-4a4b-8930-ff60f3acb17f.png)

-----

**TODO:**
- Read Raid Boss and Player PK9s
- Find offset for when we can Terastallize to make raid battle less dumb
- Add Win/Loss detection/logging