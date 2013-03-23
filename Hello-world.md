### main.lua
```lua
function love.load()

    -- initialize Secs and individual systems
    -- note: the order in which systems are imported matters.
    Secs = require "secs"
           require "renderSystem"
    
    -- create components with default values
    Secs:newComponent("spatial",    { x = 0, y = 0, width = 8, height = 8 })
    Secs:newComponent("text",       { text = "" })
   
    -- initialize an entity
    local player = Secs:newEntity({
        {"spatial",     { x = 100, y = 100 }},
        {"text",        { text = "Hello World" }},
    })
end

function love.update(dt)
    Secs:update(dt)
end

function love.draw()
    Secs:draw()
end

```

### renderSystem.lua
```lua
local system = Secs:newRenderSystem()

-- Register all entities with "spatial" and "text" components as "textEntities"
system:registerEntityType("textEntities", {"spatial", "text"})

function system:update()
    -- Print text from text entities
    for i,e in pairs(self.entities.textEntities) do
        love.graphics.print(e.text.text, e.spatial.x, e.spatial.y)
    end	
end
```