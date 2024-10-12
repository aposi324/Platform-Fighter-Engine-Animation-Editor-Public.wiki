# Platform Fighter Engine Animation Editor
## Overview
The platform fighter animation editor allows users to create animations (primarily attack animations) in a visual editor and run them in-game with minimal scripting. It is designed to be useful from its early stages of development by leveraging a tag system to allow programmers to react to moments in the animation in GML scripts, meaning functionality does not need to be in the editor itself to be implemented in-game in a fairly friendly way without relying on magic numbers such as timer values.

The editor is implemented as an in-game room so that it can have access to all assets in a PFE project.