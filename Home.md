# Platform Fighter Engine Animation Editor
## Overview
The platform fighter animation editor allows users to create animations (primarily attack animations) in a visual editor and run them in-game with minimal scripting. It is designed to be useful from its early stages of development by leveraging a tag system to allow programmers to react to moments in the animation in GML scripts, meaning functionality does not need to be in the editor itself to be implemented in-game in a fairly friendly way without relying on magic numbers such as timer values.

The editor is implemented as an in-game room so that it can have access to all assets in a PFE project.

## Getting Started
### Getting the project ready
- Download the [latest release](https://github.com/aposi324/Platform-Fighter-Engine-Animation-Editor-Public/releases/latest)
- Follow the [[installation instructions|Installation]]
### Access the editor
Either set the editor as the first room (before the init room) in the GM editor or add the following script to a key press event on the `obj_game_window` object to be able to access it in-game without modifying room order, if debug mode is enabled.
```
if (setting().debug_mode_enable)
{
	if (room == rm_animation_editor)
	{
		pb_pfe_return_from_animation_editor_room();	
	} else 
	{
		pb_pfe_goto_animation_editor_room();	
	}
}
```
### Create a basic attack
- Follow the [Creating a Basic Attack](https://github.com/aposi324/Platform-Fighter-Engine-Animation-Editor-Public/wiki/Creating-a-Basic-Attack) guide
- There is an example attack script called `blocky_utilt_editor` that can be used to learn. More will be added in the future. Note that you will need to add the included files into your Data Files in your project.


## Reporting Issues or Requested features
Use the Issues tab on this github repo to report bugs or request features