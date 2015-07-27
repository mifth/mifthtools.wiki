Mira Tools are modern modeling and retopology tools.
This is a set of tools dedicated to my daughter. I love you Mira!

There are 8 Modeling and Retopology Tools which were written during 6 months starting from Mira's born. 
Some of them were taken from blender like CurveStretch(GStretch) and CurveGuide(BSurfaces). But DrawExtrude, LinearDeformer and CurveGuide tools were taken from Lightwave and Modo as references.

# MiraTools Tab
MiraTools tab is located in T-Panel in Edit Mode only. As these tools are for modeling.

# DrawExtrude Tool
This tool allows a user to draw extrudes. Inspiration of this tool was taken from Modo tools.

***
When a user enables the tool - he will see a blue point at the center of selection. A user should drag this blue point to get more extrudes.

There are 2 main purposes for the tool:
- Draw extruded geometry on a surface. To draw on a surface you need to enable "SurfaceSnapping" checkbox at the tools settings.
- Draw extruded geometry on a screen.
![](http://i.imgur.com/yUMbVL4.png)

The most important thing in DrawExtrude is first extrude direction. If you do the first extrude in correct direction then all other extrudes will be correct too. Here is example of first extrudes:
![](http://i.imgur.com/4JO8sho.png)

Important Shortcuts:
* S - Scale extrude point
* Shift+S - Scale all extrude points
* R - Rotate extrude point
* Shift+R - Rotate all extrude points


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
* Shift+Tab - switch SurfaceSnapping Mode

Some examples of usage:
![](http://i.imgur.com/99unjRR.png)
![](http://i.imgur.com/vjKXory.png)
![](http://i.imgur.com/mgNd29F.png)
![](http://i.imgur.com/JMBQDLy.png)


# CurveSurfaces Tool

CurveSurfaces is some kind of remake of Blender's BSurfaces tool. It allows a user create surfaces using curves as guides. This tool is very handy for retopology.

This tool also works with existing selected loops. Just like BSurfaces tool.
To pick a loop a user should select a purple point at the center of the loop when the tool is active. Then a user should use "A" key to add new curves to the loops.
Here is explanation screenshot:
![](http://i.imgur.com/ZY69Xb5.png)


There are 2 different modes which can help in some areas - OnCurve Mode and Interpolation Mode.
Here are some examples of using OnCurve Mode and Interpolation Mode:
![](http://i.imgur.com/8MD9Fjc.png)
![](http://i.imgur.com/ahA5NNO.png)

Important Shortcuts:
* A - add a new curve to a surface
* Shift+A - add an entire new surface
* +/- - add/remove horizontal loops
* Ctrl++/Ctrl+- - add/remove vertical loops
* Shift+Tab - switch SurfaceSnapping Mode
* M - change interpolation along the curve
* Shift+Click - select additive points
* Ctrl+Click - add a point to a curve
* L/Shift+L - select all points of the curve.
* Delete - delete selected points

# Noise Tool

This tool allows a user to deform a mesh using noise. It deforms it along point normal. Pretty handy tool when a user needs some noise.

Some examples:
![](http://i.imgur.com/MGsIg4P.png)
![](http://i.imgur.com/8pgZmJP.png)


# Deformer Tool

This tool allows to make basic deformations like bend/twist/tape. Pretty handy for modeling.

Here some examples:
![](http://i.imgur.com/mtVgHGW.png)


# Linear Deformer Tool
This tool is more advanced than the Deferomer Tools. It allows a user deform a mesh in many different ways. This tool was inspired by Lightwave and Modo Falloff Tools.

A user should activate the tool and draw the falloff. Then a user should apply deformations.
Also, the LinearDeformer has history support (Ctrl+Z/Ctrl+Shift+Z) and axys constraints (X and Z keys) which make it very powerful.

Some examples of the tool:

![](http://i.imgur.com/SXWucbc.png?1)
![](http://i.imgur.com/WZbhW4T.png?1)
![](http://i.imgur.com/Y65FJx2.png?1)
![](http://i.imgur.com/ZUTBkxx.png?1)
![](http://i.imgur.com/voQ8Y63.png?1)
![](http://i.imgur.com/DYpiPZv.png?1)
![](http://i.imgur.com/Go2bZkg.png?1)
![](http://i.imgur.com/Rl5MZrw.png?1)

Important Shortcuts:
* X/Z - axys constraints
* Ctrl+Z/Ctrl+Shift+Z - undo/redo
* B -  bend
* Shift+B - Spiral
* G - move
* S - scale
* Shift+S - scale forward
* T - tape
* Shift+T - twist


# Curve Stretch Tool

Curve Stretch Tool is a remake of Blender's GStretch tool which was included into LoopTools set. It allows to edit selected loops with curves.
To use it a user should select some edge loops and enable the tool.

The tool also has SurfaceSnapping feature. A user should enable "SurfaceSnapping" checkbox.

Usage example:
![](http://i.imgur.com/K1ugZD5.png)

Important Shortcuts:
* Shift+Click - select additive points
* Ctrl+Click - add a point to a curve
* L/Shift+L - select all points of the curve.
* Delete - delete selected points
* M - change spread mode of curves
* Shift+Tab - enable/disable surface snapping

