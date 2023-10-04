Scripts are at the core of the Defold game engine, and they contain all of the game logic of a game.
If you are new to Defold, it is recommended that you start out by reading [this manual](https://defold.com/manuals/script/).

When using hxdefold, creating `.script` files is not necessary.
Instead, script classes are defined, overriding the necessary Defold callbacks.
The hxdefold build-time macro then generates the necessary `.script` files, one for each script class, and they can then be attached to game objects in the Defold editor.

```haxe
// will generate script file: Animal.script
// when the Haxe project is build
class Animal extends Script
{
    override function init()
    {
        // will be called when an object with this script is created
    }

    override function update(dt: Float)
    {
        // will be called once per frame
    }
}
```

The lifetime of these scripts, and the general workflow is identical to doing the scripting in Lua.
And of course, scripts can declare and use class variables and use them as if writing normal Haxe!

```haxe
class Arrow extends Script
{
    static inline var deceleration: Float = 10;

    var velocity: Float = 100;

    override function update(dt: Float)
    {
        velocity -= deceleration * dt;
    }
}
```


## Declaring scripts

Defold scripts can be defined with hxdefold by extending one of the three base script classes: `Script`, `GuiScript`, `RenderScript`

```haxe
// will generate: Animal.script
class Animal extends Script {}
```

```haxe
// will generate: StatsScreen.gui_script
class StatsScreen extends GuiScript {}
```

```haxe
// will generate: Lights.render_script
class Lights extends RenderScript {}
```

It is also possible to extend your own script classes.

```haxe
// will generate: Dog.script
class Dog extends Animal {}
```

However, classes marked as either abstract or generic will not generate scripts.
This follows the standard OOP convention that they are only intermediate types.

```haxe
// this will not generate any script
class Car<T> extends Script {}

// this will also not generate any script
abstract class Weapon extends Script {}

// this will generate: Sword.script
class Sword extends Weapon {}
```


## Defining script properties

Script properties in Defold are script parameters that can be:
- Customized for each game object in the editor.
- Parameterized during object creation using `Factory.create()`.
- Accessed by other scripts using `Go.get()` and `Go.set()`.
- Animated using `Go.animate()`.

Scripts generated through hxdefold can define such properties using the `@property` tag.
They can also have default values assigned to them.

```haxe
class Animal extends Script
{
    @property var health: Float = 200;
    @property var follow: Url;
}
```


## Script class fields

Here is a (hopefully) exhaustive list of exactly what the macro does with script class fields.

- **`var x`**: converted to `get/set` property which accesses `self.x`
- **`final x`**: converted to `get/never` property which accesses `self.x`
- **`@property var x`**: converted to `get/set` property which accesses `self.x`; generates editor property `x`
- **`@property final x`**: converted to `get/never` property which accesses `self.x`; generates editor property `x`
- **`public var x`**: not allowed
- **`static var x`**: left as-is
- **`public static var x`**: left as-is
- **`var x(get, null`**: left as-is
- **`var x(default, null)`**: not allowed
- **`public function`**: not allowed
- **`function`**: left as-is
- **`public static function`**: left as-is

