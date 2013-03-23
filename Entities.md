Entities act as game objects, but they do not contain any code or data by themselves; a newly created entity is just an empty table.

When a component is added to an entity, an instance of that component is inserted into the entity where the index is the component's name.

### Functions

**Secs:newEntity**(`components`)  
_Creates a new entity with the supplied list of components and returns a reference to that entity. You may create an entity without any components and add them later._

**Secs:deleteEntity**(`entity`)  
_Deletes an entity along with all of its components_

### Examples

```lua
-- create an empty entity
newEntity = Secs:newEntity()

-- create an entity with components attached
anotherEntity = Secs:newEntity({
   {"position", { x = 1, y = 2 }},
   {"sprite", { image = myImage }},
})

-- delete an entity
Secs:deleteEntity(newEntity)

-- Accessing an entity's components
anotherEntity.position -- { x = 1, y = 2 }
anotherEntity.position.x -- 1
```