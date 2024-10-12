The following dependencies must be installed in your PFE project for the animation editor to function.
***
[Emu](https://github.com/DragoniteSpam/Emu) - a GUI toolkit for GameMaker, which is heavily leveraged by the editor window.

[JsonStruct](https://github.com/dicksonlaw583/JsonStruct) - JSON serializer and deserializer for GameMaker Studio. This is used to create "pretty-printed" JSON to write to files for saving animations, which is important to make version control work well with the generated files. This will not be necessary if PFE gets updated to work with the latest versions of GMS, which have better built in JSON.