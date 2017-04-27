# **Summary:**
This project was designed to add more features to the Blender-to-Babylon Exporter. The goal for this project is to export blender to Babylon with its game logic. Also to support physics after you export it to Babylon. 


# **Requirements:**

• Babylon Exporter 

• Blender

• BlenderScript.py



# How to export from Blender to Babylon:

• Exporting the Babylon.js file

 1. Go to File->User Preferences->Add-ons.
 2. Press “Install from File” button and select “io_export_babylon” File
 3. Go to File->Export->Babylon.js

• Exporting the json file 

1. Add BlenderScript.py to your script editor within blender. 
2. Run Script
3. The file will show up in the same directory as your blender file.

• Adding Babylon.js file to Html file

1. Use our html template file to use your Babylon file
2. find createScene Function within the html script near the bottom of html file.
3. Find “BABYLON.SceneLoader.Load” and add Babylon script to the second argument of the function.

• Adding the json file

1. Go into our html template file. 
2. Find $.getJSON 
3. Add your json file there. 

• Using our Html Template

Need to use a web server to be able to run the html file.

# What works so far:
Sensors: Keyboard, Collision, Always, Message, Property - All of these sensors work but with no support for Level, pulse(neg or pos). They all do however have support for tap and invert except for the Property Sensor.

Actuators: Visibility, Parent, Message, Property, Game(only quit and restart).