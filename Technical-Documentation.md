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
The Animals have an Animal Script which allows them to move in different directions at random times. This is accomplished through a random wait and walk time followed by the calling of the ChooseDirection() function which chooses between the four possible directions. There is also the FeedableAnimal Script which is used to transform specific animals into their evolved form with the OnMouseDown() and the OnTriggerEnter2D() function.
## Specific Animal Scripts 
Chickens have an own extra Script to allow them to lay eggs which can be picked up by the player. Devil cats have an extra script to allow cats to transform into either one of its variants. Lastly there is the AnimalAnimation Script which uses an animator and spriterenderer combined with the animal moving mechanics and the feedableAnimal feeding mechanics to create a moving animated animal. In our case the cow is animated.

# Inventory
TODO
