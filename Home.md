## Getting started
1) On each person in the scene, load the plugin preset `via5.Cue.1/via5-cue-support`.
2) Pick _one_ person in the scene and add the Cue plugin from `via5.Cue.1/Cue.cslist`.
3) The Cue plugin must only be added once in a scene.
4) If Person atoms are added, removed or renamed, Cue must be reloaded.

## User interface

### On desktop
A HUD will appear on top of the screen. It's always on top and can get in the way. Disabling Cue will hide it.

### Valve Index
The menu is designed to be used with one hand. 

1) Touching the A or B button with the thumb will show the menu on the hand (don't press the button).
2) While the menu is visible, press the trigger button with the index finger and hold it halfway down.
3) As long as the trigger button is pressed halfway, the menu will stay visible.
4) Use the joystick to navigate the menu. Left/right changes the selected person, up/down changes the selected item in the menu.
5) Press the trigger fully to activate the selected item in the menu.

### Other VR headsets
I can only test the Index. I'll need help to get it to work with other headsets.

### Menu
1) The `Hand`, `Mouth` and `Thrust` options will try to find the closest target that makes sense. These options may not activate after clicking them if Cue cannot find a good target. Body parts must be aligned and set up correctly for the proper animation to play, Cue won't move them by itself.

   `Thrust` on females will always start, but works better when in contact any body part of another person. `Thrust` on males won't start at all if body parts are not in contact.

   The `Mouth` option is not used for kissing. Cue will randomly start the kissing animation between two persons when they're close enough. The `Can kiss` option can be disabled on a person to make sure they never kiss.

2) The `Strapon` option is available on females. It uses the builtin objects but also supports AmineKunai's clothing item. While the option is active, Cue will treat the person as male.

3) The next two buttons are used to undress characters. It uses the `ClothingManager` plugin, which is in a poor state at the moment and has no documentation. It only supports some of builtin clothes out of the box. That plugin can be disabled safely if it gets in the way.

4) When an atom is possessed, Cue treats it as the player. The `Move player` option is then always available at the bottom of the menus for convenience. It sets most joints to `Off` so the atom moves with the camera. Unchecking the option is equivalent to `Key Joints: Control All`.
