Aviko uses Javascript (Spidermonkey from Firefox 24) as a scripting language. It provides a number of classes that can be used to create and manipulate objects on the screen, load and save objects to disk in JSON format, play sounds, and read input from keyboard and gamepads.

## Game Loop

When Aviko start running, it executes `main.js` script, and then starts the game loop, until the user holds down `ESCAPE` key for two seconds, or `quit()` is called.

In the game loop, each frame, Aviko:
* Updates all animations (that use `Tween` class)
* Executes all timers' callbacks (`async` and `debounce`)
* Updates physics of all objects
* Dispatches `update` event on all game objects
* Reads joystick and keyboard input, and dispatches input events
* Dispatches `lateUpdate` event
* Renders all game objects

## Architecture

Aviko executable takes one optional argument - path to the **base directory** - where it expects to find `main.js` script. If you don't provide it, Aviko will look for it in the directory it was executed from. When you load textures, sounds, and other scripts, these will also be loaded from subdirectories starting in this folder.

There are special global objects available anywhere in the script:
* `app` : App - lets you set current scene, read current game time, and change render resolution.
* `input`: Input - lets you read current state of keyboard and connected joysticks, receive events when joysticks are connected / disconnected.

Each frame, Aviko renders and updates objects in current `app.scene`. These objects are organized in a parent/child hierarchy (like HTML elements). If you move an object, all of its children move with it.

All the objects in the scene are instances of `GameObject` class. It has a number of properties and methods that let you manipulate its position, add and remove child objects, receive game events, and define how it's displayed, or animated. Scene object itself is also `GameObject`, with some extras for changing the camera view, and physics properties.

Making a game comes down to populating a scene with game objects, animating them, and reacting to user input. It's highly recommended to familiarize yourself with generic Javascript programming language to enjoy Aviko.

## A Simple Example

Create a directory called `test` somewhere and make and edit a text file called `main.js`:
```
log( "Hello world!" );
var s = new Scene();
s.backgroundColor = 0xFFFFFF;
app.scene = s;
```
Assuming you're in command prompt of Raspberry Pi, and Aviko executable has been copied to `/usr/local/bin`, change your current directory to the one you just created and run `aviko`. 

You should see white screen. Hold `Escape` key on your keyboard for 2 seconds to exit. (If you're running this via ssh remote connection, you may have to press `Ctrl+C`, or hold `Escape` on a keyboard connected to Raspberry Pi to exit).

In this example, we print a message, then create a new `Scene` object, and assign it to variable `s`. Then, we change scene background color to white (hexadecimal `0xFFFFFF`). Then we set application's current scene to the one we just created, stored in variable `s`. This scene with white background will run until exit.

After Aviko exits, you should see _`Hello world!`_ printed on the console.

Now, let's make this more interesting. After the last line in `main.js`, add below:
```
var go = new GameObject();
var rs = new RenderShape( SHAPE_CIRCLE );
go.render = rs;
rs.radius = 50;
rs.color = 0xFF0000;
go.x = 150;
go.y = 100;
s.addChild( go );
```
Here, we make a new `GameObject`, and store it in variable `go`. Then we make a new `RenderShape` object, with a parameter `SHAPE_CIRCLE` (which is a global constant). Then we set game object's `render` property to this object. Game object `go` will now use `rs` shape renderer for display. Then we set shape circle radius to `50`, and shape color to red (hexadecimal `0xFF0000`). Then we move `go` object to x, y coordinates of `150`, `100`.

If you run Aviko again, you should see a red circle.

Now, let's make this circle move with keyboard (if you're running this on Raspberry Pi, make sure a USB keyboard is plugged into it).

Add the following:
```
go.update = function ( timePassed ){
	if ( input.get( KEY_LEFT ) ) {
		this.x -= 50 * timePassed;
	} else if ( input.get( KEY_RIGHT ) ) {
		this.x += 50 * timePassed;
	}
	if ( input.get( KEY_UP ) ) {
		this.y -= 50 * timePassed;
	} else if ( input.get( KEY_DOWN ) ) {
		this.y += 50 * timePassed;
	}
};
```
Run this project again, and you should be able to move the circle around with keyboard arrow keys. Each frame, Aviko calls `update` function (if it exists) on each game object that's added to the scene. `timePassed` parameter is the number of seconds since last rendered frame. In this example, holding down arrow keys changes game object's `x` and `y` coordinates at the rate of 50 pixels per second.

In Aviko, there are often multiple ways of accomplishing the same task. For example, you could have added listener functions for `keyDown` and `keyUp` events to global `input` object, instead. Or used physics engine (`Body` class), or animation (`Tween` class) to move this circle.

## Learning Aviko

The best way to learn Aviko is to read the rest of this documentation, and look and dissect included examples. I'm open to answering questions if you find yourself stuck. Please report any bugs using this GitHub repository "Issues" feature.

## Thanks

This wouldn't be possible without Jonathan Dearborn [SDL_gpu project](https://grimfang4.github.io/sdl-gpu/), and of course the [SDL2 Library](https://www.libsdl.org/). Big thanks to Erin Catto, the original creator of [Box2D](https://github.com/erincatto/Box2D), and the folks maintaining [LiquidFun](http://google.github.io/liquidfun/) branch of Box2D. Also, big thanks to Mozilla for making [Spidermonkey](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/SpiderMonkey) engine available as a scripting engine for everyone.

