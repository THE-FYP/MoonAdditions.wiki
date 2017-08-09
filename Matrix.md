# Class matrix

## Static Members
### matrix.new
```lua
Matrix matrix = matrix.new()
```
```lua
Matrix matrix = matrix.new(Matrix matrix)
```
```lua
Matrix matrix = matrix.new(Vector right, Vector up, Vector at, Vector pos)
```
```lua
Matrix matrix = matrix.new(float right_x, float right_y, float right_z, float up_x, float up_y, float up_z, float at_x, float at_y, float at_z, float pos_x, float pos_y, float pos_z)
```
Creates new `matrix` object.

### matrix.from_quat
```lua
Matrix matrix = matrix.from_quat(Quaternion quat)
```
Creates new `matrix` object from [quaternion](Quaternion).

### matrix.from_memory
```lua
Matrix matrix = matrix.from_memory(uint matrix_ptr)
```

## Members
### matrix:get_pointer
```lua
uint ptr = matrix:get_pointer()
```

### matrix:set
```lua
matrix:set(Matrix matrix)
```
```lua
matrix:set(Vector right, Vector up, Vector at, Vector pos)
```
```lua
matrix:set(float right_x, float right_y, float right_z, float up_x, float up_y, float up_z, float at_x, float at_y, float at_z, float pos_x, float pos_y, float pos_z)
```

### matrix:set_rotation_from_quat
```lua
matrix:set_rotation_from_quat(Quaternion quat)
```

### matrix:rotate
```lua
matrix:rotate(float x, float y, float z)
```

### matrix:rotate_x
```lua
matrix:rotate_x(float angle)
```

### matrix:rotate_y
```lua
matrix:rotate_y(float angle)
```

### matrix:rotate_z
```lua
matrix:rotate_z(float angle)
```

### matrix:rotate_around_axis
```lua
matrix:rotate_around_axis(float x, float y, float z, float angle, [int combine_op])
```

### matrix:get_coords_with_offset
```lua
float x, float y, float z = matrix:get_coords_with_offset(float x, float y, float z)
```

### matrix:get_relative_coords
```lua
float x, float y, float z = matrix:get_relative_coords(float x, float y, float z)
```

### matrix:get_angles
```lua
float x, float y, float z = matrix:get_angles()
```

### matrix:get_slerped
```lua
Matrix matrix = matrix:get_slerped(Matrix matrix, float t)
```

### matrix.right
```lua
Vector right = matrix.right
```

### matrix.up
```lua
Vector up = matrix.up
```

### matrix.at
```lua
Vector at = matrix.at
```

### matrix.pos
```lua
Vector pos = matrix.pos
```

### matrix.flags
```lua
uint flags = matrix.flags
```
