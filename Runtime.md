The runtime is a collection of functions that leverage the [[PbPfeAnimation]] struct to simplify the scripting of attacks and animations.

### pb_pfe_get_animation_frame(\_animation, \_timer)
Returns: [[PbPfeFrameAtTimeDto]]

| Parameter     | Type               | Description                                             |
| ------------- | ------------------ | ------------------------------------------------------- |
| `_animation_` | [[PbPfeAnimation]] | Animation from which the frame information is retrieved |

Retrieve the active keyframe at a given time with additional data relating to the exact timer value, such as if the timer value represents the first frame the keyframe is active.

Intended for internal use by the runtime, but may be handy to call manually from time to time.


##### Example Usage
```
utilt_animation = pb_pfe_load_animation_from_file(working_directory + "example/animation_editor/anim_blocky_utilt.json");
```
***
### pb_pfe_apply_animation_frame(\_frame_dto, \_callback)
Returns: `void`

| Parameter    | Type                            | Default Value | Description                                                                                 |
| ------------ | ------------------------------- | ------------- | ------------------------------------------------------------------------------------------- |
| `_frame_dto` | [[PbPfeFrameAtTimeDto]]         | `N/A`         | Struct representing the current frame, used to determine what to apply.                     |
| `_callback`  | `function(PbPfeFrameAtTimeDto)` | `pb_pfe_null` | Callback function to perform additional actions after the automatic properties are applied. |
|              |                                 |               |                                                                                             |

Applies a specific animation frame to the character state. Intended for internal use by the runtime, but may be handy to call manually from time to time.
***
### pb_pfe_attack_play(\_animation, \_phase, \_return_state, \_startup_callback, \_step_callback, \_end_callback)
Returns: [[PbPfeFrameAtTimeDto]] - The frame that was played back at the current invocation.

| Parameter           | Type                            | Default Value | Description                                                                |
| ------------------- | ------------------------------- | ------------- | -------------------------------------------------------------------------- |
| `_animation`        | [[PbPfeFrameAtTimeDto]]         | `N/A`         | Reference to animation struct to use                                       |
| `_phase`            | `function(PbPfeFrameAtTimeDto)` | `N/A`         | Animation phase. Really only matters if it's startup (first frame) or not. |
| `_return_state`     | `Enum.PLAYER_STATE` \| `real`   | N/A           | State to return to when the animation is done                              |
| `_startup_callback` | `function(PbPfeFrameAtTimeDto)` | `pb_pfe_null` | Callback function for actions to perform on the first frame                |
| `_step_callback`    | `function(PbPfeFrameAtTimeDto)` | `pb_pfe_null` | Callback fucntion for actions to perform on every frame                    |
| `_end_callback`     | `function(PbPfeFrameAtTimeDto)` | `pb_pfe_null` | Callback function for actions to perform on the last frame                 |


##### Example Usage
```
/*	
Calling this function updates the players sprite and state, and returns a struct with information about the current frame
That can then be used to decide what next to do
The coder can either use the startup, step, and end callbacks with that information, or can call this function and use the result.
The function can be called without the callbacks.
This function also manages the timer and ending the attack. Eventually most simple toggles for common actions should be part of the animation
struct itself. 
*/
var _frame_dto = pb_pfe_attack_play(fair_animation,_phase,PLAYER_STATE.aerial,
	_startup_callback,_step_callback,pb_pfe_null);
```
