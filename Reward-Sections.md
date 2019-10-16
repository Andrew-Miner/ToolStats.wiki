Tool Stats allows you to set up Rewards for reaching certain statistical milestones (e.g. killing your 100th Creeper or mining your 1st Diamond). Rewards can be given in the form of enchantments, experience points, items, and even commands.

## Creating New Rewards
![Rewards Example](https://i.imgur.com/uZxrhwL.png)

Each stat section ("Blocks Destroyed", "Mobs Killed", "Blocks Tilled") has its own list of Rewards and each Tool Group can have as many Rewards as desired. To create a reward you must make a new section in your config underneath the stat section of your choice. This new section must be called "Reward1" if it's the first reward in this stat section, or "Reward2" if it's the second, or "Reward3" if it's the third, etc. 

If you skip a number then Tool Stats will fail to recognize Rewards after that number. E.g. if you have "Reward1", "Reward2", "Reward4", and "Reward5" then Tool Stats will recognize "Reward1" and "Reward2" but not "Reward4" and "Reward5".

## Configuration
![Reward Example With All Options](https://i.imgur.com/8a9Av12.png)
Each Reward has multiple options that need to be configured. These options are:

* **Enabled**

    This option can either be true or false and sets whether or not this reward is active.

* **Requirements**

    Each reward has a list of requirements that must be met before a player is rewarded. Each item in this list is a block/mob followed by a colon (:) and the stat requirement for that block/mob. For example, if you wanted to reward a player for killing 100 Creepers you would create a Reward and add "Creeper:100" to the "Requirements" list. This also works for keywords like "Total". E.g. "Total:500" would reward a player after they've mined 500 blocks (or killed 500 mobs depending on the stat section).

* **Sound**

    This option is the sound that gets played when a player receives this Reward. These sounds can be any Minecraft Sound found on [this page of the Spigot documentation.](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html). Sounds are optional and can be left out of the config.

* **Exp Levels**

    This option is the number of experience levels a player is given when they receive this reward. Exp Levels are optional and can be left out of the config.

* **Exp Points**

    This option is the number of experience points a player is given when they receive this reward. Exp Points are optional and can be left out of this config.

* **Enchantments**

    This section of the Reward determines what enchantments to give to a player and has two subsections: "Ignore Incompatible" and "List". 

    The "Ignore Incompatible" option can either be true or false. When set to false players will receive enchantments even if those enchantments are incompatible with their tool. By default, this option is set to true and can be left out of the config.

    The "List" section is a list of enchantments that are given to the player. Each item on the list is an enchantment name followed by a colon (:) and the level of the enchantment. For example, if you wanted to give the player Mending III you would put "Mending:3" on the "List". Enchantments can be any Minecraft Enchantment found on [this page of the Spigot documentation.](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html)

    Enchantments are optional and can be left out of the config.

* **Commands**

    The "Commands" section is a list of commands that get executed when a player receives this reward. If you want to include the player's name in a command (e.g. "/tell BanditMan Hi") you can use **%player%** as a placeholder for their name (e.g. "/tell %player% Hi"). Commands are optional and can be left out of the config. You can customize the color and style of commands using these [color codes](http://i.imgur.com/qYO7cJB.png) each prefixed by the character '&'.

* **Items**

    The "Items" section is a list of items that are given to the player when they receive this reward. Each entry on this list is an item followed by a colon (:) and a number that determines how much of said item to give to the player. For example, if you wanted to give a player 30 torches you would at "Torch:30" to the "Items" list. Items can be any Minecraft Material found on [this page of the Spigot documentation.](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) Items are optional and can be left out of the config.