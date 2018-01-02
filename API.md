Below is the list of classes available to the script. See below for a description of each class, and see additional pages for API reference.

* [App]() - Application (global `app` object)
* [Input]() - Keyboard and joystick input (global `input` object)
* [Controller]() - Plugged in joystick or gamepad
* [Scene]() - Container for all visible game objects
* [GameObject]() - Represents game objects
* [RenderShape]() - Class for rendering geometric shapes
* [RenderSprite]() - Class for rendering textured sprites
* [RenderText]() - Class for rendering text
* [Body]() - Physical body simulation object
* [BodyShape]() - Helps define shape of physical simulation objects
* [UI]() - User interface helper
* [Tween]() - Animates properties of other objects
* [Color]() - Class for defining a color
* [Sound]() - Plays single sounds and music
* [FloatVector]() - Helper class for defining geometric points for RenderShape and BodyShape

## App

There's a single global instance of `App` class available everywhere in Aviko script, called `app`. It represents running application, and has methods and properties for managing current scene, reading current time, and frame rate, changing render and display size and scaling. 

## Input

There's a single global instance of `Input` class available everywhere in Aviko script, called `input`. It lets you read the state of any keyboard key, or connected joysticks' axis, hats, and buttons. You can add event listeners for various input-related events, including when a new `Controller` is connected or disconnected.

## Controller

Controllers help abstract binding buttons and axis to named actions and directions. `Controller` objects are created when joysticks or gamepads are detected. Controllers configurations (bindings) are loaded automatically, and are saved on demand.

## Scene

Scene is the top-level container for all objects on the screen. It also has properties for changing currently visible viewport, and some physics simulation properties, such as gravity.

## GameObject

Game objects represent individual, independent units 






