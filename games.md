# Graphics Performance of Classic Video Games

This is a listing of information on system requirements and performance of classic video games within the scope of my [**specification on classic 2-D and 3-D graphics**](https://peteroupc.github.io/graphics.html#Graphics_Challenge_for_Classic_Style_Games).  In general, these games are pre-2000 video games or pre-2007 games for handhelds.  For the precise scope, see the section "[**Classic Graphics in Scope**](https://peteroupc.github.io/graphics.html#Classic_Graphics_in_Scope)" on that page.

The purpose of this page is to inform the resource limits given in the specification.

<a id=PC_Games_MS_DOS_and_Windows></a>

## PC Games (MS-DOS and Windows)

| Title | Year | Processor Speed | System Memory | Swap File | Video Card | Video Memory | Resolution | Colors | Graphics Features | Measurements |
 ---- | -- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| _Deadly Tide_ for Windows, trial[^1] | n.s. |75 MHz |  8 MB (16 MB recommended) | n.s. | PCI "super VGA" | 1 MB | n.s. | 256 colors | n.s. | Not measured |
| _Age of Empires_[^2] | n.s. |90 MHz |  16 MB (24 MB for NT or 8-player games) | 50 MB | Local-bus "super VGA" | 1 MB | n.s. | n.s. | n.s. | Not measured |
| _The Magic School Bus Lands on Mars_[^3] | n.s. | 133 MHz | 16 MB (32 MB for NT or Windows 2000) |  50 MB | Local-bus "super VGA" | n. s. | 640 &times; 480 | 256 colors | n.s. | Not measured |
| _Microsoft Soccer_[^4] | n.s. | 66 MHz (75 MHz recommended) |8 MB (12 MB recommended) |  n.s. | "Super VGA" | 1 MB  (2 MB recommended) | n.s.  | 256 colors | n.s. |Not measured |
| n.s. | n.s. |n.s. |  n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | Not measured |
| n.s. | n.s. |n.s. |  n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | Not measured |

In the preceding table:

- The columns from "Processor Speed" to "Colors" show the minimum system requirements given in the game's documentation unless specified otherwise.
- The column "Graphics features" gives information on known 2-D and 3-D graphics features employed by the game.
    - 2-D features include 2-D rotations of sprites; filling ellipses with a single color; flood filling; antialiasing of lines and shapes; translucent alpha blending; and translucent sprites.  For others, see the [**2-D graphics section**](https://peteroupc.github.io/graphicsapi.html#2_D_Graphics) in the page on lean programming interfaces.
    - 3-D features include Z buffering, flat shading, Gouraud shading, specular highlighting, fog, texture mapping of most polygons in a scene, multi-texture blending (including light maps), MIP mapping, and edge smoothing.
- The column "Measurements" gives measurements, where available, of the number of polygons or sprites per frame, the average frame rate, and memory usage achieved through normal game play.
- The abbreviation _n.s._ means 'not specified'.
- The abbreviation _obs._ means 'observed'.
- The abbreviation _inf._ means 'inferred'.
- "MB", "megs", "KB", and a number followed by "K" have no precise definition.  In many cases, when "MB" or "megs" appears in system requirements, then mebibytes or MiB (2<sup>20</sup> bytes) is assumed, and the "K" or "KB" is assumed to mean kibibytes or KiB (1024 bytes).
- "Super VGA" or "SVGA" is likewise imprecise; it often means a higher screen resolution than 640 &times; 480, but it also often means a class of video cards that have some feature beyond what the IBM Video Graphics Array (VGA) offers, such as a 640-by-480 display mode with 256 or more simultaneous colors, and are compatible with VGA software.
- For Windows programs, _VGA_ is inferred to mean a screen resolution of 640 &times; 480 and 16 simultaneous colors.  For MS-DOS programs, _VGA_ often means a screen resolution of 320 &times; 200 and 256 simultaneous colors, but not always.
- _NT_ means Windows NT 4.0 unless specified otherwise.

<a id=Video_Games_for_Other_Platforms></a>

## Video Games for Other Platforms

| Title | Year | Platform | Measurements |
 ---- | -- | --- | --- |
| n.s. | n.s. | n.s. | Not measured |
| n.s. | n.s. | n.s. | Not measured |
| n.s. | n.s. | n.s. | Not measured |
| n.s. | n.s. | n.s. | Not measured |

# Notes

[^1]: Source: Microsoft Knowledge Base article Q153267, "Deadly Tide Trial Version: Minimum Requirements for Windows".

[^2]: Source: Microsoft Knowledge Base article Q174850, "Age of Empires: Minimum System Requirements".

[^3]: Source: Microsoft Knowledge Base article Q269762, "MSB Mars: Minimum System Requirements for Windows".

[^4]: Source: Microsoft Knowledge Base article Q157374, "Soccer: System Requirements".
