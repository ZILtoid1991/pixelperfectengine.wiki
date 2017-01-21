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