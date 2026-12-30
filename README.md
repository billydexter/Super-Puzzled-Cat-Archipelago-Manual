# Super Puzzled Cat Archipelago Manual
Archipelago Manual implementation for Super Puzzled Cat.

Be careful, this page has spoilers for the game! I strongly recommend playing the game and clearing it 100% first yourself before looking through this!

# Setup
This manual should be played on a save file that has access to all levels and has all items unlocked. A save file for this game will be put into the releases, which you can put into the path "C:\Users\[Your username]\AppData\Roaming\Super Puzzled Cat\76561198148616910" for Windows. If you care about your current save data for the leftmost file I'd recommend copying your current save file to another directory.

# Manual Rules
When beginning the game, you'll have access to either the Grasslands or the Forest (The two worlds that have accessible locations without any items) and a Hell Level. You're only allowed to access the non-Enlightenment worlds when you find the world unlock item (eg: "Caves Unlock"). 

When you have a world unlocked you can access every level in that world, except for the extra levels that cover two spaces vertically in the level select screen. This includes levels unlocked by stars and all levels in Hell. To access these levels, you need both the world unlock and the level unlock (eg: To access "Haunted", you need both "Grasslands Unlock" and "Haunted Unlock". To access "Heresy", you need both "Hell Unlock" and "Heresy Unlock"). You'll be given access to one random Hell level at the beginning, but the rest of the Hell levels and Hell itself will have to be found.

# Gadgets
All of the gadgets in levels (jetpack, bombs, etc.) can only be used when you have the corresponding item unlocked. You are allowed to access and get checks in levels that have these gadgets in them so long that you don't actually use the gadget (for example, you are able to get the Pink Yarnball in Ghost Fortress even if you don't have Gum).

# Shop Items
Shop items, including the Catshop, the Black Meowrket, and Vending Machine Palettes, can only be turned on when you have the corresponding item in the multiworld, otherwise they'll have to be turned off. Because the Book of Wailing Souls cannot be toggled on and off in the shop and its effect is pretty annoying, I recommend just pretending that it's on when trying to get the Supreme Evil check, and just sending the checks once you get on the ledge in the Gallery instead of actually collecting the book.

# Locations
Locations include all of the non-gadget pickups that you can find within levels, including Pink Yarnballs, Black Yarnballs, Coins, Fishes, Shop Item Unlocks, Stars, Postcards, and Vending Machines. Similar to vanilla, Postcards and Vending Machines count as being found as soon as you collect/interact with them, while everything else only counts when you also collect a Yarnball in that level.

Shop unlock conditions that are achieved by doing something specific in one level (Such as Moonwalk being behind beating Fireworks without being hit) are locations in the multiworld, while currently, shop items that are unlocked by doing something cumulative (Such as Fishing Gear, which is behind finding 25 fish) are not locations because of the manual tracking and the logic complexity.

The End of Time (found by using the Airship on the world map and continuously flying up) does not have a corresponding world and instead is unlocked with the Airship. Because the Duplicat is activated automatically in that level, you do not need the Duplicat item to complete the level.

# Victory Condition

In your yaml, there are the options "total_yarnballs" and "yarnball_percent_to_enlightenment" that determine the victory condition. Once you have collected a percentage of yarnballs defined in "yarnball_percent_to_enlightenment" out of the total yarnballs in the multiworld defined in "total_yarnballs", you are able to access the Enlightenment world. You'll then need to clear through all nine parts of enlightenment, and then you can send the "Achieved Enlightenment" check, which should declare victory for your game.

# Playing the Game
1- Download the .apworld file from the releases page. You can also download the .yaml if you don't want to generate it, and/or the save0.dat file if you want a completed save file. You'll also need a copy of Super Puzzled Cat.

2- Double click on the .apworld file or move it to custom_worlds in the Archipelago directory.

3- Go to the Archipelago Launcher and click "Generate Template Options". You should see a file "Manual_SuperPuzzledCat.yaml" generated in Players -> Templates.

4- Give the host your .apworld and your .yaml.

5- Generate the game by selecting "Generate" on the Archipelago Launcher.

6- If you don't have a Save File ready, copy the save0.dat file to C:\Users\[Your username]\AppData\Roaming\Super Puzzled Cat\76561198148616910 if you are on windows and on steam. Make a copy of your current save0.dat file if you care about it.

7- Open up the Manual Client and connect to the multiworld. You should see all of the options under Super Puzzled Cat after being connected.

8- Open up Super Puzzled Cat through Steam, and you should be good to go!
