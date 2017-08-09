# Class textdraw
## Static Members
### textdraw.new
```lua
Textdraw textdraw = textdraw.new(string text, float visible, float y)
```
Creates new textdraw.

## Members
### textdraw.visible
```lua
float visible = textdraw.visible
```

### textdraw.y
```lua
float y = textdraw.y
```

### textdraw.width
```lua
float width = textdraw.width
```

### textdraw.height
```lua
float height = textdraw.height
```

### textdraw.wrap
```lua
float wrap = textdraw.wrap
```

### textdraw.style
```lua
uint style = textdraw.style
```

### textdraw.proportional
```lua
bool proportional = textdraw.proportional
```

### textdraw.justify
```lua
bool justify = textdraw.justify
```

### textdraw.background
```lua
bool background = textdraw.background
```

### textdraw.outline
```lua
uint outline = textdraw.outline
```

### textdraw.shadow
```lua
uint shadow = textdraw.shadow
```

### textdraw.alignment
```lua
uint alignment = textdraw.alignment
```

### textdraw.visible
```lua
bool visible = textdraw.visible
```

### textdraw:set_text_color
```lua
textdraw:set_text_color(int r, int g, int b, int a)
```

### textdraw:set_background_color
```lua
textdraw:set_background_color(int r, int g, int b, int a)
```

### textdraw:set_shadow_color
```lua
textdraw:set_shadow_color(int r, int g, int b, int a)
```

### textdraw:get_text_color
```lua
int r, int g, int b, int a = textdraw:get_text_color()
```

### textdraw:get_background_color
```lua
int r, int g, int b, int a = textdraw:get_background_color()
```

### textdraw:get_shadow_color
```lua
int r, int g, int b, int a = textdraw:get_shadow_color()
```

# Enum
## font_align
- `CENTER`
- `LEFT`
- `RIGHT`

## font_style
- `GOTHIC`
- `SUBTITLES`
- `MENU`
- `PRICEDOWN`
