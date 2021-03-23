# Purpose
**Artificer - Durability** is a custom module designed to allow for more flexibility when designing and creating items. In a standard case, this module shows the durability value of all items in lore to avoid the need to turn on Advanced Tooltips to get said information.

This module also allows for items to be given a custom maximum durability value to provide finer control over game balance. Furthermore, it allows low durability items such as dyed leather armor to be used late-game as a custom armor set without needing to use either the unbreaking enchantment or unbreakable modifier to make it last.

The real ability of the module, however, lies in the ability to easily control the durability value of any item in the player's inventory, including items that typically do not have a durability value such as buckets. As a result, custom items that use a retextured carrot or warped fungus on a stick can have accurate representations of their remaining durability with just a few relatively simple commands.

## Note
Since this feature uses nbt data to function, it is generally recommended to disable the crafting recipe that allows two items to be combined in a crafting table. Otherwise, custom durability limits could potentially be removed from items and thus negatively impact game balance.

# Configuring Items
All items in Vanilla Minecraft are already supported by this datapack and will automatically be configured without the need to add custom nbt tags. If you want an item to have a custom durability value, simply add the nbt data with the following structure replacing "Durability" with your desired durability value and "Max Durability" with the maximum durability you want the item to have: `Durability:{Custom:"Durability",CustomMax:"Max Durability"}`

Example Item:
`/give @p iron_axe{Durability:{Custom:100,CustomMax:150}} 1`

## Updating Item Durability
Once you have a properly tagged item, although the item will now work, its custom durability values will not be shown until the item is updated.
Whenever an item takes durability damage it will automatically update its display, however, a method to manually update an item has also been included.

`/function artificer_durability:custom/update_durability`