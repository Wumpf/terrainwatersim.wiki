Some experiments with realtime water &amp; erosion simulation on heightfield terrains, using OpenGL 4.3.

# Technology, How stuff works

## Basics
* C++11 (using mainly Visual Studio 2013
* OpenGL 4.3

## Dependencies
* trunk version of [ezEngine](http://www.ezengine.net/) (also taking a minor part into its development)
** Used for File IO, Memory Management, Basic Math, Window creation, Input, ...
* [GLU](http://glew.sourceforge.net/)
* [AntTweakBar](anttweakbar.sourceforge.net/)

## Simulation

## Water Simulation
(todo: Short explanation, give some references)

## Erosion Simulation
(todo: Short explanation, give some references)

## Rendering

### Terrain Rendering
(todo: Short explanation, give some reference

### Water Rendering
(todo: Short explanation, give some references)

### Sky Rendering
Cheap gradient rendered with fullscreen triangle after everything else (todo)

# Todo/Planned Features
(List not complete, mostly a memory aid to my self)

* Water Rendering
** Implement visible Waterflow like described here:
http://www.slideshare.net/alexvlachos/siggraph-2010-water-flow-in-portal-2
* Fancy erosion stuff
* Moar sliders
* Athmospheric Scattering