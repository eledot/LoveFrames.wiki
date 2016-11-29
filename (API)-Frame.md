Information
The frame object is a mouse-moveable object meant to serve as a base parent for other objects. It has a close button and can have a custom name. It also has a docking functionality that lets it dock onto other frame objects when being moved with the mouse.
Example Use
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
local frame = loveframes.Create("frame")
frame:SetName("Frame")
frame:CenterWithinArea(unpack(demo.centerarea))
frame:SetIcon("resources/images/application.png")
frame:SetDockable(true)
         
local text = loveframes.Create("text", frame)
text:SetText("This is an example frame.")
text.Update = function(object, dt)
    object:CenterX()
    object:SetY(40)
end
         
local button = loveframes.Create("button", frame)
button:SetText("Modal")
button:SetWidth(100)
button:Center()
button.Update = function(object, dt)
    local modal = object:GetParent():GetModal()
    if modal then
        object:SetText("Remove Modal")
        object.OnClick = function()
            object:GetParent():SetModal(false)
        end
    else
        object:SetText("Set Modal")
        object.OnClick = function()
            object:GetParent():SetModal(true)
        end
    end
end

Event Callbacks
OnClose - Called when the object is closed via it's close button 
- Arguments passed: self [object]
1
2
3
4
local frame = loveframes.Create("frame")
frame.OnClose = function(object)
    print("The frame was closed.")
end
OnDock - Called when the object docks onto another frame 
- Arguments passed: self [object], dock_object [object]
1
2
3
4
local frame = loveframes.Create("frame")
frame.OnDock = function(object, dock_object)
    print("Frame " ..object:GetName().. " has dock onto frame " ..dock_object:GetName().. ".")
end
Methods
SetName - Sets the object's name
1
object:SetName(name[string])
GetName - Gets the object's name 
- Returns 1 value: object name [string]
1
local name = object:GetName()
SetDraggable - Sets whether the object can be dragged or not
1
object:SetDraggable(draggable[boolean])
GetDraggable - Gets whether the object can be dragged or not 
- Returns 1 value: draggable [boolean]
1
local draggable = object:GetDraggable()
SetScreenLocked - Sets whether the frame can be moved passed the boundaries of the window or not
1
object:SetScreenLocked(screenlocked[boolean])
GetScreenLocked - Gets whether the frame can be moved passed the boundaries of the window or not 
- Returns 1 value: screen locked [boolean]
1
local screenlocked = object:GetScreenLocked()
ShowCloseButton - Sets whether the object's close button should be drawn and clickable or not
1
object:ShowCloseButton(show[boolean])
MakeTop - Makes the object the top most object
1
object:MakeTop()
SetModal - Used to modal or unmodal the object
1
object:SetModal(modal[boolean])
GetModal - Gets whether the object can is modaled or not 
- Returns 1 value: modaled [boolean]
1
local modal = object:GetModal()
SetParentLocked - Sets whether the object can or cannot be dragged outside of it's parent's boundaries
1
object:SetParentLocked(parentlocked[boolean])
GetParentLocked - Gets whether the object can or cannot be dragged outside of it's parent's boundaries 
- Returns 1 value: parent locked [boolean]
1
local parentlocked = object:GetParentLocked()
SetIcon - Sets the object's icon
1
object:SetIcon(icon[string] or icon[image])
GetIcon - Gets the object's icon 
- Returns 1 value: icon [image]
1
local icon = object:GetIcon()
SetDockable - Sets whether or not the object can dock onto other frames or be docked by other frames
1
object:SetDockable(dockable[bool])
GetDockable - Gets whether or not the object is dockable 
- Returns 1 value: dockable [bool]
1
local dockable = object:GetDockable()
SetDockZoneSize - Sets the size of the object's dock zone
1
object:SetDockZoneSize(size[number])