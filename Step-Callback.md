The `step callback` is one of the arguments to the `pb_pfe_attack_play` function.

`step callback` executes for every frame of the animation after frame properties from the animation are applied allow custom scripting of an attack beyond what the animation can provide. 

`step callback` accepts a callback function with the following signature `function(PbPfeFrameAtTimeDto)->void`

A common use for this callback is to react to [[Frame Tags]] on the current frame of the animation.