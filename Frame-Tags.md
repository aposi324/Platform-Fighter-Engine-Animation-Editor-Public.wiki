## Overview
`Tags` allow a script (usually an attack script) to respond to certain "events" in an animation without needing to refer to a specific timer or frame value. `Tags` are essentially just strings associated with a given frame.

## Adding Tags to a Frame
To add a tag to a frame, navigate to Frame->Tags and click the `Add New` button and enter the tag text.
![tags_first_hitbox](https://github.com/user-attachments/assets/04a2c123-003c-4a45-9220-51fce22f944d)

## Using Tags in Attack Scripts
Below is an example of a [[Step Callback]] function that utilizes tags to time when to create a hitbox.
```
var _step_callback = function(_frame_dto)
{
	/* 
	Demonstration of using tags to time when an event should happen
	"is_fresh" is true when it's the first frame that a given keyframe is visible 
	*/
	if (_frame_dto.is_fresh && _frame_dto.frame.has_tag("first_hitbox"))
	{
		// Here we create a hitbox on the frame that has the "first_hitbox" tag
		var _hitbox1 = hitbox_create_melee(62, -25, 0.7, 0.7, 16, 7.7, 1.4, 5, 60, 3, SHAPE.circle, 0);						
	}
}
```