Some experiments with realtime water simulation on heightfield terrains, using OpenGL 4.3.

# Technology, How stuff works

## Basics
* C++11 (using mainly Visual Studio 2013)
* OpenGL 4.3

## Dependencies
* [ezEngine](http://www.ezengine.net/) _(File IO, Memory Management, Basic Math, Window creation, Input, ...)_
  * A while ago I took a minor part in its development 
* [GLEW](http://glew.sourceforge.net/) (OpenGL function wrangler)
* [AntTweakBar](anttweakbar.sourceforge.net/) _(DropIn solution for tweak variables)_
* [stb_image](https://github.com/nothings/stb/) _(For simplistic texture loading)_

## Simulation
* The most of the sources were already GPU orientated, but almost none of them used the features of modern hardware. I rearranged nearly everything and make very often use of Compute Shader, Indirect Draw and other modern features.
* Simulation in fixed timesteps - each frame the simulation steps n times, number of steps per second is constant.
* Much FP32 :( - everything else limits the simulation or makes it explode

### Water Simulation
Heightfield water: "Column base Water simulation"
Water in column, each column connected to 4 neighbors with "virtual pipes".
**Outgoing** flow in each of the 4 directions is saved per heightfield-pixel.

Idea relatively good explained and why the outgoing-flow thing is so important can be found [here](https://smartech.gatech.edu/bitstream/handle/1853/3599/94-32.pdf;jsessionid=D2544DF87A92278ACE32D34E986C09BB.smart2?sequence=1).
While being not very detailed [Theses slides](http://www.matthiasmueller.info/talks/gdc2008.pdf) can give a very good overview what this is all about.

* Outgoing flow RGBA32F
* Two passes atm: Compute outgoing flow, Apply flow
* Output flow map on the fly in second pass (RG16f)

## Rendering General
* Simple Forward renderer
* Gamma correct Rendering - it is [really simple](http://www.g-truc.net/post-0263.html), try it if you haven't already!
* The definite [Fog](http://www.iquilezles.org/www/articles/fog/fog.htm) ;)
* One directional light atm

### Terrain Rendering
* [Texture Blending](http://www.gamedev.net/page/resources/_/technical/graphics-programming-and-theory/advanced-terrain-texture-splatting-r3287#)
* [Fresnel is great everywhere!](http://filmicgames.com/archives/557)
* Screenspace Tesselation inspired by [this](https://developer.nvidia.com/sites/default/files/akamai/gamedev/files/sdk/11/TerrainTessellation_WhitePaper.pdf). Solved crack problem with triangle patches instead, no fine displacement map as described in the paper. Uses instancing, only 3 draw calls (one per Patch - full, one transition, two transitions)

### Water Rendering
* Reuses grid from terrain. Almost the same geometry setup, but cull patches under terrain in Control shader
* tossed informations mainly from [this article](http://www.gamedev.net/page/reference/index.html/_/technical/graphics-programming-and-theory/rendering-water-as-a-post-process-effect-r2642) and from [this thread](http://www.gamedev.net/topic/527145-rendering-natural-waters-coefficients-conversion/) around until I something came out I was confident with
* [Flow](http://www.slideshare.net/alexvlachos/siggraph-2010-water-flow-in-portal-2) from flowmap
* Some Foam for fast water (also influenced by flow map)
* ScreenSpace Reflections 
  * since the water has arbitrary slopes and levels!
  * accelerated with a custom "MaxMap" for faster raytracing

### Sky Rendering
Athmospheric scattering, rendered into a fairly low res cubemap (doesn't really need many pixels!). Since I honestly didn't want to spend much time on this complicated topic, I use an existing implementation described [by Florian Boesch here](http://codeflow.org/entries/2011/apr/13/advanced-webgl-part-2-sky-rendering/) and did some adjustments to fit my needs.

### Postprocessing
Filmic Tonemapping with simple Luminance adaptation.

## Notes on Code
* Using some fancy C++11 feature
* Renderer is based on some gl wrapper classes that are **not** meant to abstract OpenGL but just to make things easier

# Todo/Planned Features
(List not complete, mostly a memory aid to my self)

## Handling
* Add/Remove water with mouse
Update: Possible now, but also happens when doing sth. in the TweakBar which is terribly annoying

## Rendering
* Better grid topology (mediocre atm when it comes to water intersection & popping reduction)
* Compute Irradiance Spherical Harmonic from Skybox to light water and terrain
* Better fine waves (since simulation has its limits...) - simple but confusing normalmap atm
* Grass
* Culling
* Other Vegetation?
* Clouds
* Rain
* [Deferred MSAA](http://mynameismjp.wordpress.com/2010/08/16/deferred-msaa/) sounds like a good idea

## Simulation
* [Fancy erosion stuff](http://dl.acm.org/citation.cfm?id=1632592.1632622)
* Wind
* Rain/Evaporation
* [Water Spray](https://smartech.gatech.edu/bitstream/handle/1853/3599/94-32.pdf;jsessionid=D2544DF87A92278ACE32D34E986C09BB.smart2?sequence=1)?

## Misc
* Moar sliders - make more stuff tweakable, still many magic numbers in code
* Less sliders - make parameters more interdependant, compute stuff; make things tweakable the EASY way
* Good default values
* More OpenGL wrapper stuff - especially these Samplers are annoying!
* Better specification of dependencies to ezEngine
** Should only use major releases
