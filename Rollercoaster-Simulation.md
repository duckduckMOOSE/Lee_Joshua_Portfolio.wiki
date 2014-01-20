Click [here](https://github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/tree/master/Rollercoaster%20Simulation%20Code%20Excerpts) to view code excerpt.

The Rollercoaster Simulation is written in C++.  Using OpenGL libraries, I created a simulated rollercoaster ride.  The concepts displayed in this project include the creation of spline curves, 3D objects, lights, textures, and animation.  A movie file showcasing the animation, and an informative README are provided with the code excerpt.


#####**SKYBOX AND TEXTURE**

The skybox and the slats in the rollercoaster are made from GL_QUADS.  As shown, they have been textured with an Alpine Mountain and Wood jpeg, respectively.

![](https://raw.github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/master/Rollercoaster%20Simulation%20Code%20Excerpts/Images/Skybox%20and%20Texture.jpg)


#####**SPLINE SHOWCASE**

My rollercoaster is drawn through a list of hundreds of control vertices using the Catmull-Rom spline equation.  The control vertex coordinates are read in from a separate text file. 

![](https://raw.github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/master/Rollercoaster%20Simulation%20Code%20Excerpts/Images/Spline%20Showcase.jpg)


#####**SHADOW AND DEPTH TESTING**

The rollercoaster animation uses OpenGL shadows and z-buffering.  The presence of the two are revealed in the teapot's self shadowing and the the fact that the track is drawn in front of the teapot as opposed to behind it.

![](https://raw.github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/master/Rollercoaster%20Simulation%20Code%20Excerpts/Images/Shadow%20Implementation.jpg)

Click [here](https://github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/tree/master/Rollercoaster%20Simulation%20Code%20Excerpts) to view code excerpt.