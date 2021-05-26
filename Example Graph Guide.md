## Example Graph Guide

This section is meant to be a guide on setting up a hypothetical graph to serve as an example of how you may want to build your own.



Suppose we are a cook on a new server and have taken the campfire cooking specialty and want to make charred goodies for everyone.

We want to buy tomatoes and corn from our local farmer cook them on the campfire and then sell them.

First this means that we will want to specify the price we want to buy these items. This is done easily with the Items/Ingredient node.

![Guide Buy Nodes](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/Guide%20Buy%20Nodes.png)

Here we have created two Items/Ingredient nodes. In this case we are saying that tomatoes cost 0.8Coin per tomato and that corn costs 1Coin per cob.  This can be the price that our own store buys them for, or that the local farmer sells them for. 

As for the currency, in this case our currency is a minted currency though it can also be a player currency.

Now we want to specify our campfire that we wish to craft at. For this the Crafting/Crafting Table Node is used.

![Guide Added Bench](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/Guide%20Added%20Bench.png)

Here we have set our campfire and all of its fees, upgrades and fuel inputs, or rather the lack thereof. Since this is representing a campfire that we own, we do not have any fees to deal with and can even leave the currency property blank.

Now that we have our table, lets add the crafts. For this the Crafting/Crafting Recipe Node is used.

![Guide Crafts Added](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/Guide%20Crafts%20Added.png)



Here we have added the two crafts we wish to do. For this first the Crafting/Crafting Recipe nodes need to be connected to the table node, and then the tomato and corn outputs can be connected to the corresponding recipe inputs.

We have our crafts set, and our items connected up, but how do we know what the actual price is supposed to be? That is other than to see that in this case one input turns into one item, so the price is very obvious.

For this there are two nodes that do some slightly different things: the Value/Value node and the Items/Ingredients List node. Lets add one of each.

![Guide Value Nodes Added](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/Guide%20Value%20Nodes%20Added.png)

Here we assigned an Items/Ingredients List node to the charred tomato output and a Value/Value node to the charred corn output.

As we can see, the Ingredients list node is showing a list of what is needed to craft the one charred tomato. Its listing the tomato itself, and the labor needed to craft it as well followed by a total value. 

Below we have the charred corn output. It too is showing the value, but without the list. 

So what is the difference, and why would you use a Value/Value node over an Items/Ingredients List node? We will see that in just a moment.

Right now we see the cost that we expected and can charge 0.8Coin for our charred tomatoes and 1Coin for our charred corn. 

However, say that we want to charge extra for each minute that we have to craft these products on our campfire. This is simply done by changing the Fee/Craft value at the Craft/Crafting Table node.

![Guide Fee Per Minute](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/Guide%20Fee%20Per%20Minute.png)

Here, we have added a fee of 0.5Coin per craft that we do. We also have to specify the currency now, as otherwise the values for undefined currencies are ignored by the graph.

But wait! Something is wrong here. Our charred corn has gained some value, but the tomato has not? Don't worry, this is intended and show the subtle differences in how the two nodes calculate their values.

For the Items/Ingredients List node, the node goes down the chain of crafts we set and figures out how many of each input ingredient is needed to make exactly one of that product. This means that not only does it not take into account any extra fees, but it also doesn't find the ideal craft amounts to do lossless crafts with. It does however take into account supplementary items, such as fuel needed, which we will get to shortly.

The Value/Value node however, does take into account any additional fees that may get added while doing crafts, so it has added the minute worth of fees for our table. In addition to this, it will also make sure to compute the value for the ideal situation with no waste, so this node is the one we want to use for the actual values to set at stores.

Now as was alluded to, lets also specify that we want to burn birch wood at the campfire and also add a Value/Value node for the charred tomatoes, to see their real value.

![Guide Fuel Added](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/Guide%20Fuel%20Added.png)

The graph is getting quite complete now. We have added a new ingredient for our fuel, in this case Birch Logs. We have also set the price for them to be 0.1Coin per. This can mean we value or own time, or we are buying these in for this value. In addition, we also can now see the actual value for the charred tomatoes.

But also, now that the fuel was set, our Items/Ingredients List node also shows us that we also need an extra birch log for our craft.

In this example it may seem that the values for the two crafts are missing the fuel value, but in fact they are not. Looking at the games' data, we will find that the campfire takes 10w to run; the two recipes both take 15s per craft and that the birch log yields 4000J. Doing some quick math, that means per craft we use (15s*10w)/4000j = 0.0375 birch logs, which each cost 0.1coin and so would add a value of 0.00375coin per craft, which just gets rounded away in this case. If we up the price per log to 10Coin per log, we will correctly see the values change to 1.68 per charred tomato and 1.88 per charred corn, as fuel costs become more significant.

We now have a pretty good graph that gives us usable values for our efforts. However, we have also taken the campfire cooking specialty and maybe want to also plug in an efficiency module for the campfire. How do those play into this graph?

For this there are the nodes: Labor/Player, Labor/Module and the Labor/Labor node. Lets add these and connect them up.

![Guide Efficiencies Added](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/Guide%20Efficiencies%20Added.png)

Here we have now specified that the campfire has a basic upgrade 4 module installed, and that the our labor costs 0.1Coin per calorie. We can see for the charred tomatoes, that each Campfire Cooking labor costs 0.05Coin. This is because the player named "ceme" has the campfire cooking skill of level 1, which gives us a calorie reduction of 50% per labor of this type.

Now is also a good time to mention the meaning of the "(S)"s next to the ingredient names for the crafts. If an ingredient or product has this (S), it means it is a static ingredient or product, and thus modules do not effect the amounts needed or produced for that ingredient or product. If it doesn't have this (S) however, the numbers next to the ingredient or product will change to reflect module efficiencies.

In our case, these crafts are both static ingredients, however, the modules time efficiency is still taken into account when finding out how much fuel is needed for one iteration, though in this case that amount becomes even more insignificant.

### Finishing words

This is the end of our example graph and hopefully this guide has given you an insight on how to build your own graphs. There are some nodes that have not been mentioned in this guide, so be sure to check out the rest of this wiki to find out more and to see more specific descriptions on how they work.

Before finishing up this guide though, there is one last thing we will want to do. In order to not loose all our work, just below the graph interface, there are three buttons:

![Guide Save Buttons](https://raw.githubusercontent.com/cem3cem3/CostCalculatorIssues/main/wikiImages/Guide%20Save%20Buttons.png)

These three buttons allow you to save your graph for future use.



The save button will save your graph straight to the server you have opened the cost calculator on. This button only appears if you are logged in however, so you may need to open the web-interface from the game itself. Saving it on the server means that when you next open the cost calculator page on that server, it will automatically load your graph for you.

Make sure to save or export your graph often, as the website does not auto-save your graph for you.

On the flip side, keep in mind that your graph will be saved on the server you saved it on, so you WILL loose your data the server is no longer around. For this there are the other two buttons.



The Export button allows you to export your graph and save it on your computer. Pressing it will download your graph as a json file to your computer. You can then use this file to share your graph with your friends or just keep it as a backup on your computer to use on another server.



The Import button allows you to upload the file you have gotten previously, or from your friends, to load the graph from. This will remove any previous nodes open in your graph however, so make sure to save the work you have so far.
