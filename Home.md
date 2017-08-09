Welcome to the MoonAdditions wiki!  
---
Please see the [Readme](/THE-FYP/MoonAdditions/blob/master/README.md) for description and brief feature overview. [Examples](https://github.com/THE-FYP/MoonAdditions/tree/master/examples) are also may be helpful.  
Here you can find information about all scripting features that MoonAdditions adds.  

Descriptions are still incomplete and may contain mistakes, feel free helping the project by contributing to the wiki.

## Reference
**Note:** all `*.from_memory` functions do not take ownership of memory objects, they just provide high-level interface between lua and object in memory, so if you need copy of vector/matrix/quaterion (other classes don't provide copy constructors by obvious reason) in memory use copy constructor of these classes (e.g. `local vec_copy = vector3d.new(vector3d.from_memory(some_vec_ptr))`).
- [[General Functions]]
- [[Vehicle Component]]
- [[Char Bone]]
- [[Textdraw]]
- [[Texture]]
- [[TXD]]
- [[2D Shape]]
- [[Vector]]
- [[Quaternion]]
- [[Matrix]]

### Enums
- [[blend_method|2D-Shape#blend_method]]
- [[primitive_type|2D-Shape#primitive_type]]
- [[bone_id|Char-Bone#bone_id]]
- [[car_light|General-Functions#car_light]]
- [[collision_check_flag|General-Functions#collision_check_flag]]
- [[entity_class|General-Functions#entity_class]]
- [[entity_type|General-Functions#entity_type]]
- [[light_type|General-Functions#light_type]]
- [[shadow_texture|General-Functions#shadow_texture]]
- [[shadow_type|General-Functions#shadow_type]]
- [[vehicle_class|General-Functions#vehicle_class]]
- [[vehicle_subclass|General-Functions#vehicle_subclass]]
- [[vehicle_dummy|General-Functions#vehicle_dummy]]
- [[vehicle_window|General-Functions#vehicle_window]]
- [[op_combine_type|Quaternion#op_combine_type]]
- [[font_align|Textdraw#font_align]]
- [[font_style|Textdraw#font_style]]
- [[component_state|Vehicle-Component#component_state]]
