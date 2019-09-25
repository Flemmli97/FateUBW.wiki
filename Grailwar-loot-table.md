Edit the file in the config folder named grail.json to change possible rewards for winning a grail war.

The format is as following using the example:

    {
        "[Loot-Pool-Name]": [
            {
                "type": "XP",
                "min": 500,
                "max": 1000
            },
            {
                "type": "ITEM",
                "min": 16,
                "max": 64,
                "item": "minecraft:xp_bottle",
                "chance":0.7
            }
        ]
    }

"Loot-Pool-Name": Json array with the loot pools name. In this case "Experience". Contains the actual loots as json objects.

"type": Possible type include XP/ITEM/SERVANT/ASTRALSORCERY/THAUMCRAFT/BOTANIA/BLOODMAGIC. 

SERVANT allows you to keep your servant (WIP ATM).

ASTRALSORCERY gives you a free perk point.

THAUMCRAFT/BOTANIA/BLOODMAGIC are WIP.

"chance": Chance as float for the loot to be given. If not defined its 1.

***

For ITEM:

"min": Minimum of items given

"max: Maximum of items given

"item": The item given

"meta": Metadata of the item. Default: 0

"nbt": NBT of the item. 

***


For XP:

"min": Minimum of xp given

"max: Maximum of xp given