A Region is an area that has its own flags and its own properties. Is can also be "owned" by specific players, who will have full access to the Region functionality (such as placing or breaking blocks), while other players that don't "own" the Region will not (so for example they can't break or place anything inside the Region area).

**HOW TO CREATE A REGION**

Get the Region selector if you don't have it already using **/rg**. This will give you the Region selector. You will now have to choose to points to set the corners of the Region. Left click with the Region selector will set the first point, right click will set the second. Once you set the points you can save the Region using **/rg save** or you can edit first before saving. Notice that if you edit the region first you'll have to do **/rg save** when you're done, otherwise the region will not be saved! Let's see now all the informations that are part of a Region.

**POS1**: The first corner of the Region (setted with the Region selector left click).

**POS2**: The second corner of the Region (setted with the Region selector right click).

**DIMENSION**: The dimension the Region is in

**WORLD**: The world name the Region is in

**NAME**: The name of the Region. If not specified during the creation, an automatic generated name will be given to it

**PRIORITY**: The priority of this region in case another region overlaps it. The settings of the region with the highest priority will be applied in that case.

**OWNERS**: The list of players that have full access to the Region. All players (except for who have specific permissions) that are not in this list will have restricted access to the region (depending on the region settings itself)

**GAMEMODE**: The gamemode that all the players entering the region will be. If not set nothing will happen to the actual gamemode of a player entering the region

**TELEPORT**: The location a player will be teleported when using the **/rg teleport** command

**SPAWN**: The location a player will spawn when using the **/rg spawn** command

**COMMANDS**: The list of commands that cannot be done while inside the region

**FLAGS**:Flags are used to specify the Region properties. There are different types of flags and you can see the full list of them and their meant in the [Flags page](https://github.com/JimiIT92/UniverseGuard/wiki/Flags).

If you want more details about the region commands and their use you can check the [Commands page](https://github.com/JimiIT92/UniverseGuard/wiki/Commands)
