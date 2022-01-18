## Intro
Cue is a large plugin with two main purposes: 
1) Make characters react to things: It has moods, excitement, breathing, body temperature and a gaze system.
2) Reduce the number of interactions with the UI: It will show a menu attached to a VR hand with actions, usable with one hand. 

Cue is meant to be retrofitted in already existing scenes: add the plugin preset to all characters and add Cue itself on one character. It will take care of the rest. Characters will immediately have an idle animation, will be looking around at interesting things and will react to touch.


## Dependencies
1) [MacGruber's Life 13](https://hub.virtamate.com/resources/life.165/).
1) [hazmhox's VAMMoan 11](https://hub.virtamate.com/resources/vammoan.3134/).


## Getting started
1) On each person in the scene, load the **plugin preset** `via5-cue-support` from `via5.Cue.1`.
2) Pick _one_ person in the scene and add the Cue plugin from `via5.Cue.1/Cue.cslist`.
3) The Cue plugin must only be added once in a scene.
4) If Person atoms are added, removed or renamed, Cue must be reloaded. It will remember its settings.


## User interface

### On desktop
A HUD will appear on top of the screen. It's always on top and can get in the way. Disabling Cue will hide it.

### In VR
<a href="https://user-images.githubusercontent.com/65577279/145715014-a7226659-530a-4cbd-8ab4-3015933eacc5.png"><img src="https://user-images.githubusercontent.com/65577279/145715014-a7226659-530a-4cbd-8ab4-3015933eacc5.png" width="200" align="right"></a>
The menu is designed to be used with one hand.

1) Switch to Play mode. The menu will not appear in Edit mode.
2) Touch any of the A/B/Y/Z buttons and _wait half a second_ to show the menu on the hand. Don't press the button.
3) While the menu is visible, press the trigger button and hold it halfway down to pin the menu open. As long as the trigger button is pressed halfway, the menu will stay visible.
4) The joystick can then be used to navigate the menu. Left/right changes the selected character, up/down changes the selected option in the menu.
5) Pressing the trigger fully will activate the selected option in the menu.


## Features

### Menu actions
Some of these actions will try to find the closest target that makes sense. These options may not activate after clicking them if Cue cannot find a good target. Body parts must be aligned and set up correctly for the proper animation to play, **Cue won't move them by itself.**

1) `Hand`: Can be activated when either of the character's hands are close to genitals, including their own. The animation will change depending on whether the target is male or female. Cue will use either ClockwiseSilver's plugins or its own animations.

2) `Mouth`: Can be activated when the character's head is close to male genitals. This is not used for kissing, see `Can kiss` below. Cue uses ClockwiseSilver's plugins for this animation.

3) `Thrust`: The behaviour depends on whether the character is male or female and if there's some body part close to their genitals. In general, females can always activate this option, but males will only allow it during penetration. Will play either a frottage or thrust animation.

4) `Can kiss`: Cue will randomly start and stop the kissing animation between two characters when they're close enough. The `Can kiss` option can be disabled on a character to make sure they never kiss. Useful for positioning heads close without having them kiss. Uses ClockwiseSilver's plugins.

5) `Strapon`: Available for females. It uses the builtin object from VaM but also supports AmineKunai's clothing item. While the option is active, Cue will treat the character as male for some animations.

6) The next two buttons are used to undress characters. It uses the included `ClothingManager` plugin, which is in a poor state at the moment and has no documentation. It only supports a few builtin clothes out of the box. That plugin can be disabled safely if it gets in the way.

7) `Move player`: When an atom is possessed, Cue treats it as the player. The `Move player` option is then always available at the bottom of the menus for convenience. It sets most joints to `Off` so the atom moves with the camera. Unchecking the option is equivalent to `Key Joints: Control All`. Make sure the option is _unchecked_ if the player is involved in animations.

### Moods
Characters can be excited, angry or tired. Interacting with them will change the various moods depending on their personality. The character's current mood will affect their facial expressions.

### Excitement
Cue has a complex system to raise or lower the excited mood depending on interactions. Excitement can rise when a character is being touched, when the various animations are running or when other characters are being excited. When excitement reaches its maximum, a climax animation is played and the tired mood temporarily increases.

### Breathing
Cue relies on hazmhox's VAMMoan plugin for breathing and climax sounds. The voice and pitch can be changed in the Cue options or in VAMMoan. Breathing intensity goes up with excitement.

