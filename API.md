Below is the list of classes available to the script. See below for a description of each class, and see additional pages for API reference.

* [App]() - Application (global `App` object)
* [Input]() - Keyboard and joystick input (global `Input` object)
* [Controller]() - Plugged in joystick or gamepad
* [Scene]() - Container for all visible game objects
* [GameObject]() - Represents game objects in scene hierarchy
* [RenderShape]() - Renders geometric shapes
* [RenderSprite]() - Renders textured sprites, and `Image` instances
* [RenderText]() - Renders text
* [Body]() - Physical body simulation object
* [BodyShape]() - Defines shape of `Body` objects
* [Joint]() - Connects physical bodies together with constraints
* [UI]() - User interface controller
* [Tween]() - Animates properties of other objects
* [Image]() - Renders GameObjects to texture
* [Color]() - Defines a color
* [Sound]() - Plays single sounds and music
* [Vector]() - Array class that can hold values of a specific type

## App

There's a single global instance available everywhere in Aviko script, called `App`. It represents running application, and has methods and properties for managing current scene, reading current time, and frame rate, changing render and display size and scaling. You can use it as a global object, and set/add properties to make them available anywhere in your project.

## Input

There's a single global instance available everywhere in Aviko script, called `Input`. It lets you read the state of any keyboard key, or connected joysticks' axis, hats, and buttons. You can add event listeners for various input-related events, including when a new `Controller` is connected or disconnected.

## Controller

Controllers help abstract binding buttons and axis to named actions and directions. `Controller` objects are created when joysticks or gamepads are detected. Controllers configurations (bindings of actions/directions to actual buttons and axis) are loaded automatically, and are saved on demand.

## Scene

Scene is the top-level container for all objects on the screen. It has properties for changing currently visible viewport, and physics simulation properties, such as gravity. Every frame, all objects that are part of the current scene hierarchy are updated, and then rendered.

## GameObject

Game objects represent individual, independent actors in the game scene. They can be arranged in a hierarchy: moving a parent object will affect its children. Game objects can listen and react to a variety of events, be animated using Tweens, or attached to physical bodies. Setting game object's `.render` property to an instance of one of `Render___` classes lets you define how it's rendered on screen. Setting game object's `.body` property to an instance of `Body` object, lets game object participate in physics simulation. Setting `.ui` property to an instance of `UI` class lets object participate in user interface events.

## RenderShape

`RenderShape` renders GameObjects as simple geometric shapes: lines, circles, rectangles, polygons, etc. It provides various properties for changing shapes' parameters on the fly.

## RenderSprite

Renders game objects as images, from textures in `png` or `jpg` format, or instances of `Image` class (which let you render GameObjects to texture). RenderSprite supports sliced sprite sheets using [Free Tex Packer](http://free-tex-packer.com) "JSON hash" format, as well as 9-slice texture stretching useful for drawing UI elements.

## RenderText

Renders text, using any TTF font. Allows for some simple inline formatting (bold, italic, and up to 10 colors), and text alignment options. There's some support Javascript included in `demo/scripts/ui` folder for text input fields (as well as some other basic user interface elements).

## Body

Defines a 2D physics body, as simulated by Box2D library (bundled with this project). `Body` object defines body mass, lets you read/modify velocity, and allows attaching joints which connect body to other bodies in different ways.

## BodyShape

Defines body shape, used by `Body` class to detect collision. Circles, rectangles, polygons, and line segments are supported. A single body can have multiple overlapping `BodyShape`s to define a complex shape, or create "sensor" areas (`.sensor` = true), which trigger collision events but don't affect body physics.

## Joint

Joints connect two bodies together with a constraint. Revolute, Prismatic, Distance, Weld, and Mouse (for dragging objects with a cursor) joints are supported. Joints can be used to create hinges, elevators, rotating wheels etc.

## UI

Provides support for implementing user interfaces. Setting `.ui` property of a game object to an instance of `UI` class allows it to receive events such as `mouseOver`/`mouseOut` or `click`, become "focused" (and receive keyboard input), etc. UI class also allows game objects to be automatically positioned using various layout properties - useful for designing user interfaces. Aviko includes several generic/skinnable UI helper scripts in `demo/scripts/ui`, to help adding things like text input fields or buttons.

## Tween

Allows animating any numerical property of an object over time. Multiple properties can be animated simultaneously (like x, y position, or r, g, b, a of a color). Tweens can be reversed, paused, restarted, and modified on the fly.

## Image

Image class is a dynamic texture. GameObjects can be drawn to the image, and Image can be used as a texture by RenderSprite class. Image can be saved to disk in `png` format.

## Color

Represents a color with red, green, blue, and alpha components. This class provides various convenience color conversion methods.

## Sound

Sound class instance plays a single sound in `wav`, `aiff`, `riff`, and `ogg` formats. `voc`, `mp3`, `midi`, `mod`, and `flac` formats are supported as "music" - meaning only one instance can play at a time. Sound can be paused/resumed, and volume and pan adjusted on the fly.

## Vector

Helper class for typed arrays. After Vector class is first initialized, it only accepts elements of its chosen class, which can be one of built-in types, such as `Number` or `String`, or Aviko classes, like `GameObject`, or `Color`. It's easily converted to and from regular Array, and supports a subset of its methods. When Vector is modified, it dispatches a notification event.


