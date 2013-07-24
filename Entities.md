***
Entities act as game objects, but they do not contain any code or data by themselves; a newly created entity is just an empty table. When [[components]] are added to an entity, instances of those component are inserted into the entity where the indices are the components' names. At most, an entity is just a list of components. 

Whenever you create an entity, it will automatically become registered for use with [[systems]]. To query for entities, you will need to use [[entity types]].

### Entity Factories

Entity factories are functions that construct and return a specific class of entity. Attaching components and setting custom values for a commonly used entity (ie - an enemy entity) should take place within a factory.

### Functions

nil **secs.factory**(`name`, `constructor`)  
_Creates a new entity factory which calls the constructor function to create and return a new custom entity. All factory can be accessed through `secs.entity.factoryname()`_

entity **secs.entity**(`component...`)  
_Creates a new entity with the supplied list of components and returns a reference to that entity. You may create an entity without any components and add them later._

entity **secs.entity.factoryname**(`args`)  
_Create a new entity by calling the constructor of a previously defined entity factory_

nil **secs.delete**(`entity`)  
_Deletes an entity along with all of its components_

nil **secs.clear**()  
_Deletes all entities along with all of their components_

### Examples

```lua
-- create an entity factory
secs.factory("player", function(x, y)
   return secs.entity(
        {"position", { x = x, y = y }},
        {"sprite", { image = playerImage }},
        {"health", { current = 10, max = 10 }}
    end
end)

-- create an empty entity
newEntity = secs.entity()

-- create an entity with components attached
anotherEntity = secs.entity(
    {"position", { x = 1 }},
    {"sprite", { image = myImage }}
)

-- create an entity from a factory
playerEntity = secs.entity.player(5, 5)

-- Accessing an entity's components
anotherEntity.position -- { x = 1, y = 0 }
anotherEntity.position.x -- 1
playerEntity.position.y -- 5
playerEntity.health.max -- 10

-- delete an entity
secs.delete(newEntity)

-- delete all entities
secs.clear()
```