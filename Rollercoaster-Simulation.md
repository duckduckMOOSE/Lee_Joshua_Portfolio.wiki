Click [here](https://github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/tree/master/Rollercoaster%20Simulation%20Code%20Excerpts) to view code excerpt.

Using OpenGL libraries, I created a simulated rollercoaster ride.  The concepts displayed in this project include the creation of spline curves, 3D objects, lights, textures, and animation.  A movie file showcasing the animation is provided with the code excerpt.

#####**SKYBOX AND TEXTURE**

The skybox and the slats in the rollercoaster are made from GL_QUADS.  As shown, they have been textured with an Alpine Mountain and Wood jpeg, respectively.

![](https://raw.github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/master/Rollercoaster%20Simulation%20Code%20Excerpts/Images/Skybox%20and%20Texture.jpg)

#####**SPLINE SHOWCASE**

Using the Catmull-Rom spline equation, my rollercoaster is drawn through a list of hundreds of control vertices.  The coordinates of these control vertices are read in from a separate text file. 

![](https://raw.github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/master/Rollercoaster%20Simulation%20Code%20Excerpts/Images/Spline%20Showcase.jpg)

#####**SHADOW AND DEPTH TESTING**

I have used OpenGL's version of shadow creation and z-buffering.  The teapot casts a shadow on itself and the track is drawn in front of the teapot rather than vice versa.

![](https://github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/blob/master/Rollercoaster%20Simulation%20Code%20Excerpts/Images/Shadow%20Implementation.jpg)

Click [here](https://github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/tree/master/Rollercoaster%20Simulation%20Code%20Excerpts) to view code excerpt.