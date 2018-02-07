Below is the list of classes available to the script. See below for a description of each class, and see additional pages for API reference.

* [App]() - Application (global `app` object)
* [Input]() - Keyboard and joystick input (global `input` object)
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
* [FloatVector]() - Helper class for defining geometric points for `RenderShape` and `BodyShape`

## App

There's a single global instance of `App` class available everywhere in Aviko script, called `app`. It represents running application, and has methods and properties for managing current scene, reading current time, and frame rate, changing render and display size and scaling. You can use it as a global object, and set/add properties to make them available anywhere in your project.

## Input

There's a single global instance of `Input` class available everywhere in Aviko script, called `input`. It lets you read the state of any keyboard key, or connected joysticks' axis, hats, and buttons. You can add event listeners for various input-related events, including when a new `Controller` is connected or disconnected.

## Controller

Controllers help abstract binding buttons and axis to named actions and directions. `Controller` objects are created when joysticks or gamepads are detected. Controllers configurations (bindings of actions/directions to actual buttons and axis) are loaded automatically, and are saved on demand.

## Scene

Scene is the top-level container for all objects on the screen. It has properties for changing currently visible viewport, and physics simulation properties, such as gravity. Every frame, all objects that are part of the scene hierarchy receive `update` and `lateUpdate` events, and then all scene objects are rendered.

## GameObject

Game objects represent individual, independent actors in the game scene. They can be arranged in a hierarchy: moving a parent object will affect its children. Game objects can listen and react to a variety of events, be animated using Tweens, or attached to physical bodies. Setting game object's `.render` property to an instance of one of `Render___` classes lets you define how it's rendered on screen. Setting game object's `.body` property to an instance of `Body` object, lets game object participate in physics simulation. Setting `.ui` property to an instance of `UI` class lets object participate in user interface events.

## RenderShape

`RenderShape` renders GameObjects as simple geometric shapes: lines, circles, rectangles, polygons, etc. It provides various properties for changing shapes' parameters on the fly.

## RenderSprite

Renders game objects as images, from textures in `png` or `jpg` format, or instances of `Image` class (which lets you render other objects to texture). RenderSprite supports sliced sprite sheets using [Free Tex Packer](http://free-tex-packer.com) "JSON hash" format, as well as 9-slice texture stretching useful for drawing UI elements.

## RenderText

Renders text, using any TTF font. Allows for some simple inline formatting (bold, italic, and up to 10 colors), and text alignment options. There's some support Javascript included in `demo/scripts/ui` folder for text input fields (as well as some other basic user interface elements).

## Body

Defines a 2D physics body, as simulated by famous Box2D library (bundled with this project). `Body` object defines body mass, lets you read/modify velocity, and allows attaching joints which connect body to other bodies in different ways.

## BodyShape

## Joint

## UI

## Tween

## Image

## Color

## Sound

## FloatVector




