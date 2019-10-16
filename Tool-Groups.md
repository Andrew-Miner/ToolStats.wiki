Tool Groups are how Tool Stats understands which tools to track. They consist of 3 main parts: the tools to track, the stats to track, and what rewards to give. When you first load ToolStats the configuration file will have 5 Tool Groups by default. These 5 groups are set up to keep track of all of Minecraft's regular tools and weapons. You can create your own or customize these default groups to your liking.

Each Tool Group can either be located in the config.yml file under the "Tool Groups" section, or a .yml file with the same name as the Tool Group. If you plan on adding a lot of Rewards or you just don't like a cluttered config.yml it's recommended that you move each Tool Group to its own .yml file.

## Registering a Tool Group
![Registering Example](https://i.imgur.com/5ZaNjTR.png)

Tool Stats needs to be told the name of each Tool Group in order to keep track of them. This is because Tool Groups can have any name of your choice. So when you create a new Tool Group you must first register it in Tool Stats configuration file, under the "Tool Group Names" section. Simply put the name of your Tool Group on this list and you're done.

If you register a Tool Group that has not been created yet and start your server Tool Stats will generate the config of your new Tool Group with default values.

## Tool List
![Example](https://i.imgur.com/1tRVpMg.png)

Each group has its own list of tools to track under the "Tools" section. These tools can be any Minecraft material found on [this page of the Spigot documentation](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html). Tools do not have to be unique across Tool Groups. Multiple Tool Groups can track the same tool. For example, by default both the Weapon group and the Axe group track Axes because they are defined as weapons on the Minecraft Wiki.

## Tracking Stats
Tool Groups can track 3 different types of statistics. They are what blocks have been destroyed, what mobs have been killed, and what blocks have been tilled. Each of these types shows up as a different list on the tools lore and each list has its own header/title. Along with the header, there are a few options that are available to be customized:
* **Track Stats**

    This option can either be true or false and sets whether or not a specific stat type is enabled.
* **Header**

    This option sets the title of a specific stat types lore. You can customize the color and style of the header with these [color codes](http://i.imgur.com/qYO7cJB.png) each prefixed by the character '&'.
* **Color**

    This option determines the color of the list of statistics in each tools' lore and serves as a default value for both the header color and the Count Color option. You can customize the color and style using these [color codes](http://i.imgur.com/qYO7cJB.png) each prefixed by the character '&'.
* **Count Color**

    This option is the color of the actual statistical value in each tools' lore. You can customize the color and style using these [color codes](http://i.imgur.com/qYO7cJB.png) each prefixed by the character '&'.
* **Update Preexisting Tools**

    This option determines whether or not tools that are missing tracking data should be kept track of. A tool could be missing data for a number of reasons. For example, tools that are created before you install Tool Stats onto your server won't have any tracking data. **This option is set to true by default and therefore doesn't need to be included in your config.**

#### Tracking Blocks Destroyed
![Blocks Destroyed Config Example](https://i.imgur.com/VwgyXuX.png)

In order to track what blocks a tool has destroyed, you must add the "Blocks Destroyed" section to your Tool Group's config (see image above). The "Blocks Destroyed" section includes a list called "Materials". This list is where you put the blocks you want to track. These blocks can be any Minecraft material found on [this page of the Spigot documentation](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).

In addition to tracking blocks, the "Blocks Destroyed" section can also track the **total number of blocks destroyed** and the **number of blocks destroyed that are not already being tracked**. In order to track these two statistics you just have to add **"Total"** and **"Other"** to your "Materials" list.

#### Tracking Mobs Killed
![Mobs Killed Config Example](https://i.imgur.com/5hCgMv7.png)

In order to track what mobs a tool has killed, you must add the "Mobs Killed" section to your Tool Group's config (see image above). The "Mobs Killed" section includes a list called "Entity Types". This list is where you put the mobs you want to track. These mobs can be any Minecraft EntityType found on [this page of the Spigot documentation](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html).

In addition to tracking specific mobs, the "Mobs Killed" section can also track the **number of players killed**, the **number of hostile mobs killed**, the **number of Animals killed**, and the **total number of entities killed**. In order to track these statistics you just have to add **"Player"**, **"Hostile"**, **"Animal"**, and **"Total"** to your "Entity Types" list, respectively.

#### Tracking Blocks Tilled
![Blocks Tilled Config Example](https://i.imgur.com/wz5j9HK.png)

In order to track what blocks a tool has tilled, you must add the "Blocks Tilled" section to your Tool Group's config (see image above). The "Blocks Tilled" section includes a list called "Materials". This list is where you put the blocks you want to track. These blocks can be any Minecraft material found on [this page of the Spigot documentation](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).

In addition to tracking blocks, the "Blocks Tilled" section can also track the **total number of blocks tilled** by adding the word **"Total"** to the "Materials" list.

**Note:** If you add blocks that cannot be tilled to the Materials list then a player can right-click that block as much as they want in order to increase their tool's statistics.