## Prerequisites
Before deploying certain prerequisites must be met.
The project must be open in the Unity editor and the desired platform build tools must be installed.
This description will use the _PC, Mac & Linux Standalone_ platform to deploy to Windows x86_64.
Additionally the _Main_ scene located in **Assets** > **Scenes** should be the only scene open in the editor.

## Build Settings
The build settings can be opened via the <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>B</kbd> shortcut or via navigating to **File** > **Build Settings...**:  
<kbd>
![Unity_WgrW4UsVEX](https://user-images.githubusercontent.com/24767024/175770871-18e6cea5-0e5c-4a29-bfdf-4a66c2795990.png)
</kbd>

This will open up the build settings dialog:  
<kbd>
![Unity_C7vi2YHO0U](https://user-images.githubusercontent.com/24767024/175771022-f41ffb37-9b69-4365-9d5f-6893d80b4e06.png)
</kbd>

It is important here that _Scenes/Main_ is the only checked scene under **Scenes in Build**.
If it is not then uncheck every other scene and check _Scenes/Main_.
The scene can be added to the list via the **Add Open Scenes**-button just below the list, if the scene does not show up in the list.

Then the desired platform and it's settings can be configured just below the the scenes.
As stated in [prerequisites](#prerequisites), _PC, Mac & Linux Standalone_ is chosen for the **platform** with the settings _Windows_ for **Target Platform** and _x86_64_ for **Architecture**.

## Build
The project can be build after all build settings have been adjusted via pressing the **Build**-button in the bottom right of the dialog.  
This will open up your os's directory explorer where a folder for the built game must be selected.   
This description will create a new folder in the projects root folder called _build_ and select it.

This will then start the build process and again open the folder in the directory explorer.
The game can be run via running the _Lost Acre_ executable.