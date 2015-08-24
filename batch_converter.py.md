# Batch Converter

[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/ZV87Y1Jb6dY/0.jpg)](http://www.youtube.com/watch?v=ZV87Y1Jb6dY)

## Description:
This script converts all the images specified in the source folder, and creates converted copies with the same name in another folder (or the same one if source and destination are the same).

## Installation:
1. Download the [batch converter](https://github.com/Tlousky/production_scripts/blob/master/batch_converter.py) file and save in a local folder on your computer.
1. In Blender, go to the user preferences screen ( <Ctrl + Alt + U>, or File --> User Preferences )
2. Click on install from file, then select the batch_converter.py file you downloaded earlier.
3. Press the install from file button on the upper right corner.

## Usage:
![Setup](https://bioblog3d.files.wordpress.com/2015/08/ui1.jpg)

### Set up the script's source and destination folders, and add a prefix and/or suffix to saved file names
**Source folder** - Folder where the images you want to convert are places. Make sure to only include image files in this folder for the moment, or the script might crash. Must be a valid path on your computer for the Convert button to be active.

**Destination folder** - Folder where you want to save the converted images. Must be a valid path on your computer for the Convert button to be active.

**Prefix** - String to add at the beginning of every converted file's name. 

**Suffix** - String to add at the end of every converted file's name (right before the extension).

### Set up the render output settings
![Conversion settings](https://bioblog3d.files.wordpress.com/2015/08/ui2.jpg)

### Click "Batch convert" to run begin converting