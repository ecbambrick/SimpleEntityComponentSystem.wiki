Components are simple tables of key-pair values.

### Functions

**Secs:newComponent**(`componentName`, `defaultVals`)  
_Create a new component._

**Secs:attachComponent**(`entity`, `componentName`, `customValues`)  
_Attach a component to an entity._

**Secs:removeComponent**(`entity`, `componentName`)  
_Remove a component from an entity._

### Examples
```lua
-- create a new component
Secs:newComponent("newComponent", { greeting = "hello", value = 10 })

-- attach the component to an entity and override the greeting value
Secs:attachComponent(entity, "newComponent", { greeting = "hi" })

-- remove the component from the entity
Secs:removeComponent(entity, "newComponent")
```