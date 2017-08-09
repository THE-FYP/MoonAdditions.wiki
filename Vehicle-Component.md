# Functions
## get_vehicle_component
```lua
VehicleComponent component = get_vehicle_component(Vehicle handle, string component_name)
```
Gets vehicle component by its name and returns [`vehicle_component`](Vehicle-Component#class-vehicle_component) object.
Returns `nil` on failure.

## get_vehicle_components
```lua
table<VehicleComponent> components = get_vehicle_components(Vehicle handle)
```
Gets all root vehicle components and returns them within a lua table.

## get_all_vehicle_components
```lua
table<VehicleComponent> components = get_all_vehicle_components(Vehicle handle)
```
Gets all vehicle components and returns them within a lua table.

# Class vehicle_component
## Static Members
### vehicle_component.from_memory
```lua
VehicleComponent component = vehicle_component.from_memory(uint vehicle_ptr, uint rwframe_ptr)
```

## Members
### component:get_pointer
```lua
uint ptr = component:get_pointer()
```

### component.name
```lua
string name = component.name
```

### component.matrix
```lua
Matrix matrix = component.matrix
```

### component.modeling_matrix
```lua
Matrix matrix = component.modeling_matrix
```

### component:set_visibility
```lua
component:set_visibility(int visibility_state)
```

### component:set_alpha
```lua
component:set_alpha(int alpha)
```

### component.child
```lua
VehicleComponent component = component.child
```
Returns `nil` on failure.

### component.parent
```lua
VehicleComponent component = component.parent
```
Returns `nil` on failure.

### component.next
```lua
VehicleComponent component = component.next
```
Returns `nil` on failure.

### component:get_objects
```lua
table<VehicleAtomic> objects = component:get_objects()
```

### component:get_child_components
```lua
table<VehicleComponent> components = component:get_child_components()
```

# Class vehicle_atomic_object
## Static Members
### vehicle_atomic_object.from_memory
```lua
VehicleAtomic object = vehicle_atomic_object.from_memory(uint vehicle_ptr, uint rpatomic_ptr)
```

## Members
### object:get_pointer
```lua
uint ptr = object:get_pointer()
```

### object:hide
```lua
object:hide(bool hide)
```

### object:get_atomic_flag
```lua
bool value = object:get_atomic_flag(uint flag)
```

### object:set_atomic_flag
```lua
object:set_atomic_flag(uint flag, bool value)
```

### object:get_materials
```lua
table<VehicleMaterial> materials = object:get_materials()
```

# Class vehicle_object_material
## Static Members
### vehicle_object_material.from_memory
```lua
VehicleMaterial material = vehicle_object_material.from_memory(uint vehicle_ptr, uint rpmaterial_ptr, uint rpgeometry_ptr)
```

## Members
### material:get_pointer
```lua
uint ptr = material:get_pointer()
```

### material:set_color
```lua
material:set_color(int r, int g, int b, int a)
```

### material:get_color
```lua
int r, int g, int b, int a = material:get_color()
```

### material:reset_color
```lua
material:reset_color()
```

### material:set_texture
```lua
material:set_texture(Texture texture)
```

### material:get_texture
```lua
Texture texture = material:get_texture()
```
Returns `nil` on failure.

### material:reset_texture
```lua
material:reset_texture()
```

# Enums
## component_state
- `DISABLED`
- `ENABLED`
- `DAMAGED`
