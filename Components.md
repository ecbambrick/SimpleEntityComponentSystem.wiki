Components are simple tables of key-pair values. Each component acts as a 
list of related data. Each entity contains a set of components, where as each of 
those components contains the data for that entity.

For example, if you would like to make an entity drawable, you may want to create a "position" component which holds (x,y) coordinates and a "sprite" component which holds an image. Later on, you may want a "collision" component to determine collision behaviour. The position component you created earlier can be re-used with the collision component to determine the position of the collision box.

You can arbitrarily combine various components in an entity to form different behaviours.

### Functions

**Secs:newComponent**(`componentName`, `defaultVals`)  
_Create a new component._

**Secs:attachComponent**(`entity`, `componentName`, `customValues`)  
_Attach a component to an entity along with any custom data for the entity._

**Secs:removeComponent**(`entity`, `componentName`)  
_Remove a component from an entity, losing the custom data which it held._

### Examples
```lua
-- create a new component
Secs:newComponent("newComponent", { greeting = "hello", value = 10 })

-- attach the component to an entity and override the greeting value
Secs:attachComponent(entity, "newComponent", { greeting = "hi" })

-- remove the component from the entity
Secs:removeComponent(entity, "newComponent")
```