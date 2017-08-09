# Class quaternion

## Static Members
### quaternion.new
```lua
Quaternion quat = quaternion.new()
```
```lua
Quaternion quat = quaternion.new(Quaternion quat)
```
```lua
Quaternion quat = quaternion.new(Vector vec, float w)
```
```lua
Quaternion quat = quaternion.new(float x, float y, float z, float w)
```
```lua
Quaternion quat = quaternion.new(Matrix matrix)
```
Creates new `quaternion` object.

### quat.from_euler
```lua
Quaternion quat = quat.from_euler(float x, float y, float z)
```
Creates new `quaternion` object from the Euler angles.

### quaternion.from_memory
```lua
Quaternion quat = quaternion.from_memory(uint quat_ptr)
```

# Members
### quat:get_pointer
```lua
uint ptr = quat:get_pointer()
```

### quat:set
```lua
quat:set(Quaternion quat)
```
```lua
quat:set(Vector vec, float w)
```
```lua
quat:set(float x, float y, float z, float w)
```
```lua
quat:set(Matrix matrix)
```

### quat:get
```lua
float x, float y, float z, float w = quat:get()
```

### quat:rotate
```lua
quat:rotate(float x, float y, float z, float angle, [int combine_op])
```

### quat:normalize
```lua
quat:normalize()
```

### quat:get_normalized
```lua
Quaternion quat = quat:get_normalized()
```

### quat:get_slerped
```lua
Quaternion quat = quat:get_slerped(Quaternion quat, float t)
```

### quat:get_euler
```lua
float x, float y, float z = quat:get_euler()
```

### quat.x
```lua
float x = quat.x
```

### quat.y
```lua
float y = quat.y
```

### quat.z
```lua
float z = quat.z
```

### quat.w
```lua
float w = quat.w
```

# Enums
## Enum op_combine_type
- `REPLACE`
- `PRE_CONCAT`
- `POST_CONCAT`