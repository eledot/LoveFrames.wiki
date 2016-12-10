# Information
The text object creates wrappable, character colorable text.

# Example Use
```lua
local frame = loveframes.Create("frame")
frame:SetName("Text")
frame:SetSize(500, 330)
frame:CenterWithinArea(unpack(demo.centerarea))
     
local list = loveframes.Create("list", frame)
list:SetPos(5, 30)
list:SetSize(243, 265)
list:SetPadding(5)
list:SetSpacing(5)
     
local text1 = loveframes.Create("text")
text1:SetText(loremipsum)
text1:SetShadowColor(200, 200, 200, 255)
list:AddItem(text1)
     
local colortext = {}
for i=1, 150 do
    local r = math.random(0, 255)
    local g = math.random(0, 255)
    local b = math.random(0, 255)
    table.insert(colortext, {r, g, b, 255})
    table.insert(colortext, math.random(1, 1000) .. " ")
end
     
local text2 = loveframes.Create("text", frame)
text2:SetPos(255, 30)
text2:SetMaxWidth(243)
text2:SetText(colortext)
     
local shadowbutton = loveframes.Create("button", frame)
shadowbutton:SetSize(490, 25)
shadowbutton:SetPos(5, 300)
shadowbutton:SetText("Toggle Text Shadow")
shadowbutton.OnClick = function()
    text1:SetShadow(not text1:GetShadow())
    text2:SetShadow(not text2:GetShadow())
end
```

# Event Callbacks
The text object has no unique event callbacks.

# Formatting Text

## Colors
The text object allows the user to specify color formatted text within a table as the argument to `SetText`. 

Below is an example of how to color format text with the text object:

```lua
local text = {{255, 0, 0, 255}, "Red ", {0, 255, 0, 255}, "Green ", {0, 0, 255, 255}, "Blue"}
object:SetText(text)
```

## Line breaks
To use line breaks in your text you can use one of these methods:
Note that there must be a space before and after each line break character for the text to format properly.

```lua
-- singleline string linebreak
object:SetText("Text with a \n line break")
 
-- multiline string linebreak
local text =
[[
Text with a 
 line break
]]
object:SetText(text)
```

# Methods
## SetText
Sets the object's text 

> Note: The argument can be a string, number, or a table of color formatted text. More information on formatted text can be found toward the top of this page.

```lua
object:SetText(text[string or number or table])
```

## GetText
Gets the object's text 

> Returns 1 value: text [string] 

```lua
local text = object:GetText()
```

## GetFormattedText
Gets the object's formatted text 

> Returns 1 value: text [table] 

> Note: This function returns a table containing both the object's text and data containing how certain parts of that text should be colored.

```lua
local formatted_text = object:GetFormattedText()
```

## DrawText
Draws the object's text 

> Note: This method is used by the object internally. You should not use it unless you know what you are doing.

```lua
object:DrawText()
```

## SetMaxWidth
Sets the object's maximum width. The object will wrap its text if it exceeds it's maximum width. 

> Note: Set to 0 to disable text wrapping

```lua
object:SetMaxWidth(width[number])
```

## GetMaxWidth
Gets the object's max width 

> Returns 1 value: max width [number]

```lua
local maxwidth = object:GetMaxWidth()
```

## SetFont
Sets the object's font

```lua
object:SetFont(font[font])
```

## GetFont
Gets the object's font 

> Returns 1 value: font [font]

```lua
local font = object:GetFont()
```

## GetLines
Gets the number of lines the object's text uses 

> Returns 1 value: lines [number]

```lua
local lines = object:GetLines()
```

## GetFormattedText
Gets the object's formatted text 

> Returns 1 value: formatted text [table]

```lua
local formattedtext = object:GetFormattedText()
```

## SetIgnoreNewlines
Sets whether the object should ignore \n while formatting it's text

```lua
object:SetIgnoreNewlines(ingorenewlines[bool])
```

## GetIgnoreNewlines
Gets whether the object should ignore \n while formatting it's text 

> Returns 1 value: ignore newlines [bool]

```lua
local ignorenewlines = object:GetIgnoreNewlines()
```

## SetShadow 
Sets whether or not the object should draw it's text twice to create a "shadow" effect 

> Note: Enabling shadows on the text object can be very expensive

```lua
object:SetShadow(shadow[bool])
```

## GetShadow
Gets whether or not the object has shadow drawing enabled 

> Returns 1 value: shadow enabled [bool]

```lua
local shadow = object:GetShadow()
```

## SetShadowOffsets
Sets the x and y offsets of the object's shadow

```lua
object:SetShadowOffsets(xoffset[number], yoffset[number])
```

## GetShadowOffsets
Gets the x and y offsets of the object's shadow 

> Returns 2 values: x offset [number], y offset [number]

```lua
local offsetx, offsety = object:GetShadowOffsets()
```

## SetShadowColor
Sets the color of the object's shadow

```lua
object:SetShadowColor(r[number], g[number], b[number], a[number])
```

## GetShadowColor
Gets the color of the object's shadow 

> Returns 1 value: shadowcolor [table]

```lua
local color = object:GetShadowColor()
```

## SetDefaultColor
Sets the default color of the object's text

```lua
object:SetDefaultColor(r[number], g[number], b[number], a[number])
```

## GetDefaultColor
Gets the default color of the object's text 

> Returns 1 value: defaultcolor [table]

```lua
local defaultcolor = object:GetDefaultColor()
```