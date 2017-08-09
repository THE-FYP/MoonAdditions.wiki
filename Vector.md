# Class vector3d

## Static Members
### vector3d.new
```lua
Vector vector = vector3d.new()
```
```lua
Vector vector = vector3d.new(float x, float y, float z)
```
```lua
Vector vector = vector3d.new(Vector vector)
```
Creates new `vector3d` object.

### vector3d.from_memory
```lua
Vector vector = vector3d.from_memory(uint vector_ptr)
```

## Members
### vector:get_pointer
```lua
uint ptr = vector:get_pointer()
```

### vector.x
```lua
float x = vector.x
```

### vector.y
```lua
float y = vector.y
```

### vector.z
```lua
float z = vector.z
```

### vector:get
```lua
float x, float y, float z = vector:get()
```

### vector:set
```lua
vector:set(float x, float y, float z)
```

### vector:magnitude
```lua
float value = vector:magnitude()
```

### vector:magnitude2d
```lua
float value = vector:magnitude2d()
```

### vector:normalize
```lua
vector:normalize()
```
