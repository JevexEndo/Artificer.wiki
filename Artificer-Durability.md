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

First, select the inventory slot you would like to update using the following command and replacing "Slot ID" with whichever item slot you wish to update using the image below as a reference: `/scoreboard players set $slot du.custom "Slot ID"`

**Note:** Since the player's Selected Item is not an inventory slot, I have assigned it to 106 to mirror the offhand slot at -106.

![](https://static.wikia.nocookie.net/minecraft_gamepedia/images/b/b2/Items_slot_number.png/revision/latest?cb=20170708121246)

Once you have selected an inventory slot to update, run the following function to update the item in that slot: `/function artificer_durability:custom/update_durability`

If you would like to be able to update items without the need to re-enter the slot number, there is a setting that can be configured. Simply set Keep Settings to true by running the following command: `/scoreboard players set $keep_settings du.custom 1` If you would then like to disable this feature, simply reset Keep Settings to zero: `/scoreboard players set $keep_settings du.custom 0`

# Advanced Settings
These settings have been created to give the user full control over item durability. If there are any features you would like to have included, please open a new issue and make a feature request.

## Variables
The following is a list of available scoreboard variables and how to use them. Once variables are configured, use the following function to execute the operations: `/function artificer_durability:custom/update_durability`

### Slot
Select the inventory slot you wish to modify from the following valid inputs:

* `0 - 8` | Hotbar
* `9 - 35` | Inventory
* `100 - 103` | Armor
* `106` | Mainhand
* `-106` | Offhand

**Example** - Select Offhand Slot:

`/scoreboard players set $slot du.custom -106`

***

### Durability Max
Sets the maximum amount of custom durability an item can have. This value must be one or greater. Updating this value will not change an item's durability unless the item's durability would exceed the new maximum amount, in which case the durability of the item will be decreased to match the new maximum allowed value.

**Example** - Set Maximum Durability to 1024:

`/scoreboard players set $durability_max 1024`

***

### Durability
By default, this is the amount of durability you wish to add or remove from an item. Any input value is valid. If item durability would be zero or below after applying, the selected item will be automatically broken. If item durability would exceed the item's maximum durability value, item durability will be set to its maximum value instead.

Alternatively, this value can be used to set the exact durability value you want an item to have if you enable the "True Durability" setting.

If this function would damage an item that is enchanted with unbreaking, it will reduce the damage applied to the item according to the vanilla unbreaking calculations used for non-armor items. This feature can be disabled with the "True Damage" setting if you want to deal the exact amount of damage specified.

* `..-1` | Damage Item
* `1..` | Repair Item
* `0` | Do not modify Durability

**Example** - Decrease Item Durability by One:

`/scoreboard players set $durability du.custom -1`

***

### True Durability
When enabled, this sets item durability equal to the value specified by the "Durability" variable. The only valid inputs for this setting are 0 or 1.

* `0` | True Durability Disabled
* `1` | True Durability Enabled

**Example** - Set Item Durability to One:

`/scoreboard players set $durability du.custom 1`

`/scoreboard players set $true_durability du.custom 1`

***

### Full Repair
When enabled, this completely repairs an item's durability. The only valid inputs for this setting are 0 or 1.

* `0` | Full Repair Disabled
* `1` | Full Repair Enabled

**Example** - Fully Repair Item:

`/scoreboard players set $full_repair du.custom 1`

***

### Keep Settings
By default, each time the Durability Update function is run, it clears variables to reset them to a default state to help prevent unintended interactions between operations. If you would like to keep the current settings, however, enabling this feature will prevent the system from automatically resetting your variables. The only valid inputs for this setting are 0 or 1.

* `0` | Keep Settings Disabled
* `1` | Keep Settings Enabled

**Example** - Enable Keep Settings:

`/scoreboard players set $keep_settings du.custom 1`

## Order of Operations
The above settings are designed to interact as best as possible to allow for highly customizable update operations. The following is the effective order in which the datapack should operate and an example of how this information could be used.

* Slot
* Max Durability
* Full Repair
* Durability (True Damage / True Durability)
* Keep Settings

### Examples

**Example 1** - Increase Max Durability and Fully Repair Item on Feet:
> **Starting Item:** Iron Boots [Durability:100, Max Durability:150]
>
> **Ending Item:** Iron Boots [Durability:200, Max Durability:200]
>
> `/scoreboard players set $slot du.custom 100`
>
> `/scoreboard players set $durability_max du.custom 200`
>
> `/scoreboard players set $full_repair du.custom 1`
>
> `/function artificer_durability:custom/update_durability`

**Example 2** - Set Selected Item Durability to 20 below Max:
> **Starting Item:** Iron Sword [Durability:70, Max Durability:100]
>
> **Ending Item:** Iron Sword [Durability:80, Max Durability:100]
>
> `/scoreboard players set $slot du.custom 106`
>
> `/scoreboard players set $durability du.custom -20`
>
> `/scoreboard players set $true_damage du.custom 1`
>
> `/scoreboard players set $full_repair du.custom 1`
>
> `/function artificer_durability:custom/update_durability`

**Example 3** - Set Held Item to 80% Durability:
> **Starting Item:** Diamond Sword [Durability:1561, Max Durability:1561]
>
> **Ending Item:** Diamond Sword [Durability:1248, Max Durability:1561]
>
> `/scoreboard objectives add ex.temp dummy`
>
> `/execute as @s store result score $durability du.custom run data get entity @s SelectedItem.tag.Durability.CustomMax`
>
> `/scoreboard players set $temp_0 ex.temp 80`
>
> `/scoreboard players operation $durability du.custom *= $temp_0 ex.temp`
>
> `/scoreboard players set $temp_0 ex.temp 100`
>
> `/scoreboard players operation $durability du.custom /= $temp_0 ex.temp`
>
> `/scoreboard players set $slot du.custom 106`
>
> `/scoreboard players set $true_durability du.custom 1`
>
> `/function artificer_durability:custom/update_durability`

