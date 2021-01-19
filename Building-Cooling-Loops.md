Now let's get into building some cooling loops on a vessel. 

# Basic Scenario - Cooling an ISRU

## Overlay Basics

Let's add a single 2.5m ISRU and cool it. Placing the part, you will notice the System Heat toolbar icon.

![](https://i.imgur.com/VIlv86n.png)

Let's click it and get familiar with the summary it shows you:

![](https://i.imgur.com/9fltvFM.png)

On the left hand side, there's a summary of your ship, showing the total heat generation and total heat rejection. We have no radiators, so there's 0 rejection and 40 kW of generation. 

On the right side, there is a summary of all your **Cooling Loops**. The ISRU is part of **Cooling Loop** 1, and again, we have a Net Flux of +40 kW - 40 kW of generation and no radiation. Also note the **Temperature** field. This is the Temperature of the **Cooling Loop** and is very important! It is increasing into infinity now. The text will turn red if things are too hot. 

A little more about the Temperature of the loop -it is of the form `Current Temp / Ideal Temp`. The Ideal Temp is set by the parts in your loop and is where we want the Temperature to be. In this image things are way too high.

You'll note the icon that appeared over the ISRU. The little blue icon can be clicked to expand heating details of a part.

![](https://i.imgur.com/T1vfwaZ.png)

This mini window gives you the same information but on a per-part basis, so if you need you can drill down to see what parts in a loop are doing what. 

## Adding Radiators

Ok, so now we need some radiators. Look in the parts list for some basic Stock radiators. You'll want to choose radiators that have operating temperatures that match the Ideal Temperature of your Cooling Loop as closely as possible. If you use something with too high of an operating temperature, that radiator won't reach its full potential cooling. Too low and you might get better mass ratios by using something more potent.

Here, i'm trying to match the temperature of 500K. I have access to 350K and 1000K radiators - The 350K ones seem better to me, but feel free to experiment.

![](https://i.imgur.com/5tyH281.png)

Note that the radiators cool 10 kW each and I need 40 kW of cooling. I'll need 4. 
![](https://i.imgur.com/HozW8b8.png)

After placing the radiators, a visualization of the loop will show. And hey, look! The Loop Temperature has gone up to the nominal temp at 500K, and everything looks peachy! A couple notes
* This is a simulator, so it might take a few seconds for the system to figure things out
* Cooling doesn't kick in until the loop gets to its nominal temperature. 

That was pretty simple, eh? I hope.... on to the next Scenario!

# Basic Scenario - Two different loops

Ok, so we have our ISRU. However, it needs some power to work. I think we'll use a nuclear reactor. I like this one - it's a bit overkill but will keep us in power for a while.

![](https://i.imgur.com/dlTPtLn.png)

Note these thermal parameters! This guy needs a lot more cooling, 800 kW, and has an optimal temperature of 800K instead of the ISRU's 500K. I'm sure that's fiiine....

![](https://i.imgur.com/Vc897YQ.png)

Uh oh. I placed the reactor and these red alerts have appeared! These indicate that the part is currently overheating. Note in the summary panel's left side that the total generation is now 840 kW, and we still only have those 40 kW of radiators from before. I think we'll need more. 

Because that reactor had a temperature of 800K, I think I will use the High Temperature radiators which work well at 1000K. 
![](https://i.imgur.com/a2Gt0lT.png)

These ones radiate 500 kW, so I will need two. 

![](https://i.imgur.com/WqZVvDL.png)

Adding to the ship, something still seems off! We have enough radiator capacity to get rid of the 840 kW of heat, and the Loop Temperature has stabilized at 786 K, but the ISRU is still in trouble (red icon). We can click the info button to dig in.

![](https://i.imgur.com/1Zb7xsb.png)

Ah, so recall that the ISRU wants a temperature of 500K. We're currently a bit too high - we need to get the temperature down as the reactor is cooking our converter with its hot exhaust.

To do this, let's... **CREATE A NEW COOLING LOOP!**

Creating a new loop is pretty simple. Right click the Reactor, and then use the arrows to change the Loop ID field. That will put it in a new Loop 2.

![](https://i.imgur.com/yl19O0D.png)

Make sure to also change the big radiators to Loop 2 as well. 

![](https://i.imgur.com/O19ttMt.png)

Everything is just peachy now. The two high temp radiators are cooling the reactor, which is isolated from the more sensitive ISRU running in its own loop. 

That more or less covers the basics of System Heat thermal management. 