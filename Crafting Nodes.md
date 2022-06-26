## Crafting/Crafting Table

![Crafting Table Node](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/nodes/Crafting%20Table%20Node.png)

The crafting table node specifies a crafting table to be used in conjunction with the Crafting/Crafting Recipe node.

The table property specifies the type of crafting table this node represents.

The currency property specifies the currency that the fees are in.

The Fee/Minute and Fee/Craft properties specify the Fees for using the table in the currency selected by the previous property.

If the selected table type uses power, then the Fuel fuel input is used to determine fuel costs. Note that the item has to have an energy value (the link for the item will will show the amount of joules it contains if it does) to be used as a fuel value. If the table does not use power, this input is ignored.

The upgrades input specifies the efficiencies that the crafts using this table will have. This takes the output of a Labor/Upgrade module node.



## Crafting/Crafting Recipe

![Crafting Recipe Node](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/nodes/Crafting%20Recipe%20Node.png)

![Crafting Recipe Node Expanded](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/nodes/Crafting%20Recipe%20Node%20Expanded.png)

The crafting recipe node specifies a craft. When not connected to a table, the node will only show to have a table and a labor input. Once the table input is connected to a valid Crafting/Crafting Table node however, it will gain a recipe property. Once a valid recipe is specified, new input and outputs will be added to the node, corresponding to the ingredient and products for that recipe.

The labor input specifies the value of the labor needed for the craft assuming that the input includes a labor type that matches the crafts.

Each input and output for a crafting ingredient/product shows its name, followed by a quantity and optionally a parenthesized 'S'. The 'S' indicates whether or not that item is a static value and therefore won't be influenced by efficiencies.

The fees and fuel costs of the connected table node is also taken into account for this nodes craft.

Craft values for outputs are calculated as the sum value of all of its inputs divided by the sum total of output items.

