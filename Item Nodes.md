## Items/Ingredient

![Ingredient Node](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/nodes/Ingredient%20Node.png)

The ingredient node is used to generate an item with a value. It can be used to specify a buy price for an item.

The Item property specifies the item or tag.

The Currency and Price property defines the value of the item in the chosen currency. However, the node also accepts a value input which will override the properties to define the items value. This way you can specify a value for an item as a sum of multiple currencies.



## Items/Ingredients list

![Ingredients List Node](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/nodes/Ingredient%20List%20Node.png)

![Ingredients List Node Expanded](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/nodes/Ingredient%20List%20Node%20Expanded.png)

The Ingredient list node lists the ingredients and labor needed to make one of the input item.

Once an input is connected, it will list all the inputs and their values in its craft chain. Crafts with inputs that are not connected to anything are shown as an item of "None".

The ingredient list can have up to three sections as shown above. The first section will always list the total amount of input products and their values according to crafts specified. Optionally, there may also be a second section that will display the amount and value of the labor needed for the crafts specified. The last section then displays the sum of all the values listed above it. Note that the sum total may not be the same as the actual value of the craft.

The node will calculate the crafts using the minimum iterations to make the required items. This means that depending on how many items are crafted at once, the number of items may be higher than the most efficient number of iterations to make those items. For instance, the craft for a single board at the carpentry table normally consumes 0.5 heawn logs per craft. However the node will round this up to 1. If you want the most efficient value of a craft, use the Value/Value node.

