Click [here](https://github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/tree/master/GlassLine%20Code%20Excerpts) to view code excerpt.

The Glassline Project is written in Java.  In the Glassline Project, my team was given all of the GUI elements representing a glass factory.  Our team goal was to create an agent-based system that would allow maximum throughput of glass through the factory line.  The catch is that each machine in the line requires time to process a piece of glass and can only process one piece at a time.  Using agents, we had to come up with an agent messaging system that would prevent glass collision in the factory line.

Furthermore, We were required to create "Non-Normative" events that would cause machines in our factory to break.  In the event of machines breaking, our agents were required to handle the problem until the problem was resolved. 

I'm personally responsible for the interactions in the last third of the factory line.  All machines starting with the Painter (the one with the spray cans) until the truck (blue with a gray pallet).

NOTE: "FactoryPanel.java" is where we combined and connected each individual team member's work into a coherent whole.  We worked on this part of the code together.

#####**INITIAL PROGRAM VIEW**

The panels on the right allow the user to create glass variants, produce mass quantities of them in the factory, or to break machines in the factory.  The panel on the left is a visual representation of the factory floor.

![](https://raw.github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/master/GlassLine%20Code%20Excerpts/Images/Initial%20Picture.jpg)

#####**CREATE A GLASS TYPE**

The first step is to define a type of glass to be created in the factory.  The text field allows you to name the glass type you're creating.  The checkboxes define which machines should do work on the piece of glass.  For instance, if you unchecked "Breakout" and "UVLamp", all machines except for those two would process and alter the piece of glass.

![](https://raw.github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/master/GlassLine%20Code%20Excerpts/Images/Create%20Glass%20Type.jpg)

#####**PRODUCE GLASS**

In this panel, you can start the actual production of glass.  You can see that the glass type we defined above is now present in this panel.  Simply input the number of pieces you want to create and press "Produce".  In this case, 15 pieces of "Magic Glass" will be placed on the factory line.

![](https://raw.github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/master/GlassLine%20Code%20Excerpts/Images/Produce%20Glass.jpg)

#####**GLASS COLLISION PREVENTION**

In this picture, we can see that the truck is taking a finished piece of glass offscreen.  In the truck's absence, the factory does not simply spit glass onto the floor.  Instead, the agents behind the scene are systematically stopping conveyors and machines.  This is a systematic stop because the conveyors and machines are allowed to continue working as long as none of the glass collides or falls onto the floor.

![](https://raw.github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/master/GlassLine%20Code%20Excerpts/Images/Glass%20Pileup.jpg)

#####**NON-NORMATIVE PANEL**

This panel allows you to create non-normative scenarios.  In other words, you can manually break any component in the factory.  When you're done glorying in the ensuing chaos, you can also fix the factory components.  Full lists of the components are in the dropdown menus.

![](https://raw.github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/master/GlassLine%20Code%20Excerpts/Images/Non%20Norm%20Panel.jpg)

#####**CREATING A NON-NORMATIVE SCENARIO**

Let's say we want to break the "Painter" machine (the one with spray cans).  We would go into the dropdown menu, select "Painter" and click the "Break" button.

![](https://raw.github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/master/GlassLine%20Code%20Excerpts/Images/Break%20Painter.jpg)

#####**FACTORY LINE BROKEN (AND HANDLED)**

In here, we can see that the Painter machine is broken and refuses to accept glass.  The agents behind the scene have gracefully handled the problem and will withhold glass from the painter until the problem has been fixed.

![](https://raw.github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/master/GlassLine%20Code%20Excerpts/Images/Painter_Broken.jpg)

Click [here](https://github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/tree/master/GlassLine%20Code%20Excerpts) to view code excerpt.