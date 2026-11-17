This PAGE will let you

1. Make a mod
2. Test the mod.
3. Distrubute the mod.

## Making a mod [Structure]
CLua requires a certian mod structure, as such Mods wont really work if you dont really follow the structure.

A Valid structure looks like:
```
/scripts
mod.json
```

A Structure also depends on what mod, for example you can have a /world && /assets [Those are known as Asset-Loading Mods.]

See [Mod-Types](https://github.com/nottheogbilly/CMods-API/wiki/Mod-Types.) for a better understanding.

## CodeBased

inside of /scripts CMods will load a file called "init.lua", This should be the main script, you can also do mod.require()

CMods also have custom Lua definitions.

See [CLua's Added Stuff!](https://github.com/nottheogbilly/CMods-API/wiki/CLua's-Added-stuff!) for a better understanding.

Inorder to "compile" a mod use this wiki articile

[here](https://github.com/nottheogbilly/CMods-API/wiki/How-to-%22compile%22-a-mod)

Debugging mods require cmods to be loaded with --Debug.

IF you want to add ui, please see this articile. and add a hud.json to ur project.

## Asset based

### /world
This simply replaces the built-in default.json put any json file and it'll replace the default.json

### /assets
Anything put here will replace/add to /assets.

## Testing a mod.
Pretty simple, compile a mod then test it with [cmods --debug]

I recommened having only YOUR Mod.

## Distrubuting the mod.
Like, just share the file with google drive

maybe contact me on discord and i'll add it to cmods.nottheogbilly.qzz.io/mods

## Refrences
[github.com/nottheogbilly/CMods-API/wiki/CLua's-Added-stuff!](https://github.com/nottheogbilly/CMods-API/wiki/CLua's-Added-stuff!)

[github.com/nottheogbilly/CMods-API/wiki/How-to-%22compile%22-a-mod](https://github.com/nottheogbilly/CMods-API/wiki/How-to-%22compile%22-a-mod)

[github.com/nottheogbilly/CMods-API/wiki/Mod-Types.](https://github.com/nottheogbilly/CMods-API/wiki/Mod-Types.)