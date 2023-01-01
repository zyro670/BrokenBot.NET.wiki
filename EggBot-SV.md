
EggBotSV Setup:

Requirements:
- Box 1 Slot 1 must be empty, this bot will delete any PK9 data in there.
- Start with your character facing to or away from the basket with the table in front of your character.

![image](https://i.imgur.com/FkVtKgG.png)

Setup: 

- `EatFirst`: Set to true if you want to make a sandwich before waiting for eggs.
- `Item1DUP/Item2DUP/Item3DUP`: Set to true if you NEED to press DUP for a specific item when making a sandwich. Default values will make a Egg Power Lv3 sandwich with 1 Lettuce, 1 Salty Mystica, and 1 Sweet Mystica. Ensure you have those in your bag.
- `HoldUpToIngredients`: Duration to scroll up to the lettuce. Default timing is 700ms. Seems to vary on some Switches.
- `OneInOneHundredOnly`: Set to true if you are hunting for a 3 Segment Dunsparce.
- Make sure the rest of your conditions are set under `StopConditions`. (Ex: ShinyTarget - AnyShiny)

-----