### Body temperature
Body temperature will rise along with excitement. Cue takes over several parameters to control the character's appearance:

1) `Skin Color` in `Skin Materials 1`.
2) `Gloss` in `Skin Materials 2`.
3) `Style Rigidity Rolloff` and `Style Cling` for all hair items.

These can be turned off in the options. They don't always work well with some skin colours and hair items.

### Gaze
Characters will look at each other or at body parts, depending on what's going on in the scene. Their personality can make it so they will avoid looking at certain things. Grabbing a character's head will make it look at the player, which might anger them depending on their personality. Cue relies on MacGruber's Gaze plugin to move the head.

### Hand linking
Cue will automatically link hands with body parts when they get close enough. For example, moving a character's hand close to their head will set the hand to `Parent Link` and link it to the head. It's not perfect and it can sometimes be annoying. It can be turned off in the options.

When a hand is linked to a body part, it can make it impossible to grab the hand again in Play Mode because VaM prioritizes controllers that are `On` over `Parent Link` if more than one controller is close. The hand can always be moved in Edit Mode.

## Settings

### Character settings
<a href="https://user-images.githubusercontent.com/65577279/149850481-7d154613-7b60-4efc-a561-a6533d361535.png"><img src="https://user-images.githubusercontent.com/65577279/149850481-7d154613-7b60-4efc-a561-a6533d361535.png" width="200" align="right"></a>

In the Plugin UI, each Person atom in the scene will have its own tab at the top. These settings are remembered between reloads. It contains three options:
- Personality
- Voice
- Voice pitch
- Traits (unused for now)

There are currently five personalities:
1) Standard: a happy, vanilla character.
2) Tsundere: a character who initially doesn't like the player, but eventually warms up as excitement goes up.
3) Quirky: like standard, but with some different facial expressions.
4) Shy: like standard, but with less smiling.
5) Bored: a mostly unresponsive character who doesn't care much about what's happening.

The `Voice` and `Voice pitch` options are equivalent to VAMMoan's options. They are for convenience only.


### Options

#### Main
<a href="https://user-images.githubusercontent.com/65577279/149850484-63559b8e-6aaa-4b3d-a885-8e581fd668ba.png"><img src="https://user-images.githubusercontent.com/65577279/149850484-63559b8e-6aaa-4b3d-a885-8e581fd668ba.png" width="200" align="right"></a>

- `Global excitement speed`: Changes how fast the excitement goes up for all characters in the scene.
- `Play sfx`: Plays sound effects during hand animations.
- `Skin color` and `Skin gloss`: Whether skin color and gloss change depending on body temperature. May not work well for darker skin colors.
- `Loose hair`: Whether the rigidity rolloff and cling settings of hair items change depending on body temperature. May not work well for some hair items.
- `Hand linking`: Whether automatic hand linking is enabled. Can be annoying.
- `Dev mode`: Enables a bunch of tabs with technical information.
- `Export options` and `Import options`: Allows for importing options in other scenes, especially the custom menu buttons.

#### Menu
<a href="https://user-images.githubusercontent.com/65577279/149850757-87bee348-aea1-4408-9c1c-e66c61154ff3.png"><img src="https://user-images.githubusercontent.com/65577279/149850757-87bee348-aea1-4408-9c1c-e66c61154ff3.png" width="200" align="right"></a>

- `Left hand menu` and `Right hand menu`: Whether the VR menu is enabled on the given hand.
- `Menu delay`: Delay in seconds before showing the VR menu, to avoid inadvertently showing the menu when touching the buttons.
- `Add button`: Adds custom buttons to the VR and desktop menus. Each button has a caption and a standard trigger. `X` deletes the button.

## Licences
Cue is released under [Creative Commons Zero](https://creativecommons.org/share-your-work/public-domain/cc0). This project is in the public domain.

[Silver Kiss](https://hub.virtamate.com/resources/silver-kiss.4264/), [Silver HJ](https://hub.virtamate.com/resources/silver-hj.3435/) and [SilverBJ](https://hub.virtamate.com/resources/silverbj.9683/) are originally from [ClockwiseSilver](https://hub.virtamate.com/members/clockwisesilver.5270/). They are released under [CC-BY-SA](https://creativecommons.org/use-remix/cc-licenses/#by-sa), with permission. I have modified them slightly for performance and added more parameters for integration. 
