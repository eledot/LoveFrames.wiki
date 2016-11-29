# Information
The Love Frames templates library houses functions related to object templates.

# Functions
## AddProperty
Adds a property to a template
```lua
loveframes.templates.AddProperty(templatename[string], object[object], property[string], value[various])
```
## Register
Registers a template
```lua
loveframes.templates.Register(template[table])
```
## Get
Gets a template 

> Returns 1 value: template [table]

```lua
loveframes.templates.Get(name[string])
```
## GetAvailable
Gets all available template 

> Returns 1 value: templates [table]

```lua
local templates = loveframes.templates.GetAvailable()
```
## ApplyToObject
Applies template properties to an object

```lua
loveframes.templates.ApplyToObject(object[object])
```