# Basics:
The file begins with an 8 (or 12 byte with 64 bit extension) header, all little endian. The first 4 bytes are general descriptors (bits 0-3: compression algorithm, bit 4: long header, bit 5: long file mode, the rest is reserved for future use, bits 24-31 are user defined). The 4/8 byte integer (signed) is the length of the XML header. After the XML header, there's the data for the tilemaps and other things as binary (rawdata).
**UPDATE:** This will be rejected and will be replaced with an XMLProcessingInstruction, beginning with <?map, and ending with ?>, with the possible use of escape characters to avoid an accidental '?>'. Scripts will be similarly contained within the file (<?python ?>, <?lua ?>, <?lisp ?>, etc.).

# Supported XML tags and attributes
\<MAP\>: Root element of the document.
## \<Metadata\>
Stores the data of the creator and/or the creation, non-standardized. By default it's sub-elements are being parsed into an associative array and backwards like this: `<Element>Data</Element> <=> metadata[Element] = "Data"`

## \<Script\>
Stores script related for the whole of the map. All script elements share these common tags:
* name: Name of the script, if a script named main it's being started automatically.
* language: The language of the given script, Lua by default.
* file: If present, then it points to an external file containing the script.

## \<TileLayer\>
Stores the data for a TileLayer type Layer.
* name: Used mainly for identification in editors.
* tX, tY: Size of the tiles.
* mX, mY: Size of the map.
* sX, sY: Ratios for the built-in autoscroll in double.
* dataOffset: The start of the data in the rawdata block.
* dataLength: The length of a given data block.
* subtype: Can specify various things (eg. 32 bit mode).
* priority: Drawing priority on a screen (0 = lowest).

###  \<File\>
Loads the tiles needed to be displayed from their respective files
* Source: Relative path from the application file to the XMP file, can also point into archives.
* \<TileSource\>: Subelement of File, contains the name of the tile as text. Attributes are: wCharID= Gives how it's represented on the map; source= the ID of the bitmap in the XMP file.

###  \<Script\>
Stores a script in a certain language tied to the given layer.

## \<SpriteLayer\>
Stores data related to SpriteLayers.
* name: Used mainly for identification in editors.
* sX, sY: Ratios for the built-in autoscroll in double.
* subtype: Can specify various things (eg. 32 bit mode).
* priority: Drawing priority on a screen (0 = lowest).

### \<File\>
Used mainly by editors, loads objects to represent them in the editing process from file.
* Source: Relative path from the application file to the XMP file, can also point into archives.
* <ObjectSource>: Descripts an object that needs to be loaded from the given file. The text descripts the name of the object. It's tag is: source= ID of bitmap in the XMP file.

### \<Object\>
Descriptor for a visible sprite object or for even a script. Can store further data in XML tags (eg. stats).
* ID: The type ("class") of the object.
* num: Gives the SpriteLayer the identification number, which also descripts the priority (lower equals higher).
* x, y: The coordinate for the handle (Top=left corner).
* \<Script\>: Stores script data tied to the given object.

### \<Script\>
Script tied to the layer globally. Can define classes if the scripting language has support for it.