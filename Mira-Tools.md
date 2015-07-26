Mira Tools are modern modeling and retopology tools.
This is a set of tools dedicated to my daughter. I love you Mira!

There are 8 Modeling and Retopology Tools which were written during 6 months starting from Mira's born. 
Some of them were taken from blender like CurveStretch(GStretch) and CurveGuide(BSurfaces). But DrawExtrude, LinearDeformer and CurveGuide tools were taken from Lightwave and Modo as references.

# MiraTools Tab
MiraTools tab is located in T-Panel in Edit Mode only. As these tools are for modeling.

# DrawExtrude Tool
This tool allows a user to draw extrudes.

***
When a user enables the tool - he will see a blue point at the center of selection. A user should drag this blue point to get more extrudes.

There are 2 main purposes for the tool:
- Draw extruded geometry on a surface. To draw on a surface you need to enable "SurfaceSnapping" checkbox at the tools settings.
- Draw extruded geometry on a screen.
![](http://i.imgur.com/yUMbVL4.png)

The most important thing in DrawExtrude is first extrude direction. If you do the first extrude in correct direction then all other extrudes will be correct too. Here is example of first extrudes:
![](http://i.imgur.com/4JO8sho.png)

Also, the tool can make Rotation and Scale of extruded points using S, Shift+S, R, Shift+R keys when the tool is active.


# PolyLoop Tool

This tool was designed to make hard surface retopology mostly. That was his primary goal. But you can use it for modeling too.
To use it firstly a user should decide will he use either Loop-selection or without any selection. As the tool can work with a selected loop and extend existing surface.

To draw on other surface you need to switch "SurfaceSnapping" checkbox on.

Important Shortcuts:
* A - add new loop to a surface
* Shift+A - add entire new polyloop surface
* Ctrl+Click - ad triangle
* C - add new triange for the last vert
* X - delete previous vert

Some examples of usage:
![](http://i.imgur.com/99unjRR.png)
![](http://i.imgur.com/vjKXory.png)
![](http://i.imgur.com/mgNd29F.png)
![](http://i.imgur.com/JMBQDLy.png)
