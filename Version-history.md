### 0.1

Initial version

### 0.9.0

First really useable version

THIS VERSION OF THE ENGINE IS INCOMPATIBLE WITH THE PREVIOUS 0.1 VERSION! IF ANYONE ACTUALLY USED MY ENGINE (which I highly doubt), THEN MODIFY YOUR CODE TO WORK WITH THIS VERSION OF THE ENGINE.

REMOVED: 
 * Class color, due to the overhead it generated. 
 * AbstractSprite and its child classes. Generated too much overhead, only the Bitmap16Bit class left, and the sprite positions are now handled by the SpriteLayer. 
 * Per sprite transparency index.

ADDED: 
 * Input support for keyboard and joysicks. 
 * TGA file loader for sprites. 
 * Sound support via SDLMixer. 
 * Pixel precise collision detection. 
 * Preliminary background tester.

FIXED: 
 * Speed issues. Now it's capable of rendering hundreds of sprites without slowdown, due to removing all the overhead and changing the rendering method.

### 0.9.1-rc1

Even more usable version.

REMOVED:

* Indirect rendering, now it renders directly onto an SDL_Texture.
* BackgroundTester, will be replaced with a different, integrated system.
* ILayer interface as it was mostly useless.

REPLACED:

* SDL_Surface with SDL_Texture as the engine uses its own methods for rendering.
* emesex_tga with Derelict_FI for a wider support of more file formats and direct reading of index values.
* Collision detection now tests a row at once instead of by each pixel.

ADDED:

* Transparency support with 4 pixel simultaneous alpha blending. Rendering speed is hugely improved.
* Bitmap32Bit, which enables support for palette-free graphics.
* Config file support, based on XML. (not up to date with every new engine feature)
* Map format, based on XML.
* New custom bitmap file format (XMP - Extendible Bitmap File).
* Support for drawing operations (blitter, etc, a lot of them via SSE).
* Force feedback support.
* Concrete GUI.
* Editor for maps (currently unfinished, can import for XMP files).
* Getting the rendering engine ready for multi-threading via "interlaced rendering".

FIXED:

* Controller support.
* Higher speeds on CPUs with fewer L2 cache.

### 0.9.1-rc2

REMOVED:

* Duplicate files.
* Unused functions in various interfaces.

REPLACED OR CHANGED:

* Rendering is now done via unified functions for better portability and higher performance.
* Palette is passed as a pointer now instead of an array.
* Rawdata of maps are embedded as XML Processing Instructions (<?map {place of data}?>)through a string and character escaping question marks to avoid an accidental '?>'.

ADDED:

* keymodignore for keybindings.
* PopUpElement (not fully implemented and not working!).
* Configuration profile is updated.
* Full screen and video mode support (only partly tested).
* The basis for the support for aspect ratio.
* LayerRenderingMode for all layers.

FIXED:

* A rendering bug on TileLayer regarding of the first tile.
* Better compatibility with Posix systems.

### 0.9.1

REMOVED:

* Various writeln()s I left there to debug various subsystems.
* Various functions of the editor due to reconstruction.

REPLACED OR CHANGED:

* Bitmap16Bit.generateStandardCollisionModel() now returns type AdvancedBitArray.
* Coordinate.getXSize() and Coordinate.getYSize() are deprecated. They'll remain in the code until 1.0.0, their replacements are Coordinate.width() and Coordinate.height().

ADDED:

* MenuBars.
* PopUpElements got fully implemented.
* ElementContainer.getAbsolutePosition(WindowElement sender).
* Certain functions of ElementContainer got moved to StyleSheetContainer to unify certain fuctions.

FIXED:

* Collision detection. Currently uses a temporary algorithm, which will be replaced with a faster one.

### 0.9.2-rc1:

CHANGED:

* Preview.
* Rendering type selection is now done via delegates for better readability.
* Certain rendering functions are now called from inside of other functions to avoid unnecessary callings.

ADDED:

* Preliminary support for non-x86 systems (untested) through conditional compiling.

### 0.9.2-rc2:

ADDED:

* Two way dictionaries for translating between string and int data.

CHANGED:

* ConfigurationProfile now uses SDLang instead of XML for better readability.
* Separate alpha-mask creation was replaced with a fast alternative that uses SSE2.

FIXED:

* Some pretty serious bugs in the SpriteLayer that were left unnoticed due to quick debugging.

# Experimental builds

##0.9.1

###2016.08.12

REMOVED:

 - Rendering to the Bitmap16Bit class. Instead all layers now render to SDL_Texture.
 - Background tester, will be replaced with a different one.

REPLACED:

 - Instead of the emesx TGA, it now uses the imageformats library.
 - SDL_Surface with SDL_Texture as the engine uses its own methods for "blitting".

ADDED:

 - Transparency support with 4 pixel simultaneous alpha blending. Rendering speed is hugely improved.
 - Bitmap32Bit, which enables support for palette-free graphics.
 - Config file support, based on XML.
 - Map format, based on XML, uses external binary files for storing map data.
 - New custom bitmap file format (XMP - Extendible Bitmap File).
 - Support for drawing operations.
 - Force feedback support.
 - Custom in-engine framework called "Concrete".
 - Editor for maps (currently unfinished).

FIXED:
 - Controller support.
 - The engine now capable of rendering at 60FPS as long as certain things kept with moderation (resolution, number of sprites, etc.).

CURRENTLY BROKEN:
 - Collision detection. Will be modified to use bitarrays and test multiple pixels at once (up to 64!), but have to write my own type as D's standard bitarray doesn't support certain things I need (array slicing, non-destructive operations, etc).
 - Tilelayer. Needs to be rewritten for the new rendering format (4 pixels at once) and I have to add a standard transparent tile to save CPU time.

###2016.12.13

FIXED:
 - XMP file format support.
 - There were a minor bug with the sprite rendering engine, now it's fixed.
 - Tilelayer is has been rewritten, now the rendering code is readable and has 3 different kind of rendering modes to reduce stress on the CPU.

REPLACED:
 - The Imageformats library was replaced with FreeImage.
 - Event handling is now done via objects.
 - Most blitter operations use SSE.

ADDED:
 - Font support
 - Stylesheet support for Concrete

###2016.12.31

FIXED:
 - The new implementation of the TileLayer finally works.

REPLACED:
 - The map format is currently being rewritten to be similar to XMP.
 - The Raster's constructor has been replaced, certain functions were integrated.

MOVED:
 - Coordinates are now in graphics.common

ADDED:
 - Getting the rendering engine ready for multi-threading via "interlaced rendering"

REMOVED:
 - ILayer, and a few outdated functions

###To do list

 - Remove deprecated functions only introduced for this version.
 - Add support for basic sprite editing in the editor.
 - Add MMX alpha blending and blitter support for legacy CPUs.
 - Reduce rendering time by reducing redraw areas.