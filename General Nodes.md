Nodes are the building blocks of functionality of this mod. However they all have some common rules as outlined on this page.

## The nodes themselves

Here is an example of a node:

![Ingredient Node](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/nodes/Ingredient%20Node.png)

Nodes consist of a title, properties, inputs and outputs. 

The inputs are always on the left hand side of the node and can connect to any one of another nodes output. In this case we can see a yellow circle input next to the currency property.

The outputs are always on the right hand side of the node and can connect to any number of other nodes' inputs. In this case we can see a blue circle output next to the item property.

Properties are user editable fields that allow a user to enter things like numbers or select from a list of available values. In this case we can see three properties: Item, Currency and Price.



Right-clicking a node will bring up a context menu that allows you do modify some details about the node. Currently not all of these options have an effect and will be removed. Some of the functional  options are: the ability to change the title of the node; the ability to color-code the node and the ability to remove or clone the node.

In addition, clicking the circle at the top left of the node will minimize it to just its title.



## Input and Output Data Types

Connecting the inputs and outputs of nodes is the main way of specifying how your graph should calculate. Making connections is a simple exercise of clicking and dragging from an output into the destination nodes input. Doing so will create a link between the two nodes.

However, not all outputs can be connected to all inputs. You will have to manage different types of data that nodes can provide and others can accept.

Below are the main data types that input and outputs can have:

#### Products ![Products](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/connections/Products.png) 

Circular connections specify products and values. These hold data on the item that is being crafted and its value or just a value. 

A yellow circle indicates a single value. It only holds currency data without any items.

A blue circle indicates an item including its value.

#### Tables and Labor: ![Tables](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/connections/Tables.png)

Square connections specify tables and Labor. 

For green squares these represent crafting benches and hold data on crafting prices such as per item and per minute fees and efficiencies.

For cyan squares these represent labor and hold data on the value for different labor types. Note that if a node takes a particular type of labor (for instance for crafts) and no labor from the input matches it, it will not be taken into account.

#### Efficiencies: ![efficiencies](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/connections/Efficiencies.png)

Triangle connections specify efficiencies such as those of modules and player perks.

A pink triangle specifies player efficiencies.

A cyan triangle specifies module efficiencies.

#### Numerals: ![numerals](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/connections/Numerals.png)

N symboled connections specifiy plain numbers that can be used in mathematical operations.

#### Gray types

Any shape that is colored gray can accept any other color of its own type as an input. For instance, the gray circle on an Items/Value node can accept both value-only yellow circle outputs as well as item-and-value blue circle outputs. 



## Loops

Building a graph with a loop is not allowed. If you try to connect two nodes that would form a loop within the graph, the connection will fail and the nodes that would have formed the loop will flash red.