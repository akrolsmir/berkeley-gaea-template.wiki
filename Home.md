# Setup

## Tools
* AutoDesk 3DS Max
* OpenCollada
* Talansoft Gaea
* osgconv (if you have an .ive file)
* IrfanView (or other batch image processor, if the textures are > 50 MB)

## From .ive to .obj
0. Create textures by converting the .ive to a 3ds file --

    `$ osgconv 'C:\Users\Austin\Downloads\houston2d_simplified.ive' houston.3ds`

1. Convert the .ive to a .obj file --

    `$ osgconv 'C:\Users\Austin\Downloads\houston2d_simplified.ive' houston.obj`

2. In .mtl file for the .obj, correct the texture names with a script

3. Compress the textures with a batch image processor like IrfanView if the textures are large

## Importing .obj into Gaea

4. Import the .obj in 3DS Max
    * Make sure the settings are as follows

    ![](http://puu.sh/cjzZJ.png)
    * Check to see that the textures show up correctly

5. Export with the OpenCollada plugin for 3DS Max as a .DAE

6. Move the generated .DAE and textures into the data/ folder of the Gaea template

7. Import the .DAE in Gaea by dragging it from data/ and dropping it in SceneModels

    From:

    ![](http://puu.sh/cjzK1.png)

    To:

    ![](http://puu.sh/cjzNS.png)

## Adjusting the model in Gaea

1. Play the timeline, then click on "Keyboard" in the preview screen.

2. Select the model, and under Physics set the shape type to "Mesh".

    ![](http://puu.sh/cjAZF.png)

3. If the model looks incorrect, under Transform adjust its position, rotation, and size.

    ![](http://puu.sh/cjB7M.png)