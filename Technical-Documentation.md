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
The inventory is handled by the Inventory Manager Script which manages all the other scripts, such as the DragDrop Script, the Item and Slot Class Script and the Dropped Item Script, that are necessary for the inventory, items and player to work together. It consists of the title, eight slots that each hold a stack with its image as well as quantity and the money including the currency along with the quantity.

## Inventory Manager Script
The Inventory Manager Script manages the slots of the inventory panel, the items and the money. An item respectively inherits from the Item Class which contains the name, sprite and a bool which determines whether the given item is stackable. Dragging and dropping a stack, which contains an item and all its properties, is managed in the DragDrop Script by utilizing interfaces that Unity provides – IBeginDragHandler, IEndDragHandler and IDragHandler.

Item Class derives from ScriptableObject and acts as a template that defines what information each object holds. Instead of making copies of an item prefab with different values each time, scriptable objects are used. An object can then be created through [CreateAssetMenu] by right clicking in the Unity project and setting its values. In order to see the UI elements of a specific item, the RefreshUI() function of the Inventory Manager Script is called and the elements get updated to display the information of the corresponding item.

Via the Dropped Item Script, a game object is removed by calling Destroy(), which means it is no longer visible on the ground of the game. Additionally, the item is instantiated with the Add() function of the Inventory Manager Script making the stack appear in the inventory. The inventory canvas UI can be toggled between showing and hiding by pressing <kbd>e</kbd>.

Furthermore, each item, being either a mushroom, a chili pepper or an egg, is managed by a considerably smaller script, which takes care of atomic functions. These scripts consist of:
* Chili
* Mushroom
* Egg
