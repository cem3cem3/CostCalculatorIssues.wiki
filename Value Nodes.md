## Value/Currency Value

![Currency Value Node](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/nodes/Currency%20Value%20Node.png)

The Currency Value node specifies a value of a particular currency. This can then be used to specify the value of an Item/Ingredient node, for instance.



## Value/Value

![Value Node](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/nodes/Value%20Node.png)

![Value Node Expanded](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/nodes/Value%20Node%20Expanded.png)

The Value node is used to display the value of its input. As this node is gray, it can input both an item and value type as well as a single value type.

Inputting a single value type will just display that value in its body.

Inputting an item and value type will calculate that items value. Unlike the Item/Ingredients list node, the value is calculated assuming best-case crafting. This means, for instance, a board craft that takes 0.5 HewnLogs and outputs 1 Board will assign the output board the exact value of half the value of the input HewnLogs. 



## Value/Value Addition

![Value Addition Node](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/nodes/Value%20Addition%20Node.png)

The Value Addition node is used to add the value of multiple inputs. For instance, this node can be used with two Value/Currency Value nodes with two different currencies to build value data containing multiple currencies that could then be used to specify the value of an Item/Ingredient node.

As the inputs of this node are both gray, this node can accept both an item and value type as well as a single value type. Only the inputs value will be used however, and so no data on the item will be carried forward through this node, besides its value.

