In our project of autonomous UAV carrier, we have decided to go with the fully open-source way. Use open-source tools and publish all created stuff. Because we wanted to use 3D printing technology, we chose OpenSCAD for creating most parts. The main advantages of OpenSCAD (why we decided for openscad) are parametric modelling, steep lernig-curve, simple mathematical description of the object and many next.  Our UAV consists of tenths of parts and it will be very difficult to manage all parts manual. To render them in OpenSCAD GUI -> then save STL -> import STL to slicer -> prepare slice setting -> save .gcode -> and upload .gcode to printer.

Therefore, we spend o lot of time on how to automate this workflow. 

It begins with the automation of rendering. OpenSCAD has a command-line interface, which enables to render .scad file from command-line. Some of our models are very complex and it isn't possible to view them in live preview in render quality (on some 'normal' computers). So we implemented conditional part quality (number of mesh shapes) into our model. The command-line interface provides the ability to change model parameters. In the file was a variable 'draft' that was set True. It caused lower quality. When we wanted to rende the model, we used ```-D draft = false``` and the model was rendered in full quality.
> Lately, OpenSCAD started to support $preview variable witch done the same but it was set up internally and it works also from GUI.

Lately, this feature was used to label version of the part. We have printed every week many very similar parts. Sometimes It was difficult to resolve which version part is. By setting this parameter ```-D "week = `date +%V`" ```, it automatically substituted a number of the week into scad variable. And this number is printed on the parts. 

![Snímek z 2019-12-09 23-53-05](https://user-images.githubusercontent.com/5196729/70480062-13c61800-1adf-11ea-85c3-512bdad289a5.png)

Because it was still difficult to manually render models from command-line, we created Makefile. Makefile takes all changed files and renders them with OpenSCAD and with mentioned parameters. Next improvement was availability of generation of .png previews in one command. Makefile has now generated .stl and .png files. Preview of one generated image is here:

![888_2019](https://user-images.githubusercontent.com/5196729/70480419-f2b1f700-1adf-11ea-86bf-a33eb55fd524.png)

The images are useful for quickly finding the name of the part, that you are looking for. 



