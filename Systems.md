***
Systems are where all the game logic is kept. While [[entities]] and [[components]] are used to store data, systems are what read and write that data. There are two types of systems: update systems and render systems. Update systems are called during the update phase of your game and render systems are called during the draw phase. Querying based on [[entity types]] should be your primary method of accessing entities.

Each system is called sequentially based on each system's priority. Order is very important (you wouldn't want to call collision before physics) so be wary of each system's priority.

### Functions

nil **secs.updateSystem**(`name`, `priority`, `update`)  
_Creates a new update system._

nil **secs.renderSystem**(`name`, `priority`, `update`)  
_Creates a new render system._

nil **secs.update**(`deltaTime`)  
_calls the update function for every update system in order of priority._

nil **secs.draw**()  
_calls the update function for every render system in order of priority._

### Example
_note: the following examples use [LÖVE](http://www.love2d.org/)._

```lua
secs.updatesystem("input", 100, function(dt)
    -- player input
    for i,e in ipairs(secs.query("moveable")) do
        e.dir.x = 0
        e.dir.y = 0
        if love.keyboard.isDown("down")  then e.dir.y =  1 end
        if love.keyboard.isDown("left")  then e.dir.x = -1 end
        if love.keyboard.isDown("right") then e.dir.x =  1 end
        if love.keyboard.isDown("up")     then e.dir.y = -1 end
    end
    -- system input
    if love.keyboard.isDown("lalt") and love.keyboard.isDown("f4") then
        love.event.quit()
    end
end)
```

```lua
secs.rendersystem("draw", 100, function()
    love.graphics.push()
    love.graphics.scale(WINDOW_SCALE)
    -- draw rectangles
    for i,entity in ipairs(secs.query("drawableRectangles")) do
        love.graphics.rectangle("fill", entity.pos.x, entity.pos.y, entity.rect.width, entity.rect.height)
    end
    -- draw sprites
    for i,entity in ipairs(secs.query("drawableSprites")) do
        love.graphics.draw(entity.sprite.image, entity.pos.x, entity.pos.y)
    end
end)
```