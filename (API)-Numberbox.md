# Information
The `numberbox` object allows the user to input a number into a textinput. It also comes with two buttons for increasing or decreasing the number.

# Example Use

```lua
local frame = loveframes.Create("frame")
frame:SetName("Numberbox")
frame:SetSize(210, 60)
frame:CenterWithinArea(unpack(demo.centerarea))
         
local numberbox = loveframes.Create("numberbox", frame)
numberbox:SetPos(5, 30)
numberbox:SetSize(200, 25)
```

# Event Callbacks

OnValueChanged - Called every time the object's calue changes 
- Arguments passed: self [object], value [number]
1
2
3
4
local numberbox = loveframes.Create("numberbox")
numberbox.OnValueChanged = function(object, value)
    print("The object's new value is " ..value)
end
Methods
SetValue - Sets the object's value
1
object:SetText(value[number])
GetValue - Gets the object's value 
- Returns 1 value: value [number]
1
local value = object:GetText()
SetIncreaseAmount - Sets the object's increase amount
1
object:SetIncreaseAmount(amount[number])
GetIncreaseAmount - Gets the object's increase amount 
- Returns 1 value: increaseamount [number]
1
local increaseamount = object:GetIncreaseAmount()
SetDecreaseAmount - Sets the object's decrease amount
1
object:SetDecreaseAmount(amount[number])
GetDecreaseAmount - Gets the object's decrease amount 
- Returns 1 value: decreaseamount [number]
1
local decreaseamount = object:GetDecreaseAmount()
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
ModifyValue - Modifies the object's value 
- Note: This method is used by the object internally. You should not use it unless you know what you are doing.
1
object:ModifyValue(type[string])