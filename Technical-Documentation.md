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

