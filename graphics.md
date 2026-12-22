# Graphics and Music Challenges for Classic-Style Computer Applications

[**Peter Occil**](mailto:poccil14@gmail.com)

The following are challenges I make to the computer community, relating to:

- [**Graphics for classic-style game development**](#Graphics_Challenge_for_Classic_Style_Games).
- [**MIDI music synthesis for classic-style games and apps**](#Building_a_Public_Domain_music_synthesis_library_and_instrument_banks).
- [**Tileable wallpapers with limited colors and resolution**](https://peteroupc.github.io/classic-wallpaper).
- [**Other challenges and projects**](#Other_Challenges_and_Projects).

All may interest 1990s computer users.

<a id=Contents></a>

## Contents

- [**Contents**](#Contents)
- [**Graphics Challenge for Classic-Style Games**](#Graphics_Challenge_for_Classic_Style_Games)
    - [**Summary**](#Summary)
    - [**The Specification**](#The_Specification)
    - [**Classic Graphics in Scope**](#Classic_Graphics_in_Scope)
    - [**Optional Limits**](#Optional_Limits)
    - [**Notes on Specification**](#Notes_on_Specification)
        - [**Screen resolutions**](#Screen_resolutions)
        - [**Frame rate**](#Frame_rate)
        - [**3-D graphics**](#3_D_graphics)
        - [**Graphics in video arcade games**](#Graphics_in_video_arcade_games)
        - [**Screen image effects (filters)**](#Screen_image_effects_filters)
        - [**Sounds**](#Sounds)
        - [**Memory**](#Memory)
        - [**Miscellaneous**](#Miscellaneous)
    - [**Seeking Comments**](#Seeking_Comments)
    - [**System Requirements and Specific Video Games**](#System_Requirements_and_Specific_Video_Games)
    - [**Further Reading**](#Further_Reading)
- [**Building a Public-Domain music synthesis library and instrument banks**](#Building_a_Public_Domain_music_synthesis_library_and_instrument_banks)
- [**Other Challenges and Projects**](#Other_Challenges_and_Projects)
    - [**Classic desktop wallpaper**](#Classic_desktop_wallpaper)
    - [**Button and border styles for classic interfaces**](#Button_and_border_styles_for_classic_interfaces)
    - [**Sound bank development guide**](#Sound_bank_development_guide)
    - [**Guide for creating 3-D models in the pre-2000 style**](#Guide_for_creating_3_D_models_in_the_pre_2000_style)
    - [**Book-form tutorial on pre-2000 computer graphics programming**](#Book_form_tutorial_on_pre_2000_computer_graphics_programming)
- [**Acknowledgments**](#Acknowledgments)
- [**License**](#License)
- [**Notes**](#Notes)

<a id=Graphics_Challenge_for_Classic_Style_Games></a>

## Graphics Challenge for Classic-Style Games

An interesting challenge for game developers, relating to designing games with classic graphics that run on an exceptional variety of modern and recent computers.

In this document, _classic graphics_ or _pre-2000 graphics_ generally means two- or three-dimensional graphics achieved by video games up to some year earlier than 2000, before the advent of programmable "shaders".  For details, see "[**Classic Graphics in Scope**](#Classic_Graphics_in_Scope)", later.

This challenge is intended to encourage the making of&mdash;

-  modern video games that simulate pre-2000 graphics and run with very low resource requirements (say, 64 million bytes of memory or less) and even on very low-end computers (say, those that date from 2010 or earlier or support Windows 7, Windows XP, or even older), and
-  graphics engines and editors (especially free and open-source ones) devoted to pre-2000 visuals and meant for developing such modern video games.[^1]

Most desktop and laptop computers from 2010 on, and most smartphones from 2016 on, can render even high-detail graphics meeting this challenge in software, without specialized video cards.[^2]

The challenge sets an _upper bound_ on the kind of computer graphics that are of interest.  Further [**constraints to graphics computation**](#Optional_Limits) (such as memory, resource, color, game screen width and height, or triangle limits) are highly encouraged. It is also encouraged to establish a lean programming interface for this specification; for details, see "[**Lean Programming Interfaces for Classic Graphics**](https://peteroupc.github.io/graphicsapi.html)".

<a id=Summary></a>

### Summary

- Game screen has no more pixels than a 640-by-480 screen.
- Up to 12,800 triangles "per frame" (fewer if the game screen is smaller).
- Textures and vertex colors up to 16 bits per pixel.
- Up to 256-by-256 textures if screen width or height is 256 or greater.
- Any number of these 3-D features: Z buffering, flat shading, Gouraud shading, per-vertex specular highlighting, per-vertex depth-based fog, 3-D line drawing, two-texture blending, MIP mapping, bilinear filtering, edge smoothing, perspective correction, alpha blending.
- Up to four 2-D layers, or up to three of them and one 3-D layer.
- 2-D tiles and sprites.
- Tiles have the same width, height, and bits per pixel, up to 8 bits per pixel.
- Sprites have up to 16 bits per pixel.
- Up to 1200 sprites (fewer if the game screen is smaller).
- Up to 256-by-256 sprites (limit can be smaller if game screen is smaller).
- Transparency in layers, tiles, and sprites is allowed, but semitransparency is not.
- Must support software rendering.
- Music is in standard MIDI files only.

<a id=The_Specification></a>

### The Specification

Limit 3-D graphics to the following\:[^3]

1. The number of _primitives_ that can be shown at a time ("per frame"\)[^4] is limited (see later in this specification). The number of _vertices_ that can be shown at a time is 3 times the maximum number of primitives. In this specification:
    * A _primitive_ is a triangle or a line segment.  Alternatively, a primitive is a triangle, a line segment, or a convex quadrilateral.
    * A _vertex_ (plural: _vertices_) has at least these properties: a three-dimensional position (x-, y-, and z-coordinates) and a _vertex color_ of a format given later.  A vertex may also have one or more pairs of _texture coordinates_ (u- and v-coordinates) depending on whether the vertex belongs to a texture-mapped or texture-blended primitive.[^5]
    * Each vertex of a primitive points to a vertex from the vertex list described later.
2. Each _texture_ (a rectangular image that is applied to the surface of 3-D objects)&mdash;
    * is in a 16-bit-per-pixel format, where each pixel has a vertex color format given later in this specification, or
    * is in a 1-, 2-, 4-, or 8-bit-per-pixel format and has a table of colors with that color format.
3. The width and height of each texture are each powers of 2.  Besides this, textures need not have square dimensions.
4. For 3-D graphics, any number of the following features are supported:[^6]
    - Z buffering (depth buffering).
    - Flat shading.
    - Gouraud shading.
    - Per-vertex specular highlighting.
    - Per-vertex depth-based fog.
    - 3-D line drawing (by approximating the line at integer coordinates).
    - Two-texture blending.
    - MIP mapping of textures.
    - Bilinear filtering of textures.
    - Edge antialiasing (smoothing)[^7].
    - Perspective correction (outside the vertices)[^8].
    - Alpha blending.[^9]
5. Only the following color formats are supported for vertex colors:
    * The red, green, and blue components occupy up to 5 bits each. No transparent or translucent pixels.
    * The red and blue components occupy 5 bits each and the green component occupies 6 bits. No transparent or translucent (semitransparent) pixels.
    * The red, green, and blue components occupy up to 5 bits each. A 1-bit alpha component marks transparent pixels.  No translucent pixels.
    * For 3-D rendering only: The red, green, and blue components occupy 4 bits each, and a 4-bit alpha component marks transparent and translucent pixels. (Translucent pixels enable alpha blending.)

Limit 2-D graphics to the following\:[^10]

1. Layers:
    1. Up to four _2-D layers_ can be displayed at a time.  Each 2-D layer is a rectangular array of references to _tiles_ (see later), and can also be called a _tile map_.[^11]
    3. If 3-D graphics are being displayed, one of the 2-D layers is replaced with a _3-D layer_, which is an image on which the 3-D graphics are drawn. Which 2-D layer is replaced this way can vary over time.
    4. The 2-D layers may contain transparent pixels.  The 3-D layer may contain transparent and translucent (semitransparent) pixels.
    5. The upper-left corner of a 2-D layer can be placed anywhere relative to the game screen and even outside it.  The 3-D layer's upper-left corner and dimensions are the same as the game screen image's.
2. Tiles. A _tile_ is a small rectangular array of pixels.
    1. Tiles share width in pixels, height in pixels, and number of bits per pixel.
    2. If tiles have fewer than 8 bits per pixel, each tile uses one of 16 color tables.  If tiles have 8 bits per pixel, they use the same 256-color table.
    3. Each color in each color table used by tiles is of a vertex color format given earlier.
3. Sprites.  A _sprite_ is a rectangular array of either tiles or pixels.
    1. Each sprite made of pixels (rather than tiles) has a pixel format allowed for textures, given earlier.
    2. Each sprite can be drawn above or below any of the 2-D or 3-D layers.
    3. The upper-left corner of a sprite can be placed anywhere relative to the game screen and even outside it.
4. The drawing of sprites and tiles with transparency (that is, the drawing of some or all of their pixels) is supported.[^12] Sprites and tiles with translucent (semitransparent) pixels are not supported, and drawing sprites and tiles with translucency is also not supported.

Other requirements:

- **Rendering in software:** The game includes a mode in which the graphics are _rendered in software_.  This means that their rendering does not rely on a video card or graphics accelerator, whether directly or indirectly (such as through GDI, OpenGL, or Direct3D), with the sole exception of sending a finished game screen image to the player's display (such as through GDI’s `StretchDIBits` or copying to video memory).  (Implementing a subset of [**OpenGL ES**](https://registry.khronos.org/OpenGL/index_es.php) 1.1 or [**OpenGL**](https://registry.khronos.org/OpenGL/index_gl.php) 1.1 in software without relying on a video card or graphics accelerator is allowed.)  The game can optionally support hardware acceleration of graphics as well (and can even use such acceleration by default when the game detects its availability).
- **Music:** Music is in the Standard MIDI File (SMF) format only.[^13]

The following are decided by the application:

1. The width and height of the game screen image in pixels. (This corresponds to what in other contexts is called a "screen resolution".) The game screen image has no more than 307,200 total pixels (that is, no more pixels than a 640-by-480 screen, or a screen with 640 pixels horizontally and 480 vertically).[^14]
2. If 3-D is supported:

    1. The maximum number of primitives shown simultaneously ("per frame"\)[^4].  This number is no more than screen width times screen height divided by 24. (Thus, the number of vertices per frame is no more than screen width times screen height divided by 8.  See examples later in this specification.)
    2. Whether convex quadrilaterals (in addition to triangles and line segments) are 3-D primitives for purposes of the primitive limits.
    3. Which 3-D features are supported, as given in point 5 of the 3-D graphics section (for example, Gouraud shading, perspective correction, line drawing).  (This can also be expressed as a subset of OpenGL 1.1 or OpenGL ES 1.1 that the application implements.)
    4. The maximum width and height of a texture in pixels.  Each is no more than 256 and no more than the larger of the screen width and the screen height.
    5. Whether translucent pixels, transparent pixels, or both are supported in vertices and textures.

3. If 2-D tiles and sprites are supported:

    1. The number of 2-D layers (up to four).
    2. The number of bits per pixel that tiles have: 1, 2, 4, or 8.
    3. The width and height of each tile, in pixels. The width is no more than 32, and the height is no more than 32.[^15]
    4. The maximum width and maximum height of a sprite in pixels. Each is no more than the following: Take the larger of the screen width and screen height, then divide by 4, then round up to the nearest power of 2.
    5. The maximum number of sprites displayed at a time on the game screen, no more than (screen width &times; screen height) / 256, rounded up.[^16]
    6. Whether sprites made of tiles, sprites made of pixels, or both are supported.

The following are optional features; the application decides:

1. Whether the application supports game screens with more pixels than a 640-by-480 screen, in addition to the primary width and height of the game screen.
2. Whether hardware acceleration is supported in addition to rendering in software.
3. Whether tiles can be flipped horizontally and/or vertically.
4. Whether sprites can undergo a 2-D affine transformation (such as a rotation, enlargement, shrinking, or shearing).
5. Whether sprites can be flipped horizontally and/or vertically (even if affine transformation of sprites isn't supported in general).[^17]
6. Whether at least one of the 2-D layers can undergo a 2-D affine transformation.

&nbsp;

>
> **Notes:**
>
> 1. The following are recommended for this challenge:
>
>     1. Image files used by the game should not store "pre-pixelated" textures, sprites, or tiles.  A "pre-pixelated" image results when an image is enlarged in advance with point filtering (also called point sampling or nearest-neighbor filtering), with the result that some or all of the resulting image's rows and columns are repeated.
>     2. The game should use graphics and sound routines that implement the specification in software, are portable to diverse platforms, and have a minimum of code.
>     3. The General MIDI System level 1 should be followed for the game's music files.[^18]
>
> 2. For years earlier than 1999, some of the 3-D features mentioned in the specification (such as texture blending or alpha blending) might not be typical.
> 3. As given later in this document, a default width and height of 800 &times; 600 for the game screen and a limit of, say, 60,000 primitives per frame would be beyond the spirit of this specification.  But that width, height, and limit (together with a target rate of 60 frames per second) can still serve as a "stress test" for any software renderer seeking to implement this specification.
>
> **Examples:**
>
> 1. The following limits apply for various widths and heights of the game screen.  An application can decide on lower limits than the ones shown.
>
>     | Width and height | Max. primitives per frame | Max. vertices per frame | Max. texture size | Max. sprite size | Max. sprites |
>       ---- | -- | -- | ---- | ---- | -- |
>     | 640 &times; 480 | 12800 | 38400 | 256 &times; 256 | 256 &times; 256 | 1200 |
>     | 256 &times; 192 | 2048 | 6144 | 256 &times; 256 | 64 &times; 64 | 192 |
>     | 320 &times; 200 | 2666 | 8000 | 256 &times; 256 | 128 &times; 128 | 250 |
>     | 320 &times; 240 | 3200 | 9600 | 256 &times; 256 | 128 &times; 128 | 300 |
>     | 512 &times; 384 | 8192 | 24576 | 256 &times; 256 | 128 &times; 128 | 768 |
>     | 480 &times; 360 | 7200 | 21600 | 256 &times; 256 | 128 &times; 128 | 675 |
>     | 640 &times; 360 | 9600 | 28800 | 256 &times; 256 | 256 &times; 256 | 900 |
>     | 640 &times; 400 | 10666 | 32000 | 256 &times; 256 | 256 &times; 256 | 1000 |
>
> 2. For a 640-by-480 game screen and a frame rate of 60 frames per second, the maximum number of primitives per second is 768,000 (= 60 &times; (640 &times; 480) / 24); for 320 &times; 240, it is 192,000.
>
> 3. The following is one way to implement the 3-D portion of this specification:
>
>     - Game screen: 512 &times; 384.
>     - Primitives per frame: up to 5000.  Primitives are triangles and line segments, not quadrilaterals.
>     - Maximum texture size: 128 &times; 128.
>     - Implements a subset of OpenGL ES 1.1, rendered in software.
>     - Has a game engine that renders only in that subset of OpenGL ES 1.1.
>     - No translucent or transparent pixels.
>
> 4. One way to implement the 2-D limits is: Game screen is 640 &times; 480; four 2-D layers; tiles have 4 bits per pixel; tiles are 16 &times; 16 pixels; maximum sprite size 64x64 pixels; up to 192 sprites at a time; sprites are made of pixels.

<a id=Classic_Graphics_in_Scope></a>

### Classic Graphics in Scope

This specification for "classic graphics"[^19] in modern games largely reflects the visual limitations of&mdash;

- consumer PCs (personal computers) and other home computers released before 2000 (see example 1 later in this section);[^20]
- game consoles (handheld and for TVs) released before 2000;
- arcade machines with similar performance to machines described earlier;[^21]
- videotex protocols before 1995;[^22]
- personal digital assistants, palmtop PCs, graphical calculators, learning toys with an electronic display, and mobile phones with similar performance to consumer PCs from before 2000 (see example 2 later in this section); and
- the Game Boy Advance and Nintendo DS, both of which were released after 2000 but have relatively meager graphical ability.

Video games and other software programs released in 2000 or later are out of scope, even if they were designed for hardware that launched before 2000.  The exceptions are:

- Video games released before 2010 for the Nintendo DS or the Game Boy Advance.
- Video games released before 2007 for personal digital assistants, graphical calculators, learning toys, and mobile phones that do not exceed the performance of consumer PCs released before 2000.  See example 2 later in this section.

NVIDIA GeForce 256 (late 1999) is out of scope.  Some arcade machines, such as SEGA Model 3 (1996) and SEGA NAOMI (1998), may have 3-D features beyond what is "classic" here.  Video games released in 1998 or 1999 for Dreamcast (1998) are borderline cases; they are at most barely within the spirit of this challenge. (See "System Requirements and Specific Video Games", later.)

> **Examples:**
>
> 1. In general, PC applications that feature classic graphics include:
>
>     - Windows applications written for DirectX versions earlier than 7 and using Direct3D or DirectDraw for their visuals.
>     - Windows games using GDI or [**WinG**](https://www.pcgamingwiki.com/wiki/List_of_WinG_games) for graphics and supporting Windows 98 or earlier.  Examples are  _Chip's Challenge_ for Windows (1992) and Brian Goble's _The Adventures of MicroMan_ (1993).
>     - Games for MS-DOS or PC-9801 that were published before 2000.  Examples are _Quake_ (1996), _WarCraft_ (1994), and the first titles of the Touhou Project series (1997-1998).
>     - Games using [**OpenGL**](https://registry.khronos.org/OpenGL/index_gl.php) 1.2 or earlier for graphics.[^23]
>     - So-called "multimedia titles" from the 1990s, or applications resembling interactive versions of books (generally reference and other nonfiction works), complete with sound, animation, and video.  See "Multimedia PC Level 1 and Level 2 Specifications" by the Multimedia PC Marketing Council.
>
> 2. In general, video games covered by the phone exception include games released before 2007 for:
>
>    - The [**Sharp MI-Zaurus**](https://dench.flatlib.jp/app/chiraks_em) (2000).
>    - Symbian OS.
>    - Mobile phones, palmtop PCs, and personal digital assistants running Windows CE 5.0 or earlier, including when the graphics are drawn using [**Direct3D Mobile**](https://learn.microsoft.com/en-us/previous-versions/windows/embedded/aa452478%28v=msdn.10%29).
>    - Mobile phones and personal digital assistants, when the graphics are drawn using:
>        - Java Micro Edition, its Mobile Information Device Profile (MIDP, [**Java specification request 37**](https://jcp.org/en/jsr/detail?id=37) and [**JSR 118**](https://jcp.org/en/jsr/detail?id=118)), or extensions (especially [**JSR 184, Mobile 3D Graphics API**](https://jcp.org/en/jsr/detail?id=184)).  Or...
>        - [**OpenGL ES**](https://registry.khronos.org/OpenGL/index_es.php) 1.1 or 1.0 specification (either the Common profile or the Common-Lite profile with fixed-point but not floating-point arithmetic).
>
>    If there is interest, this exception could expand to the years 2007 and 2008 and thus include certain video games for the original iPhone from 2007.[^24]
>
> **Note:** Screen savers (computer programs that show a moving picture when the computer remains idle for a time) can be treated as video games for purposes of this challenge.  Indeed, screen savers have many of the same graphical abilities as video games; it's just that most screen savers end when a key is pressed or the mouse is moved.
>

The games _Quake III Arena_ and _Falcon 4.0_ can be considered an upper limit to what is considered "classic graphics" in this specification.  See also the appendix.

<a id=Optional_Limits></a>

### Optional Limits

A game may impose further constraints to [**this specification**](#The_Specification) (for example, to reduce the maximum number of 3-D triangles, to disallow 3-D graphics, to reduce the number of colors per tile allowed, or to [**reduce to a limited set the colors**](https://peteroupc.github.io/classic-wallpaper/docs/palettes.html) ultimately displayed on screen).  I would be interested in knowing about these limitations that a new game that adopts this document decides to impose.

Examples of optional constraints are the following:

- The game displays no more than 16 colors at a time.[^25]
- The game is limited to the 16 colors of the so-called _VGA palette_: <span style='background:rgb(0,0,0);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(128,0,0);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(0,128,0);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(128,128,0);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(0,0,128);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(128,0,128);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(0,128,128);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(128,128,128);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(192,192,192);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(255,0,0);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(0,255,0);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(255,255,0);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(0,0,255);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(255,0,255);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(0,255,255);border:1px black'>&nbsp;&nbsp;&nbsp;</span><span style='background:rgb(255,255,255);border:1px black'>&nbsp;&nbsp;&nbsp;</span>.
    - In the 8-bit-per-component color format, this palette's colors are: light gray, that is, (192, 192, 192); or each color component is 0 or 255; or each color component is 0 or 128.
    - In the vertex color format, the closest colors to this palette are: 24/24/24; or each color component is 0 or 16; or each color component is 0 or 31.
- The game displays no more than 256 colors at a time.[^26]
- The game is limited to a fixed set of 236 colors plus black and white.
- The game is limited to a fixed set of 256 colors, of which one is black and another is white.
- Drawing graphics with translucency (semitransparency) is not supported.
- All game files can be packaged in a ZIP file or Win32 program file that takes no more than&mdash;
    - 1,457,664 bytes (the capacity of a [**file-allocation-table (FAT) formatted high-density 3.5-inch floppy disk**](https://fitsonafloppy.com/)\),[^27] or
    - 1,213,952 bytes (the capacity of a FAT formatted high-density 5.25-inch floppy disk),[^28] or
    - 730,112 bytes (the capacity of a FAT formatted normal-density 3.5-inch floppy disk),[^28] or
    - 362,496 bytes (the capacity of a FAT formatted double-density 5.25-inch floppy disk),[^28] or
    - 65,536 bytes,[^29] or
    - 681 million bytes (slightly less than the maximum total size of files in a formatted CD-ROM).[^30]
- The game uses no more than 16 million bytes of system memory at a time.
- The game uses no more than 655,360 bytes of system memory (plus 262,144 bytes of additional memory for graphical use only) at a time.[^31]
- The game is a Win32 application compatible with Windows XP.
- The game is a Win32 application compatible with Windows 98.
- The game aims for a rate of 30 frames per second.
- The game's graphics must be _rendered in software_ (see specification).
- The game's rendering of visuals employs only 32-bit and smaller integers, integer arithmetic, and fixed-point arithmetic.[^32]
- The game's rendering of visuals employs only 32-bit and smaller integers, integer arithmetic, fixed-point arithmetic, and arithmetic involving 32-bit floating-point numbers (IEEE 754 binary32, or the commonly implemented meaning of the C language's `float` type).[^33]
- The game renders only white line segments on a black background (or vice versa), and displays no more than 600 of those segments at a time.  These line segments are drawn with an approximation at integer coordinates.
- The game runs with acceptable performance on [**80486-compatible processors**](https://www.dosdays.co.uk/topics/cpus.php#i486) at 33 or 50 megahertz.[^34]
- The game runs with acceptable performance on x86 processors at 100 megahertz.

<a id=Notes_on_Specification></a>

### Notes on Specification

This section has notes on this specification, such as how its requirements correspond to the graphics abilities of pre-2000 video games.

<a id=Screen_resolutions></a>

#### Screen resolutions

- Game screen images with more pixels than a 640-by-480 screen (such as 800 &times; 600) are not within the spirit of this challenge, even though more demanding games in the late 1990s, as well as the _PC 98 System Design Guide_ (1997), aimed for the 800 &times; 600 screen resolution or higher for 3-D graphics.  Indeed, for the most part, major game consoles and arcade machines in the 1990s and earlier supported screen resolutions with no more pixels than a 640-by-480 screen.[^35]

- Screen resolutions that have been used in classic games include:[^36]

    - Video graphics array (VGA) display modes: 640 &times; 480,[^37] 320 &times; 240,[^38] 320 &times; 200.[^39]
    - 4:3 aspect ratio: 640 &times; 480,[^37] 512 &times; 384,[^40] 400 &times; 300,[^41] 320 &times; 240,[^38] 256 &times; 192,[^42] 160 &times; 120.[^43]
    - Game console aspect ratios: 320 &times; 224,[^44] 256 &times; 224,[^45] 256 &times; 240,[^46] 240 &times; 160,[^47] 160 &times; 144.[^48]
    - 5:4 aspect ratio:[^49] 320 &times; 256,[^50]
    - Two-color graphics: 720 &times; 348,[^51] 640 &times; 200,[^52] 512 &times; 342.[^53]
    - Enhanced Graphics Adapter aspect ratio: 640 &times; 350.[^54]
    - 8:5 aspect ratio: 640 &times; 400,[^55] 320 &times; 200.[^39]
    - Other: 280 &times; 192,[^56] 480 &times; 272,[^57] 512 &times; 424, [^58] 400 &times; 240,[^59] 384 &times; 224,[^60] 160 &times; 200,[^61] 480 &times; 240.[^62]

    This is not a complete list.  Some game consoles, such as the Nintendo 64, allowed games to alter the screen resolution during gameplay.  [**Arcade game graphics**](#Graphics_in_arcade_video_games) are described later.

- As of November 1996, "[s]urveys indicate[d] that the great majority of [PC] users operate[d] in 640[ &times; ]480 resolution with 256 colors".[^63]

- A game can support&mdash;

    - multiple sizes for the area of the screen where the game's action is drawn, or
    - pixel-column or -row doubling as a "quality" setting,

    or both features, without changing the size of the game's image.  For example, the original _Doom_ (1993) supported several sizes of this kind (on PC, they were 96 &times; 48, 128 &times; 64, 160 &times; 80, and so on up to 288 &times; 144, as well as 320 &times; 168 and 320 &times; 200) and optional pixel-column doubling.[^64]

- Games within the scope of this challenge are meant to be run in a desktop window if the player's display is 800 &times; 600 pixels or larger.  The same is true if the game screen image's width is 620 or less, its height is 420 or less, and the player's display has a screen resolution of 640 &times; 480.  The game may also support full-screen display.

- Among video game consoles supporting NTSC- or PAL-compatible TV screens,[^65] a vertical resolution of&mdash;

    - 240 or 288 rows of video (respectively) in _progressive scan_ at nearly 60 frames or 50 frames per second, or
    - 480 or 576 rows of _interlaced video_ (in two passes, each pass drawing every other row) at nearly 30 frames or 25 frames per second,

    is commonly offered.  (By contrast, the horizontal resolution could vary in such cases.) Such TV screens draw 240 or 288 visible rows from top to bottom, whether in interlacing or progressive scan.  In the case of some NTSC-compatible TVs, though, the upper and lower portions of the image are hidden by the bezel, so that, in effect, only 224 rows in progressive scan or 448 rows of interlaced video may be visible (see Rodrigo Copetti's "Architecture of Consoles" series).

<a id=Frame_rate></a>

#### Frame rate

- No particular frame rate is required.[^66]
- Possible choices for the frame rate include 20, 30, 40, and 60 frames per second.  Rates beyond 60 were rare before 2000.[^67]
- For NTSC- and PAL-compatible TV screens, see the remark on frames per second in the previous section.
- _Doom_ (1993) operated at 35 frames per second but could not be run at that rate (under default settings) by typical PCs of the time.[^64]
- For comfort reasons, a minimum frame rate may be required for video games that offer "[**3-D vision**](https://www.pcgamingwiki.com/wiki/Glossary:Native_3D)" by rendering multiple views of the scene at a time, in conjunction with special glasses (for example, a SEGA Master System accessory) or a virtual-reality headset (for example, Nintendo's Virtual Boy).  But such games were rare before 2000.

<a id=3_D_graphics></a>

#### 3-D graphics

- The _PC 2001 System Design Guide_, _PC 99 System Design Guide_, _PC 98 System Design Guide_, and _PC 97 Hardware Design Guide_ gave guidelines for PC 3-D graphics hardware.[^68]  Of these guides, the _PC 2001 System Design Guide_ reflected the "current state of the industry" for such hardware as of 2000. (By contrast, neither the PC 95 Guide nor its supplement has requirements for 3-D hardware acceleration.)
- This specification allows for:
    - Prerendered graphics, to simulate showing highly detailed imagery.  The following are examples:
        - _Space Quest V_ (1993).
        - _Myst_ (1993).
        - [**_Star Wars: Rebel Assault_**](https://www.retro-gamers.it/en/features/star-wars-rebel-assault-cd-rom-spectacle/) (1993).
        - _Resident Evil_ for PlayStation (1996) employed prerendered backgrounds largely due to technical limitations[^69].
        - The original _Final Fantasy VII_ on PlayStation (1997) features prerendered video backgrounds for some of its playable scenes.
        - The arcade games _GP World_ (1984) and _Dragon's Lair_ (1983) depict their action in the form of full-motion video.
        - _Doom_ (1993) and _Duke Nukem 3D_ (1996) have 2-D sprites based on real or digital 3-D models.
        - [**_Total Annihilation_**](https://mavorsrants.blogspot.com/2012/04/total-annihilation-graphics-engine.html) (1997) includes 3-D models, but renders them in advance and caches the resulting images to 2-D sprites.
    - Drawing a 3-D graphic as a _voxel model_ \(formed from 3-D point samples called _voxels_\)[^70], as long as the model is rendered in software.  But drawing voxel models as polygon meshes is subject to the limits on the number of primitives and vertices.
- Stencil buffers[^71], bump mapping, and three- or four-texture blending are considered borderline pre-2000 graphics capabilities.[^72]  Supporting these features is optional.
- The following are not within the spirit of this challenge:
    - Displaying more than 20,000 triangles at a time (per frame), even for game screen images larger than 640 &times; 480.  Most 3-D video games before 2000 displayed well fewer than that, but there may be exceptions.[^73]  Moreover, a rate of much more than 20,000 triangles per frame is poorly suited for rendering in software.
    - Phong shading (per-pixel specular highlighting), ray tracing, and path tracing, which were too slow for real-time use in the 20th century.  Exceptions include:

        1. Per-screen-column _ray casting_, of the kind popularized in _Wolfenstein 3-D_ (1992).[^74]
        2. _Light maps_ with precomputed lighting (for example, Abrash 2007, chapters 68 and 69).

        Phong shading is not to be confused with the Phong lighting model; per-vertex lighting in software using the Phong lighting model is allowed.

- It wasn't until 1995 that 3-D video cards became widely available for consumer PCs.[^75] In 3-D video games for PCs "[i]n 1995/1996, it was not uncommon to have 30-50% of the game screen filled with polygons without textures" (according to an [**article**](https://retro.swarm.cz/s3-virge-325-vx-dx-gx-gx2-series-of-early-3d-accelerators-deep-dive/) that compared _Havoc_ [1995] with _Mortal Kombat 4_ [1997]).
- This specification is not centered on video games that offer "3-D vision" (see note under "Frame rate"), given how rare they were before 2000.
- The following suggests alternative primitive drawing rates an application can use.
    - Nadeau (1996)[^76] mentions: "[A] typical software implementation of the graphics pipeline for a Pentium PC can draw about 90,000 triangles per second. At a 60-Hz video refresh rate, the software can draw about 1500 triangles per refresh".  Assuming the Pentium processor's speed is 100 megahertz this suggests a target rate of 15 triangles per megahertz per frame.  For example, if the target processor speed is 250 megahertz or faster, the target rate is 3750 triangles per frame.
    - The first version of the Renderware library (1994) was claimed to draw about 40,000 polygons per second at resolution 400 &times; 400 on a 50-megahertz processor.[^77]  Assuming an average of 60 frames per second, the target rate would be about 13.33 polygons per megahertz per frame, or 666 polygons per frame.
<a id=Graphics_in_video_arcade_games></a>

#### Graphics in video arcade games

- From 1971 to 1979, arcade games tended to have white visuals drawn on a black screen; the screen image was one bit per pixel.  Some arcade cabinets in the late 1970s had a colored semitransparent overlay in front of the screen to lend color to the otherwise white graphics (an example is _Lunar Rescue_ [1979]).
- The practice of drawing graphics on a mostly black screen continued up to the early 1980s, but this time they were colored by the game itself rather than by an overlay.
- The visuals of some arcade games from 1979 to the early 1980s were made of white line segments.  Notable examples are _Asteroids_ (1979) and _Battlezone_ (1980).  In _Space Fury_ (1981) and _Star Wars_ (1983), these line segments were even multicolored.
- Graphics made of tiles and sprites were popularized by the arcade game _Galaxian_ (1979).
- Most arcade games before 1995 had a screen resolution amounting to 46,080 pixels (192 &times; 240 or 240 &times; 192) through 98,304 pixels (256 &times; 384 or 384 &times; 256).  The following were exceptions:
     - Certain games by Taito that combine two or three video screens into one (for example, _Darius_ [1987] and _The Ninja Warriors_ [1987]).
     - The Midway MCR family of arcade machines (1980 to about 1986) had a screen resolution of 480 &times; 480, 512 &times; 448, or 512 &times; 480, but backgrounds were drawn at half the resolution of sprites.  Examples include _Tapper_ (1982) and _Wacko_ (1983).
- If an arcade game employed 2-D visuals with tiles and sprites, each tile and sprite tended to use no more than 16 colors, and semitransparency was not used.
- There have been so-called cinematic arcade video games, such as _Wild Gunman_ (1974), _Astron Belt_ (1982), and _Dragon's Lair_ (1983).

<a id=Screen_image_effects_filters></a>

#### Screen image effects (filters)

Outside the scope of this challenge are effects that&mdash;

- modify the game screen image to emulate how it would look on CRT displays and other analog displays[^78],
- [**scale**](https://www.pcgamingwiki.com/wiki/Glossary:Scaling) the game screen to fit the height or width of the player's display,[^79] or
- simulate the interlaced video display of certain TV screens, especially NTSC- and PAL-compatible ones.

This specification assumes those effects are not in place.  A game is allowed to have those effects, but applying them by default is not within the spirit of this specification (with the exception of magnifying the game screen image using point filtering).

<a id=Sounds></a>

#### Sounds

- Besides the limitation on music, this specification has no further limitations on sounds.
- Early game consoles supported sound only through one or more _programmable sound generators_, such as square and triangle wave generators, as opposed to digitized sounds[^80].  Games that choose to constrain file size may wish to implement software versions of programmable sound generators for at least some of their sounds.
- When digitized sounds are supported in classic games, they typically have a sample rate of 8000, 11,025, 22,050, or 44,100 hertz, are either mono or stereo, and take 8 or 16 bits per sample.[^81]

<a id=Memory></a>

#### Memory

- This specification does not impose a limit on graphical memory use (akin to the video memory, or VRAM, of a video card).  Such a limit is optional.  One suggested example, given in kibibytes, is the game screen image's width divided by its height divided by 24, which is slightly less than 13.2 million bytes for 640-by-480. (A kibibyte is 1024 bytes.) Imposing a limit on graphical memory use does not limit the size or number of textures, 3-D models, images, or other resource files a game can have.[^82]
- According to "[**Typical PCs Each Year**](https://www.dosdays.co.uk/topics/typical_pc_per_year.php)", the following ranges of system memory were typical for PCs sold in the specified years:[^83]
    - 1994: 4MB to 8 MB, with more expensive PCs having 16 MB.[^84]
    - 1997: 8MB to 32MB.[^85]
    - 1998: 32MB to 128MB.[^86]

<a id=Miscellaneous></a>

#### Miscellaneous

- Support for high-dynamic-range or wide-color-gamut content is beyond the scope of this challenge.

<a id=Seeking_Comments></a>

### Seeking Comments

As with the rest of this open-source article, [**comments on this specification**](https://www.reddit.com/r/retrogamedev/comments/1rl36fo/) are welcome.  But most useful would be comments that improve or refine the specification to fit the graphical abilities of pre-2000 video games.

Examples are comments that give _measurements_ (or references to other works that make such measurements) on the graphical performance actually achieved, in normal gameplay, by video games within the [**scope of the specification**](#Classic_Graphics_in_Scope).  (It bears repeating: _measurements_, not inferences or guesses from screenshots or videos.)

This includes statements like the following, with references or measurements:

- "Game X shows up to Y polygons per frame at screen resolution W \[and Z frames per second\]".
    - Statements like this that relate to polygons or triangles per frame are hard to find and often anecdotal, and they cannot always be inferred from screenshots or videos of gameplay.  For example:<br>(1) "A typical scene in a current [PC] application has 2000 to 2500 triangles per frame" (Fosner 1999)[^87].<br>(2) According to the help for the 3DMark2000 benchmark, that benchmark comes with two game scenes that average up to 9,400 polygons in low detail and up to 55,000 in high detail.<br>(3) The game engine for _SpecOps: Rangers Lead the Way_ (1998) targeted 10,000 triangles per frame [^88].  So did _Quake III Arena_ (1999) (John Carmack .plan, Sep. 2, 1999).
- "Scenes in game X have Y triangles on average".
- "Game X shows no more than [16 or 256] simultaneous colors".
- "Game X's scenes feature texture mapping of most polygons".
- "Game X uses Y bytes of system memory while running on Windows 98".[^89]
- "Game X shows up to Y sprites at a time [at screen resolution Z]" (for 2-D games such as those built using the tool Director, then by Macromedia).

(Those statements will also help me define constraints for video games up to an earlier year than 1999.)

Statements like the following are also useful, with references:

- "In year X [1999 or earlier], Y% of PC users used screen resolution Z".
- In year X, a given 3-D graphics capability became typical in 3-D video games.
- In year X, a given 2-D graphics capability became typical in 2-D video games.
- "In year X [1999 or earlier], Y% of home computers in use were equipped with Z million bytes of memory".
- "In year X, Y% of home PCs were equipped with 3-D video cards".
- A market-share-weighted average of system memory requirements of video games in year X.
- On a market-share-weighted basis, X% of video games in year Y&mdash;
    - ran on [16 or 256]-color display modes, or
    - had real-time 3-D rendering, or
    - were played on arcade machines, or
    - were played on PCs, or
    - were played on game console Z.

By contrast, statements like the following are not very useful, since they often don't relate to the actual performance of specific video games:

- "Game console/video card X can process up to Y [**triangles per second**](https://developer.arm.com/community/arm-community-blogs/b/mobile-graphics-and-gaming-blog/posts/triangles-per-second-performance-metric-or-chocolate-teapot)".
- "Game console/video card X can render up to Y polygons per frame".
- "Game console/video card X can render up to Y pixels per second".
- "Game X renders Y triangles per second", without stating the frame rate or the screen resolution.
- "Game X issues Y draw calls per frame", since a single draw call can draw one triangle or tens of thousands.
- "Character models in game X average Y triangles".

The following are examples of the kind of statements desired:

- _Actua Soccer_ (_VR Soccer '96_) (1995) [**averaged 776 triangles per frame**](http://www-graphics.stanford.edu/~bjohanso/asoccer_stats/) at 640 &times; 480 resolution.
- _Terminal Velocity_ (1995) [**averaged 498 triangles per frame**](http://www-graphics.stanford.edu/~bjohanso/tv_stats/) at 640 &times; 480 resolution.
- A benchmark of _Quake III Arena_ averaged about 3,250 and topped out at about 6,970 triangles per frame after back-face culling, at screen resolution 640 &times; 480 (Antochi et al. 2003)[^90], (Antochi et al. 2004)[^91].
- The game _Star Wars Racer_ (1999) [**targeted a limit of 3000 polygons per frame**](https://x.com/jonk1969/status/1636183310203498496) as well as texture sizes that appeared to respect the Nintendo 64's 4096-byte texture cache.

<a id=System_Requirements_and_Specific_Video_Games></a>

### System Requirements and Specific Video Games

Currently, information on system requirements is hard to find and scattered across many documents.  To perform a comparative analysis of video games within the [**scope of the specification**](#Classic_Graphics_in_Scope) (including games from 1996 through 1999), a one-stop listing of system requirements for such games is sought.  For each such game, this should include information on the minimum or recommended **screen resolution, system memory, video card, video memory, and number of simultaneous colors**. (By contrast, information on storage space, sound, and input support is of lesser interest.)  The listing should also include _measurements_ on the **number of triangles per frame, sprites per frame, 2-D graphics features[^93], and 3-D graphics features**[^94], where applicable.

Among other in-scope video games, the following 3-D video games are prioritized; for these, statements like "Game X shows up to Y polygons per frame at screen resolution W \[and Z frames per second\]", backed by measurements and not just guesses, are sought.

- The following video games for Windows:[^95]
    - 1997: _Actua Soccer 2_, _LEGO Island_, _Quake_ (GLQuake).
    - 1998: _Falcon 4.0_, _The Elder Scrolls Adventures: Redguard_, _Adrenix_, _Carmageddon II: Carpocalypse Now_, _CyberStorm 2_, _Enemy Infestation_, _Glover_, _Jane's F-15_.
    - 1999: _Quake III Arena_, _Omikron_, _Nocturne_, _Biosys_, _MechCommander Gold_. Of these, _Quake III Arena_ [**required DirectX 7 and at least 64 million bytes of memory**](https://www.dosdays.co.uk/topics/early_3d_games.php).
- The following video games for Mac OS: _Nanosaur_, _Bugdom_ (1999).
- The following games are suspected to show more than 20,000 triangles per frame, a performance level beyond this specification's scope:
    - _The Lost World: Jurassic Park_ (1997) for Sega Model 3.
    - _Emergency Call Ambulance_ and _L.A. Machine Guns_ for Sega Model 3.
    - _Brave Firefighters_ (1999), an arcade game.
    - _Soul Calibur_ (1999) and _Dead or Alive 2_ for Dreamcast.[^96]

Also prioritized are the following PC games before 2000, which, according to PCGamingWiki, required screen resolutions larger than 640 &times; 480, and most of them are 2-D games: _Timon & Pumbaa's Jungle Games_ (1995); _Tequila & Boom Boom_ (1995); _Romance of the Three Kingdoms IV: Wall of Fire_ (1995/1996);  _Links LS: 1998 Edition_ (1997); _Emergency: Fighters for Life_ (1998); _Championship Manager: Season 99/00_ (1999); _Heroes of Might and Magic III_ (1999); _Alien Nations_ (1999); _Pizza Syndicate_/_Fast Food Tycoon_ (1999); _Age of Empires II: The Age of Kings_ (1999).

<a id=Further_Reading></a>

### Further Reading

- Abrash, M., [**_Michael Abrash's Graphics Programming Black Book: Special Edition_**](https://github.com/jagregory/abrash-black-book), 1997.
- (Akenine-)Möller, T., Haines, E., _Real-Time Rendering_ (first edition), 1999.
- Amanatides, John, and Andrew Woo. "A fast voxel traversal algorithm for ray tracing." Eurographics. Vol. 87. No. 3. 1987. [**http://www.cse.yorku.ca/~amana/research/grid.pdf**](http://www.cse.yorku.ca/~amana/research/grid.pdf)
- Apple Computer Inc., _3D Graphics Programming With QuickDraw 3D 1.5.4_, 1997.
- Apple Computer Inc., "[**Building a 3D application that calls RAVE**](https://developer.apple.com/library/archive/technotes/tn/tn1125.html)", Technical Note TN1125, May 4, 1998.
- Anderson, G (ed.), _More Tricks of the Game Programming Gurus_, Sams, 1995. ISBN 0-672-30697-2.
- CSA T500-1983/ANSI X3.110-1983/FIPS PUB 121, "Videotex/Teletext Presentation Level Protocol Syntax", also known as the North American Presentation-Level-Protocol Syntax.  For an overview of this syntax, see the series of articles titled "NAPLPS: A New Standard for Text and Graphics" in _BYTE_, February 1983, March 1983, April 1983, and May 1983.
- Gery, R., "Bitmaps with Transparency", Microsoft Developer Network, Jun. 1, 1992.
- Houston, B., "Rendering Real-Time 3D Before GPUs", Jul. 17, 2026. [**https://ben3d.ca/blog/rendering-real-time-3d-before-gpus**](https://ben3d.ca/blog/rendering-real-time-3d-before-gpus)
- International Telecommunication Union, _Conventional Television Systems_, ITU-R BT.470-6, 1998.
- International Telecommunication Union, _International Interworking for Videotex Services_, ITU-T T.101, 1988.
- Lamothe, A., et al., _Tricks of the Game Programming Gurus_, Sams, 1994. ISBN 0-672-30846-0.
- Lamothe, A., _Black Art of 3D Game Programming_, Waite Group Press, 1995. ISBN 1-57169-004-2.
- Lamothe, A., _Tricks of the 3D Game Programming Gurus: Advanced 3D Graphics and Rasterization_, Sams, 2003. ISBN 0-672-31835-0. Published after 1999, but most of the 3-D capabilities discussed there are within the spirit of this specification.
- Lamothe, A., _Tricks of the Windows Game Programming Gurus_, Sams, 1999. ISBN 0-672-31361-8.
- J. McCornack et al., _Tricks of the Mac Game Programming Gurus_, Hayden Books, 1995. ISBN 1-56830-183-9.
- Microsoft Corp., "AVI Video Authoring Tips & Compression Options Dialog Box", Microsoft Knowledge Base article Q139826, 1995.
- PC hardware guidelines:
    - Multimedia PC Marketing Council, "Multimedia PC Level 1 and Level 2 Specifications" (May 1993), also in Microsoft Knowledge Base article Q106055 (1993).  The two specifications are called MPC Level 1 (from 1990) and MPC Level 2 (from 1993) in this document.
    - In _Dr. Dobbs' Journal_, Sep. 1995 ("Of Interest"), it was announced that the Multimedia PC Software Publishers Association released an MPC Level 3 specification.
    - Microsoft Corp., _Hardware Design Guide for Microsoft Windows 95_, Microsoft Press, 1994. ISBN 1-55615-642-1.  This book is called the PC 95 Guide in this document.
    - Microsoft Corp., _Hardware Design Guide Supplement for Microsoft Windows 95_, 1996.
    - Microsoft Corp., _PC 97 Hardware Design Guide_, Microsoft Press, 1997. ISBN 1-57231-381-1.
    - Intel & Microsoft, _PC 98 System Design Guide_, Microsoft Press, 1997. ISBN 1-57231-716-7.
    - Intel & Microsoft, _PC 99 System Design Guide_, Microsoft Press, 1998. ISBN 0-7356-0518-1.
    - Intel & Microsoft, _PC 2001 System Design Guide_, 2000.
- Roca, Jordi, et al., "[**Workload Characterization of 3D Games**](https://ieeexplore.ieee.org/abstract/document/4086130)", _2006 IEEE International Symposium on Workload Characterization_. IEEE, 2006.  Study on measuring certain features of 3-D games that are of interest in this specification, including triangles per frame.  See the [**`attila-sim` repository**](https://github.com/attila-gpu/attila-sim).
- Rodent, H., "Animation in Win32", Microsoft Developer Network, Feb. 1, 1994.
- Saettler, Matt, "Graphics Design and Optimization", Multimedia Technical Note (Microsoft), 1992.
- TeleGrafix Communications, Inc, "RIPscrip Graphics Protocol Specification", revision 1.54, July 19th, 1993.
- Thompson, N., _3D Graphics Programming for Windows 95_, Microsoft Press, 1996. ISBN 1-57231-345-5.
- Thompson, N., _Animation Techniques in Win32_, Microsoft Press, 1995. ISBN 1-55615-669-3.
- Woo, Mason, et al., _OpenGL Programming Guide: The Official Guide to Learning OpenGL, Version 1.1_, second edition, Addison Wesley Longman, 1997. ISBN 0-201-46138-2.

<a id=Building_a_Public_Domain_music_synthesis_library_and_instrument_banks></a>

## Building a Public-Domain music synthesis library and instrument banks

To improve support for MIDI (Musical Instrument Digital Interface) music playback in open-source and other applications, I challenge the community to write the following items, all of which must be released to the public domain or under the Unlicense.

- A cross-platform open-source library for _software_ synthesis (translation into digitized sound) of MIDI data stored in standard MIDI files (SMF, .mid), using instrument sound banks (synthesizer banks) in SoundFont 2 (.sf2), Downloadable Sounds (.dls), and in OPL2, OPL3, and other FM synthesis sound banks, and possibly also in Timidity++/UltraSound patch format (.cfg, .pat). (Similar to _Fluidsynth_, but in the public domain or under the Unlicense. Instrument sound banks are files that describe how to render MIDI instruments as sound.  In addition, the source code in the nonpublic-domain _foo\_midi_, _libADLMIDI_, _libOPNMIDI_, _OPL3BankEditor_, and _SpessaSynth_ may be useful here, but review their licenses first.)
    - The library should support popular loop-point conventions found in MIDI files.
    - The library should support seeking of MIDI files such that a pause and resume function can be offered by a media player.
- An instrument sound bank for wave-table synthesis of all instruments and percussive (drum) noises in the General MIDI System level 1 specification.
    - Instruments should correspond as closely as possible to those in that specification, but should be small in file size or be algorithmically generated.
    - Instruments can be generated using the public-domain single-cycle wave forms found in the AdventureKid Wave Form collection, found at: [**AKWF-FREE**](https://github.com/KristofferKarlAxelEkstrand/AKWF-FREE).
    - The samples for each instrument may, but need not, be generated by an algorithm, such as one that renders the instrument's tone in the frequency domain.  An example of this is found in [**`com.sun.media.sound.EmergencySoundbank`**](https://github.com/apple/openjdk/blob/xcodejdk14-release/src/java.desktop/share/classes/com/sun/media/sound/EmergencySoundbank.java), which however is licensed under the GNU General Public License version 2 rather than public domain.
    - The instrument sound bank should be in either SoundFont 2 (.sf2) or Downloadable Sounds (.dls) format. See next section on a challenge for writing a guide on sound bank development.
    - The volume of all instruments in the sound bank should be normalized; some instruments should not sound louder than others.
- An instrument sound bank for FM synthesis of all instruments and percussive noises in the General MIDI System level 1 specification. Instruments should correspond as closely as possible to those in that specification.

<a id=Other_Challenges_and_Projects></a>

## Other Challenges and Projects

Other challenges and projects I make to the computer community.

None of the following creations should be generated by artificial-intelligence tools or with their help.

<a id=Classic_desktop_wallpaper></a>

### Classic desktop wallpaper

See the "[**peteroupc/classic-wallpaper**](https://peteroupc.github.io/classic-wallpaper)" repository for a challenge on creating tileable desktop wallpapers with a limited selection of colors and limited dimensions in pixels &mdash; such wallpapers are getting ever harder to find because desktop backgrounds today tend to cover the full computer screen, to employ thousands of colors, and to be designed for high-definition displays (for example, 1920 &times; 1080 or larger).

<a id=Button_and_border_styles_for_classic_interfaces></a>

### Button and border styles for classic interfaces

See [**"Traditional User-Interface Graphics"**](https://peteroupc.github.io/classic-wallpaper/docs/uielements.html#Button_and_Border_Drawing_Challenge) for a challenge on writing computer code (released to the public domain or under the Unlicense) to draw button and border styles for classic graphical user interfaces.

<a id=Sound_bank_development_guide></a>

### Sound bank development guide

Write an open-source and detailed guide on using free-of-cost software to produce decent-quality instrument banks from the recordings of real musical instruments (rather than copying or converting other instrument banks or recording from commercial synthesizers).  See the section on [**building instrument banks, earlier**](#Building_a_Public_Domain_music_synthesis_library_and_instrument_banks). For this purpose, a sound bank in SoundFont 2 or Downloadable Sounds format that is of decent quality is about 4 million bytes in size.

<a id=Guide_for_creating_3_D_models_in_the_pre_2000_style></a>

### Guide for creating 3-D models in the pre-2000 style

Develop a guide for creating 3-D models for use in modern video games that follow the [**specification**](#Graphics_Challenge_for_Classic_Style_Games) given earlier on classic (pre-2000) 3-D graphics, in a similar vein to "[**Game-Ready 3D Models: Requirements, Creation, and Export**](https://threedium.io/3d-model/game-ready)" [^92].  Notably, no shader-based techniques should be required for any such models, and advice should apply to models for a game just as though the game were developed in 1999 (or an earlier year) rather than today, but the use of modern creation tools is allowed. (For example, instead of normal, roughness, or ambient-occlusion maps, late-1990s 3-D game models typically employed light maps and bump maps, and such models were generally much coarser than today's models.)

<a id=Book_form_tutorial_on_pre_2000_computer_graphics_programming></a>

### Book-form tutorial on pre-2000 computer graphics programming

Write a free and open-source tutorial on game graphics programming using the pre-2000 graphic style emphasized in the [**specification**](https://peteroupc.github.io/graphics.html#Graphics_Challenge_for_Classic_Style_Games) given earlier, with the following features:

1. The tutorial is book-length, printable, and programming-language neutral.
2. The tutorial should cover all 2-D and 3-D concepts needed to exploit the specification fully, such as the concepts of tiles, sprites, 2-D layers, textures, 3-D triangles, and features for 3-D graphics.
3. The tutorial explains math concepts to readers as necessary, without assuming prior knowledge of math higher than basic algebra.
4. The tutorial should include checks for understanding, guided practice, and independent practice exercises.  The tutorial may also include review (retrieval practice) of past concepts.
5. The tutorial does not require the use of hardware acceleration, OpenGL, or Direct3D in the practice exercises.  (See definition of "rendered in software" in the specification.)

The following are recommended:

- Graphics programming with a limited-color frame buffer (such as 16 colors or 256 colors) should be included.
- The guided and independent practice should lead to readers writing a feature-rich software renderer that implements the pre-2000 graphics specification without third-party software libraries.

Similar tutorials are [**_Computer Graphics from Scratch_**](https://gabrielgambetta.com/computer-graphics-from-scratch/) by Gabriel Gambetta and the [**tiny-renderer tutorial**](https://haqr.eu/tinyrenderer/) by Dmitry Sokolov, although they are not always geared toward the visuals in pre-2000 video games.  For example, Gambetta covers ray tracing (which is outside this specification's scope) but not sprites or other 2-D concepts.

> **Example:** A potential list of topics the tutorial can have:
>
> - The game screen; Line drawing; Polygon and triangle filling; Circles and ellipses; Flood filling; Text rendering using line drawing; Shape drawing review;
> - Colors and color palettes; Image copying; Image stretching; Sprites; Tile maps and layers; Sprite animation; Text rendering using sprites and tiles; Image and sprite review;
> - Palette animation; Pixel formats; 2-D affine transformations; 2-D review;
> - 3-D lines and triangles; 3-D transformations (including perspective correction); The "camera";
> - Per-column ray casting; Hidden surface removal; Triangle clipping; Z buffering;
> - Shading (flat and Gouraud) and texture mapping; Texture blending; Specular highlighting;
> - Fixed-point numbers; MIP mapping; Fog; Combining 2-D and 3-D; 3-D review.
>
> Examples of exercises for line drawing are an exercise for drawing polygons, and another for plotting Bézier curves.

<a id=Acknowledgments></a>

## Acknowledgments

I acknowledge the advice of the `gameenginedevs` and `programming` communities on Reddit.

<a id=License></a>

## License

Any copyright to this page is released to the Public Domain.  In case this is not possible, this page is also licensed under [**Creative Commons Zero**](https://creativecommons.org/publicdomain/zero/1.0/).

<a id=Notes></a>

## Notes

[^1]: The following are examples of a graphics library that follows the spirit, even if not the letter, of this specification: [**_Tilengine_**](https://github.com/megamarc/Tilengine), [**_kit_**](https://github.com/rxi/kit/), [**_DOS-like_**](https://github.com/mattiasgustavsson/dos-like), [**_raylib_'s `rlsw` software renderer**](https://github.com/raysan5/raylib), [**_quadplay✜_**](https://github.com/factory797/quadplay), [**_TIC-80_**](https://github.com/nesbox/TIC-80).  Michal Strehovský published an [**interesting technique to create small game applications**](https://migeel.sk/blog/2024/01/02/building-a-self-contained-game-in-csharp-under-2-kilobytes/), and so did [**Jani Peltonen**](https://www.codeslow.com/2019/12/tiny-windows-executable-in-rust.html).<br>I offer a [**template for Win32 applications**](https://gist.github.com/peteroupc/f1a5d8e45e27123b86b284271cfd802b) that supports 8- and 24-bit-per-pixel game images and paints finished game images using `StretchDIBits`.<br>By contrast, even though today's Unity and Unreal game engines can allow the making of games with "classic graphics", they are far from lightweight and their use is not within the spirit of this challenge.

[^2]: A computer has adequate performance for pre-2000 graphics if it achieves a score of&mdash;<br>(a) 3108 or more 3D marks on the 3DMark2000 benchmark (640 &times; 480) when run without hardware acceleration, or<br>(b) 195 or greater on the 3DMark2000 CPU speed test.<br>Both figures correspond to the running of two visually demanding 3-D demos, at three levels of detail each, at 60 frames per second (adjusted downward as needed if a demo's detail level averages more than 12,800 triangles per frame; see the section "Test Descriptions" in the 3DMark2000 help).

[^3]: One editor specialized for creating classic 3-D models is the open-source tool [**_Blockbench_**](https://www.blockbench.net/). For classic 3-D scenes, there is the open-source tool [**_Trenchbroom_**](https://trenchbroom.github.io/).

[^4]: There are many [**definitions of triangles**](https://developer.arm.com/community/arm-community-blogs/b/mobile-graphics-and-gaming-blog/posts/triangles-per-second-performance-metric-or-chocolate-teapot) per frame. One definition is the triangles processed each frame after their vertices are transformed but before they are clipped (corresponding to the `GL_PRIMITIVES_GENERATED` query in [**OpenGL 3.1**](https://registry.khronos.org/OpenGL/specs/gl/glspec31.pdf), section 2.16). Another definition (often called _visible triangles_) is the number of triangles under the first definition that are neither back-facing nor totally outside the view volume.  Clipping these visible triangles to the view volume (which can sometimes produce more triangles) leads to a third definition: the triangles inside the volume that result after this clipping.   A similar situation occurs with "primitives per frame" rather than "triangles per frame".  For purposes of this specification, an overestimate of primitives per frame (such as in the first definition) is better than an underestimate.  The maximum number of primitives per frame in this specification was determined based on a target rate of 60 frames per second.

[^5]: For example, see "Optimizing OpenGL drivers for Quake3" by John Carmack, referenced in .plan, April 30, 1999.  But primitives with two or more textures are a feature hardly seen before the late 1990s.  See that document as well as Abrash (1997), chapters 69-70.

[^6]: _Quake_ (1996) also employed _subdivision rasterization_ for drawing small and relatively distant triangles whose vertices are rounded to integers, an algorithm likewise in scope here (Abrash (1997), chapter 69).

[^7]: Antialiasing "[**didn’t appear in home console graphics architectures**](https://imagequalitymatters.blogspot.com/2011/01/retro-tech-analysis-virtua-racing-md-vs.html) until the debut of the \[Nintendo 64\] in late 1996". McCornack et al. (1995) considers antialiasing among the features "unlikely" to be needed in game programming.

[^8]: Perspective correction accounts for distance from the viewer: closer objects appear larger.  The lack of perspective correction (as in what is called _affine texture mapping_) contributed to the characteristic distortion and instability of 3-D graphics in many video games for the original PlayStation; so did the fact that triangles were drawn without smooth edges and with vertices placed at integer coordinates on the game screen.

[^9]: _Alpha blending_, also known as [**_alpha compositing_**](https://ciechanow.ski/alpha-compositing/), is the mixing of a color with an image's existing color, with possible translucency (semitransparency).  But alpha blending to an image that can store translucent pixels (so-called "destination alpha blending") was recommended, not required, in the _PC 97 Hardware Design Guide_, the _PC 98 System Design Guide_, and the _PC 99 System Design Guide_.  Moreover, alpha blending was “relatively new to PC games” at the time of _Quake_’s launch in 1996, according to Abrash (1997), and is practically not discussed at all in McCornack et al. (1995). Only images with opaque and/or transparent pixels tended to be supported in early-1990s video games.

[^10]: It is being considered whether to replace these 2-D limits with one of the following alternatives:<br><br>1. Instead of tiles, sprites, and layers, the game uses a _frame buffer_ (array of color samples, called pixels, in computer memory) with no more than 8 bits per pixel (no more than 256 simultaneous colors) and all visuals in the game must be rendered in software (see the specification's definition of "rendered in software").  Further efforts to define 2-D game programming are in [**a page on a lean graphics API**](https://peteroupc.github.io/graphicsapi.html).<br>2. The 2-D limits in the specification apply, but instead of replacing a 2-D layer, the 3-D layer is simply a special sprite that covers the game screen (the usual size limits for sprites don't apply) and can have transparent and translucent pixels.<br>3. Same as (2), but in addition, there are no tiles or 2-D layers (all the graphics are sprites).<br><br>The tile-based limits in this specification also suit games that support only text display, and thus have visuals that resemble the text modes (as opposed to graphics modes) found in PCs and computer terminals.

[^11]: The Neo Geo (1990) has only one 2-D layer; the rest of the visuals are sprites drawn below that layer.

[^12]: This drawing can be done in many ways: for example, by designating pixels with a given label, say, 0, as transparent (in a process also known as _chroma keying_), or designating pixels that are the same as the upper-left pixel as transparent \[Rodent 1994\], or preparing a two-color mask identifying the pixels to be drawn \[Gery 1992\].

[^13]: Standard MIDI files should be played back using a cross-platform open-source software synthesizer (see section "[**Building a Public-Domain music synthesis library and instrument banks**](#Building_a_Public_Domain_music_synthesis_library_and_instrument_banks)"), using either frequency-modulation (FM) or wave-table synthesis; most modern PCs no longer come with hardware synthesizers.  I note that it's possible to write an FM software synthesizer supporting every MIDI instrument in less than a million bytes of code.<br>Standard MIDI files organize MIDI commands into up to 16 _channels_, each occupied by at most one "instrument" at a time.  Under MPC Level 1, the first ten channels were intended for high-end synthesizers (where the tenth is percussion); the thirteenth through sixteenth, for low-end ones (sixteenth is percussion), and the nonpercussion channels were arranged in decreasing order of importance.  This convention was abandoned with the rise in support for the General MIDI System level 1 (see Microsoft Knowledge Base article Q141087, "DOCERR: MarkMIDI Utility Not Provided in Win32 SDK", 1995): now all 16 channels are supported (with only the tenth for percussion) and need not be arranged by importance.

[^14]: If the game screen image uses two colors only (such as black and white), the game could choose to allow it to have up to 800,000 total pixels.  For example, a 1024 &times; 768 display has 786,432 total pixels.  However, two-color graphical display modes larger than 307,200 total pixels are probably rare among consumers.  The modern game _Return of the Obra Dinn_ employs a two-color 800 &times; 450 display (378,000 total pixels) (but even so this display width and height were ["up from 640[ &times; ]360"](https://forums.tigsource.com/index.php?topic=40832.msg1363742#msg1363742)).<br><br>In the Godot engine, the game screen image's width and height correspond to the "Viewport Width" (`window/size/viewport_width`) and "Viewport Height" (`window/size/viewport_height`) project settings, along with `window/stretch/mode=viewport` and `window/stretch/scale_mode=integer`.  For the Unity engine, there is advice from 2019 relating to the visual style in [**"8-bit"**](https://blog.unity.com/technology/2d-pixel-perfect-how-to-set-up-your-unity-project-for-retro-8-bits-games) and [**"16-bit"**](https://blog.unity.com/technology/2d-pixel-perfect-how-to-set-up-your-unity-project-for-retro-16-bit-games) game consoles.  In Unreal Engine, the game screen image's width and height apparently correspond to `ResolutionSizeX` and `ResolutionSizeY`.  But a lighter-weight graphics engine than Unity, Unreal, or even Godot would better suit the spirit of this specification.

[^15]: The suggested width and height for tiles is 8 pixels by 8 pixels.

[^16]: Tile- and sprite-based graphics were in place largely because they saved memory.  Indeed, this system, present in the Nintendo DS and many earlier game consoles, was abandoned in the Nintendo 3DS in favor of a frame buffer (see the "Architecture of Consoles" series by Rodrigo Copetti).<br>Game consoles employing tile-based visuals tended to limit not only the number of sprites per frame, but also the number of sprites per row of the screen image, but a per-row limit is not adopted here.  As for the per-frame limit, the Famicom/Nintendo Entertainment System (1983), SEGA Master System/SEGA Mark III (1985), and PC Engine/TurboGrafx 16 (1987) had a limit of 64 sprites; the Game Boy (1989), 40; the SEGA Mega Drive/Genesis (1988), 80; the Super Famicom/Super Nintendo Entertainment System (1990), 128; and the relatively expensive Neo Geo (1990), 381.  Again, see the "Architecture of Consoles" series by Rodrigo Copetti.

[^17]: SEGA arcade machines from the 1980s could scale (stretch or shrink) sprites horizontally and vertically in hardware (for example, _Turbo_ \[1981\], _Hang-On_ \[1985\], _Out Run_ \[1986\]). In the Super Famicom/Super Nintendo Entertainment System (1990), sprites could not be scaled, but they could be flipped.

[^18]: The General MIDI System level 1 (also adopted by MPC Level 1) defines, among other things, a standardized assignment of musical instruments and percussive (drum) noises.

[^19]: Saettler (1992) contains a rich discussion of graphics used in computer games and other audiovisual computer applications up to 1992.  Not mentioned in that document are graphics resembling:<br> (1) Segmented liquid-crystal displays, of the kind found in Nintendo's Game & Watch and many Tiger Electronics handheld games.  These are simple to emulate, though: design a screen-size image that assigns each segment a unique color and, each frame, draw black where the segments that are "on" are, and draw white (or another background) elsewhere on the screen.<br>(2) Vacuum fluorescent displays, notable in user interfaces of some media player applications that resemble a "stereo rack system".

[^20]: Home computers include IBM PC compatibles, PC-88 and PC-98 families, ZX-Spectrum, Atari ST family, MSX family, Commodore 64, Amiga family, Commodore PET and VIC-20, BBC Micro, Amstrad CPC, Acorn Archimedes, Tandy TRS-80, Sharp X1 and X68000, FM Towns, Apple II, and computers running MS-DOS, Windows (up to Windows 98), Macintosh operating system (Mac OS) up to 9.x, NeXTSTEP, OS/2, or X Window System.  This category includes computers described as "Consumer PCs", "Mobile PCs", and "Entertainment PCs" in the _PC 99 System Design Guide_, chapter 1.

[^21]: The first arcade video game, _Computer Space_, launched in 1971.

[^22]: Videotex is an information exchange system involving video screens.  Some videotex protocols supported exchanging images and line drawings in addition to text, and it's these that are of particular interest.  See the videotex references in "Further Reading". However, distribution of video games over videotex seems to be rare; an early example is _Dire Straits_ (1982).

[^23]: Versions 1.2 and 1.2.1 of OpenGL came out in March 1998 and April 1999, respectively.  Versions 1.3 and later of OpenGL came after 2000.

[^24]: OpenGL ES Shading Language and OpenGL ES 2.0, which came out in May 2009 and November 2010, respectively, enabled programmable "shaders", which are beyond this specification's scope.

[^25]: An example is _Loom_ (1990).

[^26]: This was recommended for Macintosh games in McCornack et al. (1995), notably because 8-bit-per-pixel images transfer faster and save memory over images with more bits per pixel; see also chapter 70 of Abrash (1997) (dealing with the porting of an 8-bit-per-pixel game to a 16-bit-per-pixel video card).  [**_Total Annihilation_**](https://mavorsrants.blogspot.com/2012/04/total-annihilation-graphics-engine.html) (1997) is an example of a game that limits itself to 256 colors.

[^27]: The FAT file system follows complex rules; that is why these constraints call for a single ZIP file or Win32 program file.  However, for games with multiple files, the following guidelines are helpful to simplify matters: (1) There are no more than 110 or 56 files (for high density or normal/double density, respectively), and there are no empty files.  (2) When calculating total file size, round the size of files up to the nearest multiple of 512 bytes. (3) Each file's name should consist of one to eight name characters, followed by a period ("."), followed by one to three name characters.  The name characters are basic uppercase letters (A to Z), basic digits (0 to 9), the hyphen ("-"), and the underscore ("_"). (4) Although the FAT file system supports subdirectories, there should be none under these guidelines.

[^28]: See an earlier footnote on the FAT file system.

[^29]: Popular file size limit of so-called "64K intros".

[^30]: A CD-ROM's format differs from the FAT file system.  In this case, the same guidelines as for FAT can be used, except: (1) There can be subdirectories, whose names follow the same rules as for files. (2) There can be more than 110 files. (3) When calculating total file size, round the size of files up to the nearest multiple of 32,768 bytes, and treat subdirectory entries as having 32,768 bytes. (4) Subdirectories should not be nested more than seven levels deep.

[^31]: MS-DOS applications are normally limited to 640 kibibytes or less of _conventional memory_, along with whatever memory is carried by the video card.  (PCs running on the very early Intel 8086 and 8088 processors can map out no more than 640 kibibytes of system memory.) 262,144 bytes is the usual minimum of graphics memory for VGA video cards.

[^32]: It wasn't until the Pentium processor's advent that floating-point arithmetic was embraced in 3-D game programming: for example, see chapter 63 of Abrash (1997).

[^33]: The use of 64-bit floating-point numbers (IEEE 754 binary64, or the commonly implemented meaning of the C language's `double` type) is perhaps unusual in graphics programming before 2000.

[^34]: This is the performance level targeted for the MS-DOS version of the "[**CyberVGA**](https://expfunction.itch.io/cybervga)" engine by Burak Yazar.

[^35]: Moreover, PC games before 2000 that required screen resolutions larger than 640 &times; 480 are rare (see "System Requirements and Specific Video Games").

[^36]: In addition to the screen resolutions shown here, there are modern games that employ low screen image sizes with the same 16:9 aspect ratio as high-definition displays.  These include 640 &times; 360 (_Blasphemous_ [2019]); 400 &times; 225 (_Unsighted_); 480 &times; 270 (_Enter the Gungeon_); 320 &times; 180 (_Celeste_).<br>Information about game consoles' screen resolution can be found in Rodrigo Copetti's "Architecture of Consoles" series.

[^37]: VGA mode 12h (16 colors); VGA mode 11h (2 colors).

[^38]: Nintendo 3DS lower screen; larger VGA "mode X" (256 colors); most common Nintendo 64 resolution; SEGA Mega Drive PAL.

[^39]: Commodore 64; NEC PC-8001; VGA mode 13h (256 colors), especially seen in MS-DOS games; Color/Graphics Monitor Adapter (CGA) 4-color mode; Atari ST 16-color mode; [**Amiga NTSC**](https://blog.johnnovak.net/2022/04/15/achieving-period-correct-graphics-in-personal-computer-emulators-part-1-the-amiga).

[^40]: One commonly supported "super-VGA" mode, especially in mid-1990s gaming, and which was also recommended by the _PC 98 System Design Guide_ (chapter 14, item 20).

[^41]: One low resolution recommended by the _PC 98 System Design Guide_ (chapter 14, item 20).

[^42]: Nintendo DS; NEC PC-6001; SEGA Master System/SEGA Mark III; MSX; Colecovision.

[^43]: Rarely used VGA display mode.

[^44]: SEGA Mega Drive/SEGA Genesis NTSC; Neo Geo NTSC; effective resolution for Sega Saturn on NTSC-compatible TVs.  See also the note that follows.

[^45]: Super Famicom/Super Nintendo Entertainment System NTSC; minimum resolution of PC Engine/TurboGrafx 16.  According to Copetti's "Architecture of Consoles" series, the vertical resolution is 224 rather than 240 because the upper and lower portions of the image were hidden behind the bezel of some NTSC-compatible TVs.  As a result this is also the effective Famicom/Nintendo Entertainment System resolution for NTSC-compatible TVs.

[^46]: Famicom/Nintendo Entertainment System (but see a previous note for NTSC-compatible TVs); Super Nintendo Entertainment System PAL.

[^47]: Game Boy Advance.

[^48]: Game Boy, Game Boy Color, SEGA Game Gear.

[^49]: Aspect ratio found above all in PAL-compatible displays.

[^50]: Amiga PAL (same pixel spacing horizontally as vertically); Neo Geo PAL.

[^51]: Hercules Graphics Card two-color.

[^52]: Color/Graphics Adapter (CGA) two-color; NEC PC-8801 8-color mode; Atari ST 4-color mode.

[^53]: 12-inch classic Macintosh.

[^54]: 16 colors.  See: IBM Corp., _IBM Enhanced Graphics Adapter_, Aug. 2, 1984.

[^55]: NEC PC-9801 8-color mode; Atari ST two-color.

[^56]: Apple II.

[^57]: PlayStation Portable.

[^58]: MSX 2.

[^59]: Effective resolution of Nintendo 3DS upper screen without parallax effect.

[^60]: Virtual Boy.

[^61]: One "Tandy graphics adapter" mode.

[^62]: Minimum resolution for "handheld PCs" (_Windows CE Programmer's Guide_, MSDN Library, June 1998).

[^63]: S. Pruitt, "Frequently Asked Questions About HTML Coding for Internet Explorer 3.0", version of Nov. 14, 1996.

[^64]: Fabien Sanglard, [**_Game Engine Black Book: Doom_**](https://fabiensanglard.net/gebb/).

[^65]: "NTSC" stands for the National Television Standards Committee of the Electronics Industries Association.  "NTSC" often refers to the video display protocol known as RS-1070A. "PAL" stands for phase alternation line or phase alternating line.   For information on NTSC- and PAL-compatible video, see _Conventional Television Systems_ (listed in the "Further Reading" section of this article).

[^66]: Until the early 1990s, the number of color samples (pixels) an application can transfer per second was usually small, limiting the supported size and frame rate for arbitrary video content.  Indeed, for example, MPC Level 1 recommended that video cards be able to transfer up to 8-bit-per-sample graphics at a rate of 140,000 samples per second or faster given only 40 percent of CPU bandwidth.  MPC Level 2 upped this recommendation to 1.2 million samples per second (sufficient for 320 &times; 240 video at 15 frames per second, as recommended in "AVI Video Authoring Tips"; see also the PC 95 Guide, chapter 3; see "Further Reading" in this document).  Both recommendations are far from the 6.144 million samples per second needed to display 640 &times; 480 video smoothly at 20 frames per second.

[^67]: Most of the VGA standard's display modes, including the 320 &times; 200 mode, ran at 70 hertz, but the 320 &times; 240 and 640 &times; 480 modes ran at 60 hertz instead.  However, even video games with VGA video tended not to target 70 frames per second.

[^68]: The _PC 99 System Design Guide_, sections 14.27 to 14.34, has largely the same guidelines as the _PC 98 System Design Guide_, chapter 14, items 24 to 30.  The _PC 97 Hardware Design Guide_, chapter 15, items 24-28 and 30-31, have weaker guidelines.  In the _PC 2001 System Design Guides_, the guidelines for 3-D hardware are in chapter 8, GRPH&ndash;0185 through GRPH&ndash;0189.

[^69]: Jonti Davies, "The Making of Resident Evil", in _Retro Gamer Collection_ volume 4 (2010).

[^70]: Examples include Amanatides and Woo (1987), chapter 16 of Lamothe (1995), chapter 7 of Anderson (1995), and the [**voxel space**](https://github.com/s-macke/VoxelSpace) algorithm for terrain rendering in U.S. Patent 6020893A, now expired, and used in _Comanche: Maximum Overkill_ (1992). Voxel models can also be found in certain games made with Ken Silverman's Build engine, such as _Blood_ (1997).

[^71]: John Carmack of _Quake_ fame was not aware of applications that used stencil buffers as of Sep 8, 1998 (.plan).

[^72]: So is environment mapping, but this feature is simply the generating of texture coordinates in software for a suitably crafted texture image.  See Woo et al. (1997), chap. 9, section "Environment Mapping".

[^73]: No note text yet.

[^74]: Fabien Sanglard, [**_Game Engine Black Book: Wolfenstein 3D_**](https://fabiensanglard.net/gebb/); Lampton, C., _Gardens of Imagination: Programming 3D Maze Games in C/C++_, Waite Group Press, 1994, ISBN  1-878739-59-X.

[^75]: By contrast, 3-D video cards have been offered for professional-use computers since the mid-1980s; the first such cards for PCs that supported real-time display were [**introduced in 1988**](https://retro.swarm.cz/sgi-irisvision-add-in-3d-accelerator-for-pc-1990/).

[^76]: Nadeau, D.R., "Optimizing the Performance of VRML Worlds", _Dr. Dobbs' Journal_, July 1996.

[^77]: _Edge_, April 1994, p. 16-17.

[^78]: CRT displays, or cathode-ray-tube displays, were the typical kind of computer monitors and TVs in the 1980s and 1990s.  This category includes effects that simulate the physical process of showing digital images on such displays, starting with the digital-to-analog conversion, and it also includes effects that modify the game screen's colors to resemble those of a particular CRT display (for example, a monochrome or desaturated TV screen).

[^79]: Effects to scale the game screen include so-called "pixel-art scaling algorithms" such as `HQX` and `2xSaI`, as well as bilinear, Lanczos, or point filtering.<br>Effects to scale the game screen do not include the decoding of small movies to fit the _game screen_, as opposed to the player's display.  It was common for 1990s games to have movies smaller than the game screen and to scale those movies to fit the game screen "on the fly", in the process of displaying them.  For example, such a game could decode movies of size 160x100 per frame to fit a game screen of 320 &times; 200. (See, for instance, Nigel Thompson, "[**Stretching 256-Color Images Using Interpolation**](https://learn.microsoft.com/en-us/previous-versions/ms969922(v=msdn.10))", Microsoft Developer Network, March 7, 1995.)

[^80]: Sound today is most commonly digitized by pulse-code modulation (PCM), and PCM-digitized sound is often stored in computer files ending in ".WAV".

[^81]: The MPC Level 1 specification required support in "multimedia PCs" for playback of at least 8-bit-per-sample mono digitized sound at 11,025 and 22,050 hertz.  MPC Level 2 required support in "multimedia PCs" for playing back at least 16-bit-per-sample stereo digitized sound at 44,100 hertz.  The _PC 99 System Design Guide_, with addendum, required support in PCs' built-in or external audio hardware for at least 16-bit-per-sample stereo digitized sound at 44,100 and 48,000 hertz.

[^82]: PC games released in 1999 tended to require 32 million bytes of system memory.  Meanwhile, _Quake_ (1996) required 8 million and recommended 16 million bytes of system memory.

[^83]: "MB" is ambiguous here; it often means either one million bytes or 1024 times 1024 bytes.

[^84]: "Typical PCs in 1994", [**https://www.dosdays.co.uk/topics/1994.php**](https://www.dosdays.co.uk/topics/1994.php).

[^85]: "Typical PCs in 1997", [**https://www.dosdays.co.uk/topics/1997.php**](https://www.dosdays.co.uk/topics/1997.php).

[^86]: "Typical PCs in 1998", [**https://www.dosdays.co.uk/topics/1998.php**](https://www.dosdays.co.uk/topics/1998.php).

[^87]: R. Fosner, "DirectX 6.0 Goes Ballistic With Multiple New Features And Much Faster Code", _Microsoft Systems Journal_ January 1999.

[^88]: [**"Postmortem: Zombie's _SpecOps: Rangers Lead the Way_"**](https://www.gamedeveloper.com/design/postmortem-zombie-s-i-specops-rangers-lead-the-way-i-), Jan. 31, 2000.

[^89]: The system requirements of games for home computers (including system memory and video memory requirements) offer approximations to statements like this, but they are not perfect.  Indeed, a game might use less memory than the operating system's minimum requirements, such as Windows 98's system memory requirement of 16 million bytes.

[^90]: Antochi, Iosif, et al. "3D Graphics Benchmarks for Low-Power Architectures." 14th Annual Workshop on Circuits, Systems and Signal Processing. 2003.

[^91]: Antochi, Iosif, et al., "GraalBench: a 3D graphics benchmark suite for mobile phones", _ACM SIGPLAN Notices_ 39(7), 2004.

[^92]: The "Game-Ready 3D Models" guide was designed for high-system-resource games from 2024 or so, but appears to have been generated by artificial-intelligence tools, which are not allowed for this project.

[^93]: These features include 2-D rotations of sprites; filling ellipses with a single color; flood filling; antialiasing of lines and shapes; translucent alpha blending; and translucent sprites.

[^94]: These features include Gouraud shading; bump mapping; edge antialiasing; alpha blending; texture mapping of most polygons in a scene; and MIP mapping.

[^95]: _MDK2_, _Soldier of Fortune_, and _Giants: Citizen Kabuto_ are PC games released in 2000 and so are outside this specification's scope.

[^96]: _Test Drive Le Mans_ for Dreamcast came out in 2000 and is thus outside this specification's scope.
