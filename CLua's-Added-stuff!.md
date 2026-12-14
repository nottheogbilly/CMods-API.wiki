## Why is this even here?

CLua adds extra stuff to Lua, some stuff from Luau. [Probably]

And some stuff that Luau doesnt have.

This is here to showcase all of those.

## mod

1. mod.id -- The ID of your mod
2. mod.name -- The Name of your mod
3. mod.version -- Version of your mod.
4. mod.asset(name) -- Loads an asset from blocksc/assets [64kb per file, 512kb per mod] [1MB per file, 10MB per mod for v3.1-dev1+]
5. mod.assetNames() -- Lists all assets.
6. mod.require(name) -- This is basically roblox luau require()
7. mod.hudOnClick(name, fn) -- Binds a button defined in hud.json
8. mod.ui -- A Persisent window (window, text, button)
9. mod.hudOnClick("button", function() -- This makes a button actually work.

## obj
1. obj:list() -- Lists all objects [The only sort-of vinalla thing about CMods.]
2. obj.get("PartName") -- A lookup, this should be for vars [eg. local Green = obj.get("green") [upper or lowercase, doesnt matter.]
3. obj.partname -- The object.
4. obj.partname:Destroy() -- Destroys the object
5. obj.partname:Clone() -- Clones the object.
6. obj.partname.Name = "Name" -- Re-Names the part.
7. obj.partname.Anchored = true/false -- Anchors/Unanchors the part. [v3+, half implmetion in v3-dev1 possibly]
8. obj:save("name") -- Save's the map [./cmods/saves]
9. obj:load("name") -- load's the map given.

## ui [Yes this is also seperate]
1. ui.window(id, title, draw) id = id, title = title of the window, draw = a function

Example:
```lua
ui.window(yes, "Example", function()
    ui.button("Example")
    ui.text("Text")
end
```

Both other

2. ui.button("Example")

and

3. ui.text("Text")

The text basically is the text, in the button/andor text

