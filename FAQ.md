### Can I have both Haxe-generated scripts and Lua scripts in the same project?

Absolutely!


### Is there any impact on performance?

For a quick reference, we have rewritten the [Bunnymark example in Haxe](https://github.com/hxdefold/hxdefold-bunnymark).
- Here is the original Bunnymark demo written in Lua: https://britzl.github.io/Bunnymark/
- Here is my version rewritten in Haxe: https://hxdefold.github.io/hxdefold-bunnymark/

The main thing that could be perceived as a potential risk for large-scale projects is the way that hxdefold works: your whole codebase ends up in a single Lua file called `main.lua`, and then ALL generated Defold scripts import that file.
Could this `main.lua` have an upper size limit before it starts having an impact on performance, or even not compiling at all? Or is the Defold Lua compiler able to only bring into context what it needs and ignore the rest?
I don't have the answer to that unfortunately, but what I do know is that Haxe is flexible enough that even if such a limit was reached, one could always split his codebase into segments and produce multiple `mainX.lua` files!