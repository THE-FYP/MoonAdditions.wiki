# Functions
## load_txd
```lua
Txd txd = load_txd(string file_path, string name)
```
Loads texture dictionary from TXD file and returns new [`txd`](#class-txd) object. Returns `nil` on failure.

## get_txd
```lua
Txd txd = get_txd(string name)
```
```lua
Txd txd = get_txd(int id)
```
Searches for already loaded txd by name or identifier and returns new [`txd`](#class-txd) object without taking ownership on texture dictionary.  
Returns `nil` on failure.

# Class txd
## Static Members
### txd.from_memory
```lua
Txd txd = txd.from_memory(uint rwtexdictionary_ptr)
```

## Members
### txd:get_pointer
```lua
uint ptr = txd:get_pointer()
```

### txd.id
```lua
int id = txd.id
```

### txd.name
```lua
string name = txd.name
```

### txd:get_texture
```lua
Texture texture = txd:get_texture(string name)
```
Returns `nil` on failure.
