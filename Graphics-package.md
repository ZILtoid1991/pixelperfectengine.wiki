# outputScreen.d

## class OutputScreen

Uses SDL to output the content of the class Raster to the screen. Implements the RefreshListener interface for connection with the Raster class.

 * private SDL_Window* window: The window itself.
 * private IRaster mainRaster: Stores the main raster.
 * SDL_Renderer* renderer: Used to create SDL_Textures for the raster.

### Contructor(const char* title, ushort x, ushort y)

Creates an SDL_Window for output. Throws an exception if something doesn't work.

* title: The title in the window.

* x, y: Resolution.

### Destructor

Frees the resources acquired through SDL.

### void setMainRaster(IRaster r)

Sets the main raster through value r. Useful if the program uses multiple rasters.

### void refreshFinished()

Displays the framebuffer on the screen from the main raster.

### static void setScalingQuality(string q)

Sets the scaling quality globally for the program. Possible q values are: "0", "1", "2", "3". Called from system.config when loading a config file.

### static void setDriver(string drv)

Sets the driver globally for the program. Possible drv values are: "direct3d", "opengl", "opengles2", "opengles", "software". Called from system.config when loading a config file.

# common.d

Contains common elements like coordinates.

## struct Coordinate

Represents a box on a 2D field. Stores the upper-left and lower-right corners for rendering, collision detection, drawing, windowing, and other purposes. Can represent absolute coordinates on a sprite layer or relative coordinates on a window or bitmap. All coordinates in the engine are counted from the top left corner of the screen.

* public top, bottom: y coordinates.
* public left, right: x coordinates.

### constructor(int left, int top, int right, int bottom)

Default constructor, which initializes the values.

### int getXSize()

Returns the x size.

### int getYSize()

Returns the y size.

### void move(int x, int y)

Moves the box's upper left corner to the given coordinate.

### void relMove(int x, int y)

Moves the box's upper left corner by the given values.

# bitmap.d

Contains two kinds of bitmaps: 16bit indexed and 32bit non-indexed. On indexed ones, color #0 is treated as transparent by the drawing algorithm, otherwise transparency is done via setting the given color's alpha on the palette to 0.

## class Bitmap16Bit.

16 bit indexed bitmap.

### Constructor (int x, int y)

Creates an empty bitmap at the given size.

### Constructor (ushort[] p, int x, int y)

Creates a bitmap from the array. Throws a BitmapFormatException if the array is shorter than x*y.

### ushort readPixel(int x, int y)

Reads a pixel from the given point (slow).

### ushort[] readRow(int row)

Reads a whole row of pixels from the bitmap.

### ushort[] readRowReverse(int row)

Reads a whole row of pixels from the bitmap, but counted from the bottom.

### ushort[] readChunk(int row, int offsetL, int offsetR)

Reads a row, but skips pixels from the sides described by offsetL and offsetR.

### ushort* getPtr()

Gets the pointer of the array for fast access.

### void writePixel(int x, int y, ushort color)

Writes the color into the bitmap at the given location (x, y). (slow)

### void resize(int x, int y)

Resizes the bitmap. NOTE: This function does not perform scaling, might end up corrupting the data stored by this class.

### void clear()

Clears the content of the bitmap.

### int getX()

Returns the x size of the bitmap.

### int geY()

Returns the y size of the bitmap.

### void swapX()

Currently unimplemented.

### void swapY()

Flips the bitmap around the y axis.

## class Bitmap32Bit

32 bit non-indexed bitmap. Pixel format: ARGB.

### Constructor (int x, int y)

Creates an empty bitmap at the given size.

### Constructor (ubyte[] p, int x, int y)

Creates a bitmap from the p array.

### ubyte[4] readPixel(int x, int y)

Reads a pixel from the given point. (slow)

### ubyte[] readRow(int row)

Reads an entire row.

### ubyte[] readRowReverse(int row)

Reads an entire row, but counted from the bottom.

### ubyte[] readChunk(int row, int offsetL, int offsetR)

Reads a row, but skips pixels from the sides described by offsetL and offsetR.

### void writePixel(int x, int y, ubyte r, ubyte g, ubyte b, ubyte a)

Writes a pixel at the given point. (Slow)

### ubyte* getPtr()

Gets the pointer of the array for fast access.

### int getX()

Returns the x size of the bitmap.

### int geY()

Returns the y size of the bitmap.