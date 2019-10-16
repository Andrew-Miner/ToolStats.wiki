Tool Stats allows you to set up Rewards for reaching certain statistical milestones (e.g. killing your 100th Creeper or mining your 1st Diamond). Rewards can be given in the form of enchantments, experience points, items, and even commands.

## Creating New Rewards
![Rewards Example](https://i.imgur.com/uZxrhwL.png)

Each stat section ("Blocks Destroyed", "Mobs Killed", "Blocks Tilled") has its own list of Rewards and each Tool Group can have as many Rewards as desired. To create a reward you must make a new section in your config underneath the stat section of your choice. This new section must be called "Reward1" if it's the first reward in this stat section, or "Reward2" if it's the second, or "Reward3" if it's the third, etc. 

If you skip a number then Tool Stats will fail to recognize Rewards after that number. E.g. if you have "Reward1", "Reward2", "Reward4", and "Reward5" then Tool Stats will recognize "Reward1" and "Reward2" but not "Reward4" and "Reward5".

## Configuration
Each Reward has multiple options that need to be configured. These options are:

* Enabled

    This option can either be true or false and sets whether or not this reward is active.

* Requirements

    Each reward has a list of requirements that must be met before a player is rewarded. Each item in this list is a block/mob followed by a colon (:) and the stat requirement for that block/mob. For example, if you wanted to reward a player for killing 100 Creepers you would create a Reward and add "Creeper:100" to the Requirements list. This also works for keywords like "Total". E.g. "Total:500" would reward a player after they've mined 500 blocks (or killed 500 mobs depending on the stat section).

* Sound
* Exp Levels
* Exp Points
* Enchantments
* Commands
* Items