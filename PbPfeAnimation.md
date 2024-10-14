The root struct that represents animations that the animation editor creates. This struct gets serialized to JSON and saved to the disk to later be loaded by the game for use in the animation editor runtime. The saved JSON omits some fields that are populated as a cache in the runtime.
# Constructor
### PbPfeAnimation(_source = undefined)

| Parameter | Type   | Description                                                                                                    |
| --------- | ------ | -------------------------------------------------------------------------------------------------------------- |
| _source   | Struct | Optional untyped struct to create typed `PbPfeAnimatio` struct form. Usually used for loading from saved JSON. |

# Methods

### PbPfeAnimation::get_sprite_asset()
*Returns: Asset.GMSprite* 

Get the asset index for the default sprite of the animation. The asset index should already by calculated from the initialization process, but if it's not this function will also attempt to obtain the asset index and store it in the `sprite_asset` backing variable.
***
### PbPfeAnimation::get_frames()
*Returns: Array<Struct.[[PbPfeAnimationFrame]]>*

Gets the array of frames defined in the animation.
***
### PbPfeAnimation::get_frame_by_index(\_index)
*Returns: [[PbPfeAnimationFrame]]*

Get a frame by its index in the frames array. Use `get_frame_at_time` to get a frame by what frame it should display at in the animation.
***
### PbPfeAnimation::get_flattened_frames()
*Returns: Array<Struct.[[PbPfeAnimationFrame]]>*

Gets a flattened version of the frames array, meaning that each index corresponds with a given timer value, allowing easy access to the animation state at a given time.
***
### PbPfeAnimation::get_frame_at_time(\_time)
*Returns: [[PbPfeFrameAtTimeDto]]*

| Parameter | Type | Description                                                 |
| --------- | ---- | ----------------------------------------------------------- |
| \_time    | real | The timer value (in frames) at which to retrieve the frame. |

Gets a Struct describing a frame at a given point in the animation by the number of frames the animation has progressed.
***
### PbPfeAnimation::get_duration()
*Returns: Real*

Get the duration of the animation in frames
***

### PbPfeAnimation::get_keyframes_count()
*Returns: Real*

Get the number of key frames in the animation. Note that this value is potentially different than the duration of the animation.
***

### PbPfeAnimation::get_last_keyframe()
*Returns: [[PbPfeFrameAtTimeDto]]*

Get a description of the last frame of the animation, including a reference to the frame itself.
***

### PbPfeAnimation::get_keyframe_details_at_index()
*Returns: PbPfeFrameAtTimeDto*

| Paramater | Type | Description                                                                                                                                         |
| --------- | ---- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| \_index   | Real | The index of the frame to retrieve. Note that this is the index of the frame in the frames array, not the time at which it occurs in the animation. |

Get description of the frame at a given index, including a reference to the frame itself. 
***
### PbPfeAnimation::insert_frame(\_index, \_frame)
*Returns: void*

| Parameter | Type                    | Description                                                    |
| --------- | ----------------------- | -------------------------------------------------------------- |
| \_index   | real                    | The index at which to insert the frame into the `frames` array |
| \_frame   | [[PbPfeAnimationFrame]] | The frame to insert                                            |

Inserts a frame at a given index.
***
### PbPfeAnimation::is_finished_at_time(\_time)
*Returns: bool*

| Parameter | Type | Description                                                 |
| --------- | ---- | ----------------------------------------------------------- |
| \_time    | real | The time, in frames, to check if the animation is finished. |

Returns whether the animation is finished at given timer value.
