## Getting started
1) On each person in the scene, load the **plugin preset** `via5-cue-support` from `via5.Cue.1`.
2) Pick _one_ person in the scene and add the Cue plugin from `via5.Cue.1/Cue.cslist`.
3) The Cue plugin must only be added once in a scene.
4) If Person atoms are added, removed or renamed, Cue must be reloaded.

## User interface

### On desktop
A HUD will appear on top of the screen. It's always on top and can get in the way. Disabling Cue will hide it.

### In VR
<a href="https://user-images.githubusercontent.com/65577279/145715014-a7226659-530a-4cbd-8ab4-3015933eacc5.png"><img src="https://user-images.githubusercontent.com/65577279/145715014-a7226659-530a-4cbd-8ab4-3015933eacc5.png" width="200" align="right"></a>
The menu is designed to be used with one hand.

1) Switch to Play mode. The menu will not appear in Edit mode.
2) Touch any of the A/B/Y/Z buttons to show the menu on the hand. Don't press the button.
3) While the menu is visible, press the trigger button and hold it halfway down to pin the menu open. As long as the trigger button is pressed halfway, the menu will stay visible.
4) The joystick can then be used to navigate the menu. Left/right changes the selected character, up/down changes the selected option in the menu.
5) Pressing the trigger fully will activate the selected option in the menu.

### Menu
1) The `Hand`, `Mouth` and `Thrust` options will try to find the closest target that makes sense. These options may not activate after clicking them if Cue cannot find a good target. Body parts must be aligned and set up correctly for the proper animation to play, Cue won't move them by itself.

   `Thrust` on females will always start, but works better when in contact with any body part of another character. `Thrust` on males won't start at all if body parts are not in contact.

   The `Mouth` option is not used for kissing. Cue will randomly start the kissing animation between two characters when they're close enough. The `Can kiss` option can be disabled on a character to make sure they never kiss.

2) The `Strapon` option is available on females. It uses the builtin objects in VaM but also supports AmineKunai's clothing item. While the option is active, Cue will treat the character as male for some animations.

3) The next two buttons are used to undress characters. It uses the included `ClothingManager` plugin, which is in a poor state at the moment and has no documentation. It only supports a few builtin clothes out of the box. That plugin can be disabled safely if it gets in the way.

4) When an atom is possessed, Cue treats it as the player. The `Move player` option is then always available at the bottom of the menus for convenience. It sets most joints to `Off` so the atom moves with the camera. Unchecking the option is equivalent to `Key Joints: Control All`. Make sure the option is _unchecked_ if the player is involved in animations.


## Character settings
<a href="https://user-images.githubusercontent.com/65577279/145715093-c5d80dc6-9e01-47f3-9301-67951ec32915.png"><img src="https://user-images.githubusercontent.com/65577279/145715093-c5d80dc6-9e01-47f3-9301-67951ec32915.png" width="200" align="right"></a>

In the Plugin UI, each Person atom in the scene will have its own tab at the top. There is also a `Camera` tab (a pseudo character used by Cue when nothing is possessed), as well as `Misc` and and `Unity` (for debugging).

For each Person tab, there's a `Settings` sub tab. It contains three options:
1) Personality
2) Voice pitch
3) Traits (unused for now)

These settings are remembered between reloads. They're stored in a hidden atom named `cue!config`, which can be safely deleted from the scene if it causes Cue to fail while loading.

There are currently five personalities:
1) Standard: a happy, vanilla character.
2) Tsundere: a character who initially doesn't like the player, but eventually warms up as excitement goes up.
3) Quirky: like standard, but with some different facial expressions.
4) Shy: like standard, but with less smiling.
5) Bored: a mostly unresponsive character who doesn't care much about what's happening.

## Features

### Moods
Characters can be excited, angry or tired. Interacting with them will change the various moods depending on their personality. The character's current mood will affect their facial expressions. The various sliders in the `AI/Mood` tab can be used to experiment.

### Excitement
A system that raises the excited mood depending on the interaction. Excitement can rise when a character is being touched, when the various animations are running or when other characters are being excited. The `AI/Excitement` tab has a technical view of what's currently affecting excitement for this character.

### Body temperature
Body temperature will rise along with excitement. Cue takes over several parameters to control the character's appearance:
1) `Skin Color` in `Skin Materials 1`.
2) `Gloss` in `Skin Materials 2`.
3) `Style Rigidity Rolloff` and `Style Cling` for all hair items.

The `Body/State` tab has a slider to change the body temperature to see its effects.

### Gaze
Characters will look at each other or at body parts, depending on what's going on in the scene. Their personality can make it so they will avoid looking at certain things. The `AI/Gaze` tab has more information about what the character is looking at, as well as some debugging options. The `Dump` tab has a `Gaze` button that shows more technical information.

### Hand linking
Cue will automatically link hands with body parts when they get close enough. For example, moving a character's hand close to their head will set the hand to `Parent Link` and link it to the head. It's not perfect and it can sometimes be annoying. It cannot be turned off for now.

It can also make it impossible to grab the hand again in Play Mode because VaM prioritizes controllers that are `On` over `Parent Link` if more than one controller is close. The hand can always be moved in Edit Mode.

## Licences
Cue is released under [Creative Commons Zero](https://creativecommons.org/share-your-work/public-domain/cc0). This project is in the public domain.

Several excellent plugins are bundled for convenience. Many thanks to these creators.
- [Silver Kiss](https://hub.virtamate.com/resources/silver-kiss.4264/), [Silver HJ](https://hub.virtamate.com/resources/silver-hj.3435/) and [SilverBJ](https://hub.virtamate.com/resources/silverbj.9683/) are originally from [ClockwiseSilver](https://hub.virtamate.com/members/clockwisesilver.5270/), [CC-BY-SA](https://creativecommons.org/use-remix/cc-licenses/#by-sa). I have modified them slightly for performance and added more parameters for integration.
- [Life 13](https://hub.virtamate.com/resources/life.165/) from [MacGruber](https://hub.virtamate.com/members/macgruber.12/), [CC-BY-SA](https://creativecommons.org/use-remix/cc-licenses/#by-sa).
