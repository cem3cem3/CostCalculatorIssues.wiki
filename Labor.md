## Labor/Upgrade Module

![Upgrade Module Node](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/nodes/Module%20Node.png)

The upgrade module node represents a crafting table module that can provide efficiencies to tables. 

It has a module property to set the upgrade module.

Besides simply outputting efficiency data, it also has an input for a Labor/Player node to take into account player specific efficiencies.



## Labor/Player Module

![Player Node](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/nodes/Player%20Node.png)

The player module node represents a player. This node provides efficiencies that the players skills provide. Note that because of the implementation of choose able talents in Eco, these will not be included for efficiencies as they are inconsistent in multiple ways.



## Labor/Labor Module

![Labor Node](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/nodes/Labor%20Node.png)

The labor module assigns a value to each labor that the player can provide, and does so depending on the players efficiencies. This means that for this node will, for instance, assign half the given value to a type of labor, where that player has a skill reducing the labors calorie cost by 50%.

The output labor can be connected to crafting nodes to assign a value for that crafts labor requirements

The value can also be assigned by an input, instead of using this nodes properties.

