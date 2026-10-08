# This guide is intended to help you quickly set up FeagueShow.

There's two ways to set up FeagueShow: either with cloning the sample scene or using FeagueShowHandler.tscn within the addons folder.

This guide will show you how to set up FeagueShow by cloning the sample scene.

# Cloning the sample-scene/scene.tscn
<img width="282" height="151" alt="image" src="https://github.com/user-attachments/assets/6f364aaa-4c78-48b1-a4d5-258cab9cac4e" />

Locate in your addons folder the FeagueShow addon, and go into sample-scene and open up scene.tscn.

<img width="1076" height="768" alt="image" src="https://github.com/user-attachments/assets/21a44fe7-3719-4685-96db-5a5d358a0faa" />

Next, choose Save Scene As in the scene drop-down in the top left. Choose a name and save it not in the addons folder (such as res://)

You have successfully created a FeagueShow scene!

# Set up various information such as text and image: the TextInformation class!

TextInformation is a custom class made for FeagueShow, which holds all the data for your characters to interact in.

To setup simple dialog, click on the handler node and go to it's properties; you should notice a scene_data property.

<img width="365" height="537" alt="image" src="https://github.com/user-attachments/assets/fe2c0cae-4d97-474f-88d8-f3f01a0cf560" />

The scene_data won't be empty if you cloned from scene.tscn (I think), as it will include the sample information.

You can review the sample information, or clear the scene_data data.

### TextInformation properties
<img width="259" height="472" alt="image" src="https://github.com/user-attachments/assets/115536d0-dd84-496c-8e69-26558552f9ea" />


Upon creating a new TextInformation in the scene_data array, you'll be presented with a versatile set of options you can fill in.

## Sprite to Load
This will be the image that will play when you reach that text. This can be any thing under the Texture2D Godot class, but currently does not natively support animated images.

### Text property
Text property contains character text, which supports Godot BBCode formatting. Refer to the docs for BBCode formatting options.

### Text Speed
The speed the text will go, keep it around 0.01-0.1 to maintain a convenient speed.

### Specialfx
Specialfx accepts a string, which should be the name of a function (ex: `_hop_away_postgait`) that is under FeagueImgClass. Specialfx will play when new text plays.

### Name
Name will be what shows up on the floating name label.

### Metadata
Metadata is an optional property that can hold EventMetadataClass, and offers controls to things such as object picks, and the scene_data for options if you choose one, or the other.

### Fxarray
When using a Gait or any other function under FeagueImgClass, some may have parameters where you may want a different value: this does exactly that. Input parameter values into the Array in order of the function's parameters, and they'll be applied. Search for the type you need from a list.

# After inputting a text and sprite to the TextInformation, you've successfully created some dialogue! That covers the basics for creating simple dialogue, but there is more information within the plugin's docs and the sample scene, so check them out!
