Click [here](https://github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/tree/master/Raytracer%20Code%20Excerpts) to view code excerpt.

The Raytracer Project is written in C++ using OpenGL libraries.  In this project, I've created a raytracer from scratch.  The raytracer can render triangles and spheres with Phong shading(ambient, diffuse, specular), handles shadows cast from point lights, and deals with hidden objects using a depth test.  Additionally, it can interpolate colors across a triangle's surface.  The functionality of my raytracer involves calculating lots of ray-triangle and ray-sphere collisions.

#####**RAYTRACING TRIANGLES**

The triangle in the background can receive shadows from both spheres and other triangles.  Please also note the Phong shading on the triangles. 

![](https://raw.github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/master/Raytracer%20Code%20Excerpts/Images/000.jpg)

#####**RAYTRACING SPHERES**

The sphere in the background can receive shadows from both triangles and other spheres.  Please also note the Phong shading on the spheres, and the depth testing shown between separate pieces of geometry.

![](https://raw.github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/master/Raytracer%20Code%20Excerpts/Images/001.jpg)

#####**COLOR INTERPOLATION**

The triangle interpolates colors across its vertices.  The upper vertex contains blue, the lower right vertex contains green, and the lower left vertex contains red.  The ground is made of two green triangles.  If you look carefully, all other program functionality is also shown in this picture.

![](https://raw.github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/master/Raytracer%20Code%20Excerpts/Images/002.jpg)

Click [here](https://github.com/duckduckMOOSE/Lee_Joshua_Programming_Portfolio/tree/master/Raytracer%20Code%20Excerpts) to view code excerpt.