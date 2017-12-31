# Aviko
Aviko is a simple game engine for ARM platforms - Raspberry Pi and Orange Pi. It can also be compiled for MacOS.

A father of two young boys, I wanted to make simple educational games they could play alongside RetroPie emulators. Unfortunately, none of the engines I looked at: Unreal, Unity, or Godot publish to ARM architecture used by the Raspberry Pi.

I borrowed heavily from things I was already familiar with: Unity-style object hierarchy, Box2D physics, and Javascript. Aviko is not designed for high performance or commercial applications; it's for learning about game engines and for fun.

## Learning Aviko

The best way to learn Aviko is to read the rest of this documentation, and look and dissect included examples. I'm open to answering questions if you find yourself stuck. Please report any bugs using this GitHub repository "Issues" feature.

## Thanks

This project wouldn't be possible without Jonathan Dearborn [SDL_gpu project](https://grimfang4.github.io/sdl-gpu/), and of course the [SDL2 Library](https://www.libsdl.org/). Big thanks to Erin Catto, the original creator of [Box2D](https://github.com/erincatto/Box2D), and the folks maintaining [LiquidFun](http://google.github.io/liquidfun/) branch of Box2D. Also, big thanks to Mozilla for making [Spidermonkey](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/SpiderMonkey) engine available as a scripting engine for everyone.