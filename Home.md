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

## Notes on Code
* Using some fancy C++11 feature
* Renderer is based on some gl wrapper classes that are **not** meant to abstract OpenGL but just to make things easier

# Todo/Planned Features
(List not complete, mostly a memory aid to my self)

## Rendering
* Implement visible Waterflow like described [here](http://www.slideshare.net/alexvlachos/siggraph-2010-water-flow-in-portal-2)
* Athmospheric Scattering

## Simulation
* Fancy erosion stuff
* [Water Spray](https://smartech.gatech.edu/bitstream/handle/1853/3599/94-32.pdf;jsessionid=D2544DF87A92278ACE32D34E986C09BB.smart2?sequence=1)?
* Moar sliders

## Misc
* Moar sliders
* More OpenGL wrapper stuff
