Systems are were all the game logic is kept. While entities and components are simply used to store and manage data, systems are what read and modify that data. There are two types of systems: update systems and render systems. Update systems are called during LOVE's update step and render systems are called during LOVE's draw step.

### Creating a System

When you create a new system, there are two steps you must complete:

1. Define the types of entities that will be used by the system.
1. Define the update function to apply logic to the entities.

For the system to act upon entities, you must first register those entities with the system. You can do this by defining an entity type. When creating a new entity type, you must provide a name and a list of required components for that type. For example, if you would like to draw each entity that has a sprite and a position, you can create an entity type that requires the "sprite" and "position" components.

When defining the update function, you can access each entity relevant to the system through self.entities.`entityType`.

### Core Functions

**Secs:newUpdateSystem**()  
_Creates a new update system._

**Secs:newRenderSystem**()  
_Creates a new render system_

### System Functions

**System:update**(`dt`)  
_You will need to write the update function to define game logic for the system. Render systems do not require a dt to be passed._

**System:registerEntityType**(`typeName`, `requiredComponents`)  
_Registers a group of components as an entity type._

### System Data

**System.entityTypes**  
_The list of entity types._

**System.entities**  
_The list of entities belonging to each entity type._

### Example

```lua
local system = Secs:newRenderSystem()
local drawRectangle, drawLineRectangle, drawSprite

-- The system will handle two types of entities: rectangles and sprites.
-- Rectangles require the "rectangle" and "spatial" components
-- Sprites require the "sprite" and "spatial" components
system:registerEntityType("rectangles", {"rectangle", "spatial"})
system:registerEntityType("sprites", {"sprite", "spatial"})

-- The system's logic
function system:update()

    -- draw rectangles
    for i,e in pairs(self.entities.rectangles) do
        drawRectangle(e.spatial, e.rectangle)
    end

    -- draw sprites
    for i,e in pairs(self.entities.sprites) do
        drawSprite(e.sprite, e.spatial)
    end

end

-- Draw a rectangle
function drawRectangle(spatial, rectangle)
    love.graphics.setColor(rectangle.color)
    love.graphics.rectangle(rectangle.style, spatial.x, spatial.y, 
        spatial.width, spatial.height)
    love.graphics.setColor(255,255,255,255)
end

-- Draw a sprite
function drawSprite(spatial, sprite, hue)
    love.graphics.rectangle(sprite.image, spatial.x, spatial.y)
end
```