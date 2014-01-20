Click [here](https://github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/tree/master/GlassLine%20Code%20Excerpts) to view code excerpt.

In the Glassline Project, my team was given all of the GUI elements representing a glass factory.  Our team goal was to create an agent-based system that would allow maximum throughput of glass through the factory line.  The catch is that each machine in the line requires time to process a piece of glass and can only process one piece at a time.  Using agents, we had to come up with an agent messaging system that would prevent glass collision in the factory line.

Furthermore, We were required to create "Non-Normative" events that would cause machines in our factory to break.  In the event of such breaks, our agents were required to handle and fix the problem. 

#####**INITIAL PROGRAM VIEW**

The panels on the right allow the user to create glass variants, produce mass quantities of them in the factory, or to break machines in the factory.  The panel on the left is a visual representation of the factory floor.

![](https://raw.github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/master/GlassLine%20Code%20Excerpts/Images/Initial%20Picture.jpg)

#####**CREATE GLASS TYPE**

The first step is to define a type of glass to be created in the factory.  The text field allows you to name the glass type you're creating.  The checkboxes define which machines should do work on the piece of glass.  For instance, if you unchecked "Breakout" and "UVLamp", all machines except for those two would process and alter the piece of glass.

![](https://raw.github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/master/GlassLine%20Code%20Excerpts/Images/Create%20Glass%20Type.jpg)

#####**PRODUCE GLASS**

In this panel, you can start the actual production of glass.  You can see that the glass type we defined above is now present in this panel.  Simply input the number of pieces you want to create and press "Produce".  In this case, 15 pieces of "Magic Glass" will be placed on the factory line.

![](https://raw.github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/master/GlassLine%20Code%20Excerpts/Images/Produce%20Glass.jpg)


Click [here](https://github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/tree/master/GlassLine%20Code%20Excerpts) to view code excerpt.