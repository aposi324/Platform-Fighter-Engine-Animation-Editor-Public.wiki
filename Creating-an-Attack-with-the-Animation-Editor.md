## Creating the animation
Follow the installation instructions
***
### Go to animation editor
Set rm_animation_editor to be the first room and run the game
***

### Create the basic animation file
Press "import" to import a sprite asset to the animation window. This will create a basic animation to start from.

You can use the arrow keys to scrub the timeline and '[' ']' to increase or decrease duration of the showing frame.

Click "Save As" and save the animation in your project's included files.
***

### Load the animation in-game
Load the animation into a variable in the figher's init file with the following function call:  

`pb_pfe_load_animation_from_file(working_director + "path_to_animation")`;


Create an attack script and link to it in the character's init file as usual. Call `pb_pfe_attack_play(_animation)` with the appropriate arguments to perform the attack. 

The following is an example attack script that leverages an animation with a tag to time when to create a hitbox.


	function asc_atk_example_fair()
	{
		if (cancel_ground_check())
			return;
	
		var _phase = argument_count > 0 ? argument[0] : attack_phase;

		var _startup_callback = function()
		{
		    landing_lag = 12;
		    speed_set(0, -1, true, true);
		}
	
		/// @param {Struct.PbPfeFrameAtTimeDto} _frame_dto
		var _step_callback = function(_frame_dto)
		{
			friction_gravity(air_friction, grav, max_fall_speed);
			fastfall_attack_try();
			allow_hitfall();
			aerial_drift();
		
			// Demonstration of using tags to time when an event should happen
			// "is_fresh" is true when it's the first frame that a given keyframe is visible
			// First hitbox
			if (_frame_dto.is_fresh && _frame_dto.frame.has_tag("first_hitbox"))
				var _hitbox1 = hitbox_create_melee(62, -25, 0.7, 0.7, 16, 7.7, 1.4, 5, 60, 3, SHAPE.circle, 0);
		
			move();
		}
	
	
		var _end_callback = function(_frame_dto)
		{
			show_debug_message("It's the last frame!");
		}
	
		var _frame_dto = pb_pfe_attack_play(fair_animation, _phase, PLAYER_STATE.aerial, _startup_callback,_step_callback,_end_callback);
	}