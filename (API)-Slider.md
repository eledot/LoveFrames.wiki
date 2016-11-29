# Information
The slider object has a button that can be set to slide vertically or horizontally. The object also has a value that can be changed when it moves and a callback for when it's value changes.

# Example Use

```lua
local frame = loveframes.Create("frame")
frame:SetName("Slider")
frame:SetSize(300, 275)
frame:CenterWithinArea(unpack(demo.centerarea))
         
local slider1 = loveframes.Create("slider", frame)
slider1:SetPos(5, 30)
slider1:SetWidth(290)
slider1:SetMinMax(0, 100)
         
local slider2 = loveframes.Create("slider", frame)
slider2:SetPos(5, 60)
slider2:SetHeight(200)
slider2:SetMinMax(0, 100)
slider2:SetButtonSize(20, 10)
slider2:SetSlideType("vertical")
slider2.Update = function(object, dt)
    object:CenterX()
end
```

# Event Callbacks
OnValueChanged - Called every time the object's value changes 
- Arguments passed: self [object]
1
2
3
4
local slider = loveframes.Create("slider")
slider.OnValueChanged = function(object)
    print("The slider's value changed to : " ..object:GetValue())
end
OnRelease - Called every time the slider button is released from being dragged 
- Arguments passed: self [object]
1
2
3
4
local slider = loveframes.Create("slider")
slider.OnRelease = function(object)
    print("The slider button has been released.")
end
Methods
SetValue - Sets the value of the object
1
object:SetValue(value[number])
GetValue - Gets the value of the object 
- Returns 1 value: value [number]
1
local value = object:GetValue()
SetMax - Sets the object's maximum value
1
object:SetMax(max[number])
GetMax - Gets the object's maximum value 
- Returns 1 value: max [number]
1
local max = object:GetMax()
SetMin - Sets the object's minimum value
1
object:SetMin(min[number])
GetMin - Gets the object's minimum value 
- Returns 1 value: min [number]
1
local min = object:GetMin()
SetMinMax - Sets the object's minimum and maximum values
1
object:SetMinMax(min[number], max[number])
GetMinMax - Gets the object's minimum and maximum values 
- Returns 2 values: minimum [number], maximum [number]
1
local min, max = object:GetMinMax(min[number], max[number])
SetText - Sets the object's text
1
object:SetText(text[string])
GetText - Gets the object's text 
- Returns 1 value: text [string]
1
local text = object:GetText()
SetDecimals - Sets the amount of decimals the object's value should have.
1
object:SetDecimals(decimals[number])
SetButtonSize - Sets size of the object's slider button. 
- Returns 2 values: width [number], height [number]
1
local width, height = object:GetButtonSize()
SetSlideType - Sets the slide type of the object. Acceptable arguments are "vertical" or "horizontal".
1
object:SetSlideType(slidetype[string])
SetScrollable - Sets whether or not the object should be scrollable via the mouse wheel
1
object:SetScrollable(scrollable[boolean])
GetScrollable - Gets whether or not the object should be scrollable via the mouse wheel 
- Returns 1 value: scrollable [boolean]
1
local scrollable = object:GetScrollable()
SetScrollIncrease - Sets the amount to increase the object's value by when scrolling with the mouse wheel
1
object:SetScrollIncrease(increase[number])
GetScrollIncrease - Gets the amount to increase the object's value by when scrolling with the mouse wheel 
- Returns 1 value: increase [number]
1
local increase = object:GetScrollIncrease()
SetScrollDecrease - Sets the amount to decrease the object's value by when scrolling with the mouse wheel
1
object:SetScrollDecrease(decrease[number])
GetScrollDecrease - Gets the amount to decrease the object's value by when scrolling with the mouse wheel 
- Returns 1 value: increase [number]
1
local decrease = object:GetScrollDecrease()