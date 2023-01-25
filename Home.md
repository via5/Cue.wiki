## Intro
Cue is a large plugin with two main purposes:

1. Make characters react to things: It has moods, excitement, breathing, body temperature and a gaze system.
2. Reduce the number of interactions with the UI: It will show a menu attached to a VR hand with actions, usable with one hand.

Cue is meant to be retrofitted in already existing scenes: add the plugin preset to all characters and add Cue itself on one character. It will take care of the rest. Characters will immediately have an idle animation, will be looking around at interesting things and will react to touch.

## Dependencies
- [MacGruber's Life 13](https://hub.virtamate.com/resources/life.165/).
- [hazmhox's VAMMoan 11](https://hub.virtamate.com/resources/vammoan.3134/).
- [ToumeiHitsuji's DiviningRod](https://hub.virtamate.com/resources/diviningrod.8992/)

Getting started
1. On each person in the scene, load the **Plugin PRESET** `via5-cue-support` from `via5.Cue.3`. Note that this is a Plugin Preset, not a plugin.
2. Pick one person in the scene and add the Cue plugin from `via5.Cue.3/Cue.cslist`.
3. The Cue plugin must only be added once in a scene.
4. If Person atoms are added, removed or renamed, Cue must be reloaded. It will remember its settings.

For existing scenes, the preset can be reloaded on each atom (use merge load to avoid losing other plugins), or the new dependencies can be added manually. It might be easier to just remove all the plugins from an atom and reload the preset instead.

## User interface

### On desktop
A HUD will appear on top of the screen. It's always on top and can get in the way. Disabling Cue will hide it.

### In VR
<a href="https://raw.githubusercontent.com/via5/Cue/master/doc/vr-menu.png"><img src="https://raw.githubusercontent.com/via5/Cue/master/doc/vr-menu.png" width="200" align="right"></a>
The menu is designed to be used with one hand.

1. Switch to Play mode. The menu will not appear in Edit mode.
2. Touch any of the A/B/Y/Z buttons and _wait half a second_ to show the menu on the hand. Don't press the button.
3. While the menu is visible, press the trigger button and hold it halfway down to pin the menu open. As long as the trigger button is pressed halfway, the menu will stay visible.
4. The joystick can then be used to navigate the menu. Left/right changes the selected character, up/down changes the selected option in the menu.
5. Pressing the trigger fully will activate the selected option in the menu.

## Features

### Menu actions
Some of these actions will try to find the closest target that makes sense. These options may not activate after clicking them if Cue cannot find a good target. Body parts must be aligned and set up correctly for the proper animation to play, Cue won't move them by itself.

The Hand and Head actions will be triggered automatically when body parts are moved close enough. This can be disabled in the options.

- `Hand`: Can be activated when either of the character's hands are close to genitals, including their own. The animation will change depending on whether the target is male or female. Cue will use either ClockwiseSilver's HJ plugin or its own animations.
- `Head`: Can be activated when the character's head is close to male genitals. This is not used for kissing, see `Can kiss` below. Cue uses ClockwiseSilver's BJ plugin for this animation.
- `Thrust`: Can be activated if the character is either penetrating or is being penetrated by another character. If there is no clear penetration, the action won't start.
- `Trib` Like Thrust, but will always start. Cue will still attempt to find a target person by looking at what's close to the genitals, but will start regardless.
- `Can kiss`: Cue will randomly start and stop the kissing animation between two characters when they're close enough. The `Can kiss` option can be disabled on a character to make sure they never kiss. Useful for positioning heads close without having them kiss. Uses ClockwiseSilver's plugins.
- `Move player`: When an atom is possessed, Cue treats it as the player. The `Move player` option is then always available at the bottom of the menus for convenience. It sets most joints to `Off` so the atom moves with the camera. Unchecking the option is equivalent to `Key Joints: Control All`. Make sure the option is **unchecked** if the player is involved in animations.


### Moods
Characters can be happy, excited, angry, surprised or tired. Interacting with them will change the various moods depending on their personality. The character's current mood will affect their facial expressions.

### Excitement
Cue has a complex system to raise or lower the excited mood depending on interactions. Excitement can rise when a character is being touched, when the various animations are running or when other characters are being excited. When excitement reaches its maximum, a climax animation is played and the tired mood temporarily increases.

There is some collision detection between body parts and excitement will rise automatically if something rubs against genitals fast enough.

### Breathing
Cue relies on hazmhox's VAMMoan plugin for breathing and climax sounds. Breathing intensity goes up with excitement. If a character's neck is being grabbed, it won't be able to breathe, changing skin colour and affecting voice and expressions.

### Body temperature
Body temperature will rise along with excitement. Cue takes over several parameters to control the character's appearance:

- `Skin Color` in `Skin Materials 1`.
- `Gloss` in `Skin Materials 2`.
- `Style Rigidity Rolloff` and `Style Cling` for all hair items.

These can be turned off in the options. They don't always work well with some skin colours and hair items.

### Gaze
Characters will look at each other or at body parts, depending on what's going on in the scene. Their personality can make it so they will avoid looking at certain things. Grabbing a character's head will make it look at the player, which might anger them depending on their personality. Cue relies on MacGruber's Gaze plugin to move the head.

#### Custom targets ####
<a href="https://raw.githubusercontent.com/via5/Cue/master/doc/custom-target.png"><img src="https://raw.githubusercontent.com/via5/Cue/master/doc/custom-target.png" width="400" align="right"></a>
Custom targets can be added to a scene so that characters will look at them.

1. Add a new `UIText` atom, from the `Misc` section.
2. Change its name so it starts with `cue.gaze`. Multiple targets could be named `cue.gaze1`, `cue.gaze2`, etc., as long as the name starts with `cue.gaze`.
3. Select the `UIText` atom and write three lines of text:
    1. The first line can either contain the name of a Person atom or the text `all`. If the text is the name of a Person atom, only this atom will look at this target. If the text is `all`, all characters will look at it.
    2. The second line must be a decimal number for the _weight_ of the target. A value of `1.0` should make characters look at the target once in a while if they're not busy. Higher values increase the chances of characters looking at this target. For example, a value of `100.0` should make it so that characters will pretty much always look at it.
    3. The third line can be `exclusive` or empty. If the text is `exclusive`, Cue will disable all other default targets and characters will only look at this atom. If there are multiple exclusive, custom targets, characters will pick one at random based on their weight.
4. Set the `Image Alpha` and `Text Alpha` settings to `0` to hide the atom in the scene.

### Hand linking
Cue will automatically link hands with body parts when they get close enough. For example, moving a character's hand close to their head will link the hand to the head. It's not perfect and it can sometimes be annoying. It can be turned off in the options. Cue does not use VaM's Parent Link for this, it has its own implementation.

## Settings

### Character settings
<a href="https://raw.githubusercontent.com/via5/Cue/master/doc/script-ui.png"><img src="https://raw.githubusercontent.com/via5/Cue/master/doc/script-ui.png" width="200" align="right"></a>

In the Plugin UI, each Person atom in the scene will have its own tab at the top. These settings are remembered between reloads.

#### Personality
There are currently eight personalities:

- Angry: tends to have angry expressions.
- Annoyed: tends to have slightly angry expressions.
- Bored: a mostly unresponsive character who doesn't care much about what's happening.
- Quirky: like standard, but with some different facial expressions like corner smiles.
- Shy: like standard, but with less smiling. Tends to avoid the player's gaze.
- Sleeping: eyes closed, expressionless, all joints off (unless _Load pose_ is unchecked).
- Standard: a happy, vanilla character.
- Tsundere: a character who initially doesn't like the player, but eventually warms up as excitement goes up.

The _Load pose_ checkbox controls whether joints are affected by the personality. If checked, all personalities except _Sleeping_ will set `Key Joints: Control All` when loaded, and _Sleeping_ will turn all joints off.

#### Max excitement
The character's excitement will never rise above this value. If the value is less than `100%`, the character will never orgasm.

#### Traits
Unused for now.

#### Strapon
If checked, the character will have a strapon. It uses the builtin dildo object from VaM but also supports AmineKunai's clothing item. While the option is active, Cue will treat the character as male for some animations. If the `Strapon physical` option is set the main options, the strapon will be treated the same as genitals for excitement.

### Character animations
<a href="https://github.com/via5/Cue/blob/master/doc/script-ui-animations.png"><img src="https://github.com/via5/Cue/blob/master/doc/script-ui-animations.png" width="200" align="right"></a>
This controls whether Cue's animations are played for events and allows for setting start/end actions for these events. For example, to replace the Thrust animation, `Play animation` should be unchecked and actions should be added to start and end a custom animation.

<br><br><br><br><br>

### Options

#### Main
<a href="https://raw.githubusercontent.com/via5/Cue/master/doc/script-ui-options-main.png"><img src="https://raw.githubusercontent.com/via5/Cue/master/doc/script-ui-options-main.png" width="200" align="right"></a>

- `Global excitement speed`: Changes how fast the excitement goes up for all characters in the scene.
- `Auto hands` and `Auto head`: Whether to start events automatically when a hand or head is close to genitals.
- `Hand linking`: Whether automatic hand linking is enabled. Can be annoying.
- `Choking`: Whether characters stop breathing when their neck is grabbed. This is simulated and playful, no characters are harmed by this feature.
- `Strapon physical`: Treats strapons the same as genitals instead of limiting their impact on excitement.
- `Ignore camera`: When enabled, characters will never look at the camera.
- `Dev mode`: Enables a bunch of tabs with technical information.
- `Export options` and `Import options`: Allows for importing options in other scenes, especially the custom menu buttons.

#### Integration
<a href="https://raw.githubusercontent.com/via5/Cue/master/doc/script-ui-options-integration.png"><img src="https://raw.githubusercontent.com/via5/Cue/master/doc/script-ui-options-integration.png" width="200" align="right"></a>

- `Auto left hand` and `Auto right hand`: Whether Cue automatically toggles these options in Divining Rod when the appropriate HJ event is started. Divining Rod and ClockwiseSilver's HJ plugin don't always play nice together and so these options can be turned off.

<br><br><br><br><br><br><br>

#### Finish
<a href="https://raw.githubusercontent.com/via5/Cue/master/doc/script-ui-options-finish.png"><img src="https://raw.githubusercontent.com/via5/Cue/master/doc/script-ui-options-finish.png" width="200" align="right"></a>
Controls what happens when the `Finish` button is clicked. Normally, all characters involved with the player will climax (except for some personalities like _Sleeping_) and all events will then stop.

When the `Finish` button is clicked, there's an initial delay during which everything continues normally. After this delay, all characters involved with the player will have their excitement value rise to 100% over a short time and will then climax. At that point, all events are stopped.

- `Initial delay`: Nothing will happen during this time, it's like a countdown.
- `Time to orgasm`: Time during which excitement will ramp up to 100% and then climax.
- `Look at player`:
    - `Do nothing`: Characters will not prioritize looking at the player.
    - `Look at player if involved`: Involved characters will instantly look at the player.
    - `Everybody look at player`: All characters in the scene will instantly look at the player.
    - `Use personality`: Involved characters will instantly look at the player unless their personality forbids it (like _Sleeping_).
- `Orgasms`:
    - `Do nothing`: Characters will not climax.
    - `Force orgasm if involved with player`: Involved characters will orgasm after `Time to orgasm` has elapsed.
    - `Force orgasm for everybody`: All characters will orgasm after `Time to orgasm` has elapsed.
    - `Use personality`: Involved characters will orgasm after `Time to orgasm` has elapsed unless their personality forbids it (like _Sleeping_ or _Bored_).
- `Events`:
    - `Do nothing`: Events will continue running.
    - `Stop events if involved with player`: Involved characters will have all their events stopped.
    - `Stop events for everybody`: All characters will have their events stopped.
    - `Trigger`: Custom events when Finishing starts. Events are fired as soon as the button is clicked.

#### Effects
<a href="https://raw.githubusercontent.com/via5/Cue/master/doc/script-ui-options-effects.png"><img src="https://raw.githubusercontent.com/via5/Cue/master/doc/script-ui-options-effects.png" width="200" align="right"></a>
Controls various visual effects on characters.

- `Skin color` and `Skin gloss`: Whether skin color and gloss change depending on body temperature. May not work well for darker skin colors.
- `Loose hair`: Whether the rigidity rolloff and cling settings of hair items change depending on body temperature. May not work well for some hair items.

<br><br>

#### Sound
<a href="https://raw.githubusercontent.com/via5/Cue/master/doc/script-ui-options-sound.png"><img src="https://raw.githubusercontent.com/via5/Cue/master/doc/script-ui-options-sound.png" width="200" align="right"></a>

- `Play HJ sounds`: Whether sounds are played during the Hand event.
- `Play BJ sounds`: Whether sounds are played during the Head event.
- `Play kissing sounds`: Whether sounds are played during kissing.
- `Mute possessed atom`: Whether the possessed atom should be muted.

<br><br><br>

#### Menu
<a href="https://github.com/via5/Cue/blob/master/doc/script-ui-options-menu.png"><img src="https://github.com/via5/Cue/blob/master/doc/script-ui-options-menu.png" width="200" align="right"></a>

- `Left hand menu` and `Right hand menu`: Whether the VR menu is enabled on the given hand.
- `Menu delay`: Delay in seconds before showing the VR menu, to avoid inadvertently showing the menu when touching the buttons.
- `Add button`: Adds custom buttons to the VR and desktop menus. Each button has a caption and a standard trigger. `X` deletes the button.

<br><br><br><br>

## Licences
Cue is released under [Creative Commons Zero](https://creativecommons.org/share-your-work/public-domain/cc0). This project is in the public domain.

[Silver Kiss](https://hub.virtamate.com/resources/silver-kiss.4264/), [Silver HJ](https://hub.virtamate.com/resources/silver-hj.3435/) and [SilverBJ](https://hub.virtamate.com/resources/silverbj.9683/) are originally from [ClockwiseSilver](https://hub.virtamate.com/members/clockwisesilver.5270/). They are released under [CC-BY-SA](https://creativecommons.org/use-remix/cc-licenses/#by-sa), with permission. I have modified them slightly for performance and added more parameters for integration. 
