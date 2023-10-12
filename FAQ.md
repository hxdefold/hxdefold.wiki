### Can I have both Haxe-generated scripts and Lua scripts in the same project?

Absolutely!


### Is there any impact on performance?

For a quick reference, we have rewritten the [Bunnymark example in Haxe](https://github.com/hxdefold/hxdefold-bunnymark).
- Here is the original Bunnymark demo written in Lua: https://britzl.github.io/Bunnymark/
- Here is my version rewritten in Haxe: https://hxdefold.github.io/hxdefold-bunnymark/

The main thing that could be perceived as a potential risk for large-scale projects is the way that hxdefold works: your whole codebase ends up in a single Lua file called `main.lua`, and then ALL generated Defold scripts import that file.
Could this `main.lua` have an upper size limit before it starts having an impact on performance, or even not compiling at all? Or is the Defold Lua compiler able to only bring into context what it needs and ignore the rest?
I don't have the answer to that unfortunately, but what I do know is that Haxe is flexible enough that even if such a limit was reached, one could always split his codebase into segments and produce multiple `mainX.lua` files!


### Can I use Defold extensions and native extensions from Haxe?

Of course!

You just need to define externs for the Lua API that you need to use. See [issue #27](https://github.com/hxdefold/hxdefold/issues/27).

We also have a library called [hxdefold-extensions](https://github.com/hxdefold/hxdefold-extensions), which is a collection of externs for various Defold extensions. It is not actively maintained, so feel free to contribute fixes to it or any externs you write yourself for other extensions!


### Why do I get `module X not found` for a Defold extension?

This is a known issue, see [issue #27](https://github.com/hxdefold/hxdefold/issues/27#issuecomment-655433742) again.

The way Haxe->Lua compilation generates `require()` statements does not properly trigger the Defold builder to include the libraries in the build.

The easiest workaround currently is to force it to include them by creating a dummy script with one `require()` statement for each dependency, and attaching that script to a used game object in the project.

```lua
-- dummy.script
-- Add dummy imports for all asset libraries you need to use.
local dummy1 = require("monarch.monarch")
local dummy2 = require("druid.druid")
```

