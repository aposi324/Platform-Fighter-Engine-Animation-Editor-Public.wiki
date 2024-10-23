### pb_pfe_load_animation_from_file(\_file_name)
Returns: `Struct.PbPfeAnimation`

| Parameter   | Type   | Description                   |
| ----------- | ------ | ----------------------------- |
| `_file_name` | `string` | Path to the json file to load |

Load a saved PFE Animation Editor JSON file from the disk into a typed `PbPfeAnimation` struct.

##### Example Usage
```
utilt_animation = pb_pfe_load_animation_from_file(working_directory + "example/animation_editor/anim_blocky_utilt.json");
```
***
### pb_pfe_load_struct_from_file(\_file_name)
Returns: `Struct.PbPfeAnimation`

| Parameter   | Type   | Description                   |
| ----------- | ------ | ----------------------------- |
| `_file_name` | `string` | Path to the json file to load |

Load a saved PFE Animation Editor JSON file from the disk into an untyped struct exactly as it is stored on the disk.