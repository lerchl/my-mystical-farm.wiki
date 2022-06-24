This section of the wiki will contain the technical documentation of the project.

# Sound Effects and Music
Sound and Music are both handled by the Sound Manager. The Sound Manager contains two objects, an Effect Source and a Music Source. Each being responsible for their corresponding type of sound.

## Sound Manager Script
The Sound Manager Script can both play Effects and Music via passing an Audio Clip to the desired function.  
Additionally, it is also possible to adjust the master volume via a float in the range of .0 to 1.0.  
Showing and hiding the Sound Effects and Music UI is also handeled here. The UI is toggeled by pressing <kbd>ESC</kbd>.

Other scripts, far smaller and only taking care of atomic functions, consist of:
- ChangeVolumeSlider
- IdleBackgroundMusic
- PlaySoundOnClick

# Crops
The Crops are planted into the Plots in Unity. The two Plots are for the mushroom and the chili and each of them has 9 plots. Each Plot has a Sprite Renderer for the soil, a collider and the Plot Manager Script. Under each plot there is also a Plant with another Sprite Renderer, so the plant growing on the plot can be individualized.

## Plot Manager Script
The Plot Manager Script manages the planting of the item, the different growths of the crops and the harvesting. 
The item is of the ItemClass which transforms the crop into an item with a sprite, so that the harvested crops can be stored as a game object in the Inventory. The Add() function from the Inventory is used for this specific task.
The Plot Manager also manages the growth of the crops with the integer plantStage and the help of the UpdatePLant() function which is called in the Plant() function.
The Harvest() function is called in the OnMouseDown() function, so that the crop item in the inventory is planted when the Player clicks on the plot.

# Animals
TODO

# Inventory
TODO
