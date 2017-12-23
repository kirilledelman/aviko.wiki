## Game Loop

Aviko uses Javascript (Spidermonkey from Firefox 24) as a scripting language. It provides a number of classes that can be used to create and manipulate objects on the screen, load and save objects to disk in JSON format, play sounds, and read input from keyboard and gamepads.

When Aviko start running, it executes `main.js` script, and then starts the game loop, until the user holds down `ESCAPE` key for two seconds, or `quit()` is called.

In the game loop, each frame, Aviko:
* Updates all animations (that use `Tween` class)
* Executes all timers' callbacks (`async` and `debounce`)
* Updates physics of all objects
* Dispatches `update` event on all game objects
* Reads joystick and keyboard input, and dispatches input events
* Dispatches `lateUpdate` event
* Renders all game objects

Aviko executable takes one optional argument - path to the base directory - where it expects to find `main.js` script. If you don't provide it, it will look for a subdirectory named `default` in the directory it was executed from. When you load textures and sounds, these will also be loaded from subdirectories starting in this folder.

## Architecture

There are special global objects available anywhere in the script:
* `app` : Application - lets you set current scene, read current game time, and change render resolution.
* `input`: Input - lets you read current state of keyboard and connected joysticks, receive events when joysticks are connected / disconnected.



