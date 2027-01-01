# Graphics Performance of Classic Video Games

This is a listing of information on system requirements and performance of classic video games within the scope of my [**specification on classic 2-D and 3-D graphics**](https://peteroupc.github.io/graphics.html#Graphics_Challenge_for_Classic_Style_Games).  In general, these games are pre-2000 video games or pre-2007 games for handhelds.  For the precise scope, see the section "[**Classic Graphics in Scope**](https://peteroupc.github.io/graphics.html#Classic_Graphics_in_Scope)" on that page.  (The specification is intended to "encourage the making" of "modern video games that simulate pre-2000 graphics and run with very low resource requirements", as well as tools to develop such modern games.)

The purpose of this page is to inform the resource limits given in the specification, by performing a comparative analysis of in-scope video games. Another reason for this listing is that, currently, information on the system requirements of in-scope video games is hard to find and scattered across many documents.  A third reason is to inspire modern video games that seek to follow certain limits of classic video games (for example, such a game may limit its memory use to 4 MiB of system memory plus enough memory to store two 640-by-480 frame buffers with one byte per pixel).

This page is not intended to list unsupported configurations in which a game may run, especially configurations enabled only through an unofficial patch.

<a id=PC_Games_MS_DOS_and_Windows></a>

## PC Games (MS-DOS and Windows)

The following are in-scope games for MS-DOS and Windows. It is requested to help fill in the "Measurements" and "Graphics Features" columns, described after the table.[^1]

| Title | Year | Processor Speed | System Memory | Swap File | Video Card | Video Memory | Resolution | Colors | Graphics Features | Measurements |
 ---- | -- | --- | --- | --- | --- | --- | --- | --- | ---- | ----- |
| _Deadly Tide_ (Windows\)[^2] | n.s. | 75 MHz |  8 MiB (16 MiB rec.) | n.s. | "Super VGA" | 1 MiB | n.s. | 256 colors | n.s. | Not measured |
| _Age of Empires_[^3] | 1997 |90 MHz |  16 MiB (24 MiB for NT or 8-player games) | 50 MiB | Local-bus "super VGA" | 1 MiB | n.s. | n.s. | n.s. | Not measured |
| _Motocross Madness_[^4] | 1998 | 133 MHz (166 MHz with 2-MiB video card) | 16 MB | 50 MiB | DirectX 5.0-compatible 3-D accelerator | 2 MiB (4 MiB with 133-MHz processor) | n.s. | n.s. | n.s. | Not measured |
| _Asheron's Call_[^5] | n.s. | 166 MHz | 32 MiB | 100 MiB rec. | "Super VGA" | 1 MiB |  800 &times; 600 | 16-bit color | n.s. | Not measured |
| _Microsoft Soccer_[^6] \(Windows 95) | n.s. | 66 MHz (75 MHz rec.) |8 MiB (12 MiB rec.) |  n.s. | "Super VGA" | 1 MiB  (2 MiB rec.) | n.s.  | 256 colors | n.s. | Not measured |
| _Outpost 2_[^7] | 1997 | 60 MHz | 16 MiB | n.s. | Local bus | 1 MiB | 640 &times; 480 | 16-bit color | n.s. | Not measured |
| _Actua Soccer_ (_VR Soccer '96_) | 1995 |n.s. |  n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | Triangles per frame: average 776[^8] |
| _Terminal Velocity_ (MS-DOS)| 1995 |n.s. |  n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | Triangles per frame: average 498[^9] |
| _Descent II_[^7] \(Windows 95) | 1996 | 50 MHz (Pentium[^10] rec., especially for resolutions above 320 &times; 400) |  8 MiB (16 MiB rec.) | n.s. | n.s. | n.s. | [^11] | n.s. | n.s. | Not measured |
| _The Settlers_ (_Serf City: Life Is Feudal_) | n.s. |n.s. |  n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | Not measured |
| _The Settlers II_ (_Serf City 2: Resistance Is Feudal_) | n.s. |n.s. |  n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | Not measured |
| _Actua Soccer 2_ | 1997 |n.s. |  n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | Not measured |
| _Transport Tycoon Deluxe_[^45] (MS-DOS)| 1995 | 25 MHz 486 processor | 4 MiB | n.s. | VESA compatible | n.s. | 640 &times; 480 | 256 colors | n.s. | Not measured |
| _Katharsis_ | 1997 |n.s. |  n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | "Phong shading" (obs.\)[^12] | Not measured |
| _LEGO Island_ | 1997 |n.s. |  n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | Not measured |
| _Quake_ [^13] \(MS-DOS) | 1996 | Pentium[^10] with floating-point unit |  8 MiB (16 MiB rec. or in Windows 95) | n.s. | VGA compatible | n.s. | 320 &times; 200[^14] | 256 colors[^15] | Light maps, Gouraud shading, MIP mapping.[^16] | Not measured |
| _Falcon 4.0_ | 1998 |n.s. |  n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | Not measured |
| _The Elder Scrolls Adventures: Redguard_ | 1998 |n.s. |  n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | Not measured |
| _G-Police_ | 1997 |n.s. |  n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | Not measured |
| _Adrenix_ | 1998 |n.s. |  n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | Not measured |
| _Carmageddon II: Carpocalypse Now_[^7] \(Windows 95) | 1998 | 166 MHz (200 MHz rec.) | 16 MiB (32 MiB rec.) | n.s. | DirectX-6 compatible (Direct3D compatible rec.) | 2 MiB (4 MiB rec.) | 320 &times; 200 (640 &times; 480 rec.) | 256 colors (16-bit color rec.) | n.s. | Not measured |
| _CyberStorm 2: Corporate Wars_[^7] | 1998 |133 MHz (166 MHz rec.) |  24 MiB (32 MiB rec.) | n.s. | Local-bus "super VGA" (PCI video card rec.) | 1 MiB | n.s. | n.s. | n.s. | Not measured |
| _Enemy Infestation_ | 1998 |n.s. |  n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | Not measured |
| _Glover_ | 1998 | n.s. |  n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | Not measured |
| _Half-Life_[^17] | 1998 | 133 MHz (166 MHz rec.) |  24 MiB (32 MiB rec.) | n.s. | "Super VGA" (3-D accelerator rec.) | n.s. | 640 &times; 480 | 16-bit color | n.s. | Not measured |
| _Incoming_ | 1998 | n.s. |  n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | Not measured |
| _Unreal_ | 1998 | n.s. |  n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | Not measured |
| _Jane's F-15_ | 1998 |n.s. |  n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | Not measured |
| _SpecOps: Rangers Lead the Way_ | 1998 |n.s. |  n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | Engine targeted 10,000 triangles per frame.[^18] No known measurements. |
| _Quake III Arena_ | 1999 | n.s. | 64 MiB | n.s. | DirectX 7 compatible | n.s. | n.s. | n.s. | n.s. | Triangles per frame: average 3,250, maximum 6,970[^19]; targeted 10,000[^20] |
| _Omikron_ (_The Nomad Soul_)[^7] \(Windows 95/98) | 1999 | 233 MHz (266 MHz rec.) |  32 MiB | n.s. | "Super VGA", DirectX 6.1 compatible ("3D card" rec.) | 4 MiB | n.s. | 640 &times; 480 and higher (supported) | n.s. | Not measured |
| _Nocturne_ | 1999 |n.s. |  n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | Not measured |
| _Biosys_ | 1999 |n.s. |  n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | n.s. | Not measured |
| _MechCommander Gold_ (_MechCommander Desperate Measures_)[^7]  \(Windows 95) | 1999 | 133 MHz (166 MHz rec.) |  32 MiB (64 MiB rec.) | n.s. | "Super VGA" | n.s. | 640 &times; 480 | 256 colors | n.s. | Not measured |
| _Unreal Tournament_[^7] | 1999 | 200 MHz |  32 MiB (64 MiB rec.) | n.s. | Local-bus PCI (3-D accelerator rec.) | 8 MiB rec. | n.s. | n.s. | n.s. | Not measured |

In the preceding table:

- The columns from "Processor Speed" to "Colors" show the minimum system requirements given in the game's documentation unless specified otherwise.
    - Note that a game might use less memory than the operating system’s minimum requirements, such as Windows 98’s system memory requirement of 16 million bytes.
- The column "Resolution" gives the supported resolutions up to 640 &times; 480 pixels and whether resolutions beyond 640 &times; 480 are supported.
- The column "Colors" gives the number of simultaneous colors supported (for example, 16 colors, 256 colors, 16-bit color).  Note that "true color" has no precise definition.
- The column "Graphics features" gives information on known 2-D and 3-D graphics features employed by the game.
    - 2-D features include 2-D rotations of sprites; filling ellipses with a single color; flood filling; antialiasing of lines and shapes; translucent alpha blending; and translucent sprites.  For others, see the [**2-D graphics section**](https://peteroupc.github.io/graphicsapi.html#2_D_Graphics) in the page on lean programming interfaces.
    - 3-D features include Z buffering, flat shading, Gouraud shading, specular highlighting, fog, texture mapping of most polygons in a scene, multi-texture blending (including light maps), MIP mapping, and edge smoothing.
- The column "Measurements" reports the following where available:
    - Measurements of the number of **polygons or sprites per frame** and the **frame rate** achieved through normal game play.
    - Measurements of **memory usage** (both system memory and virtual memory) in normal game play.
    - Information on the target frame rate and the targeted number of polygons or triangles per frame.
- The abbreviation _n.s._ means 'not specified'.
- The abbreviation _obs._ means 'observed'.
- The abbreviation _inf._ means 'inferred'.
- The abbreviation _rec._ means 'recommended'.
- The IBM Video Graphics Array (VGA) supports many combinations of screen resolution and simultaneous colors (and VGA-compatible video cards may support more), so that the VGA name alone does not specify which combinations a game supports.  For Windows programs, _VGA_ generally means a screen resolution of 640 &times; 480 and 16 simultaneous colors.[^21] For MS-DOS programs, _VGA_ often means a screen resolution of 320 &times; 200 and 256 simultaneous colors, but not always.
- "MB", "megs", "KB", and a number followed by "K" have no precise definition.  Where those terms appear in system requirements, "MB" or "megs" is assumed to mean mebibytes or MiB (2<sup>20</sup> bytes), and "K" or "KB" is assumed to mean kibibytes or KiB (1024 bytes).
- "Super VGA" or "SVGA" is likewise imprecise and doesn't specify which color/resolution combinations a game supports.  The term may or may not encompass a display mode with resolution higher than 640 &times; 480 or a 640-by-480 display mode with more than 16 simultaneous colors.
- _NT_ means Windows NT 4.0 unless specified otherwise.
- _PCI_ stands for peripheral component interconnect, a hardware communication link.
- _VESA_ stands for Video Electronics Standards Association.

> **Note:** A statement that a 3-D accelerator is _recommended_ is a strong indication that a game supports rendering 3-D graphics in software.

Many small video games for PCs have no special system requirements beyond the operating system's.  The following are minimum requirements for certain operating systems.  The notation "X + Y KiB" means 'X KiB of conventional memory and Y KiB of extended memory'.

| Operating System | Processor | System Memory | Video Card | Notes |
 --- | --- | ---  | --- | ---- |
| Windows 3.0[^22] [^23] | 8088 or 8086 processor[^24] | 640 + 256 KiB, 640 + 0 KiB in real mode |  "Graphics adapter card" (such as Enhanced Graphics Adapter [EGA], VGA, IBM 8514/a, or Hercules Graphics Card)[^25] | Was 512 + 0 KiB in version 2.11. |
| Windows 3.1[^26] | 286 processor[^27]  \(386 processor in enhanced mode[^28]) | 640 + 256 KiB (640 + 1024 KiB in enhanced mode) |  EGA, VGA, 8514/a, XGA, Hercules Graphics Card, or compatible[^22] [^25] | WinG component (offered separately) requires 386 processor[^29]. |
| Windows for Workgroups 3.11[^30] | 386SX processor[^31] | 3 MiB (4 MiB rec.) |  n.s. | &ndash; |
| Windows 95[^32] | 386DX (in general), 20 MHz[^33] \(486 rec.) | 4 MiB (8 MiB rec.) |  "VGA or higher resolution"[^34] \("super VGA" with 256 colors rec.) | As "general guideline", swap space should be enough so that total memory is 14 MiB or more.[^33]<br>For games that use DirectX, note that DirectX 2 requires 66 MHz and 8 MiB, and recommends 90 MHz and 16 MiB.[^35] |
| Windows 98[^36] | 486DX, 66 MHz (Pentium processor[^10] recommended) | 16 MiB (24 MiB rec. or for Windows 98 Second Edition[^37]) |  "VGA or higher resolution"[^34] \("super VGA" with 16- or 24-bit color rec.) | Swap space needed not specified. |

Multimedia titles for PCs tended to have at least the following requirements:[^38]

| &ndash; | MPC Level 1 (1990) | MPC Level 2 (1993) | MPC Level 3 (1995) |
 --- | ----- | ----- |
| Processor speed | 16 MHz | 25 MHz | 75 MHz |
| System memory | 2 MiB | 4 MB (8 MiB recommended) | 8 MiB |
| Resolution and colors | 640 &times; 480, 16 colors (256 colors recommended) | 640 &times; 480, 16-bit color | 640 &times; 480, 16-bit color |
| Optical disc transfer rate[^39] | 150 KiB/s or faster | 300 KiB/s or faster | 600 KiB/s or faster |

<a id=Video_Games_for_Other_Platforms></a>

## Video Games for Other Platforms

The following are in-scope games for platforms other than MS-DOS and Windows.[^40]  It is requested to help fill in the "Measurements" column.

| Title | Year | Platform | Measurements |
 ---- | -- | --- | ---- |
| _The Lost World: Jurassic Park_ | 1997 | SEGA Model 3 | Not measured[^41] |
| _Emergency Call Ambulance_ | n.s. | SEGA Model 3 | Not measured[^41] |
| _L.A. Machine Guns_ | n.s. | SEGA Model 3 | Not measured[^41] |
| _Brave Firefighters_ | 1999 | Arcade | Not measured[^41] |
| _Soul Calibur_ | 1999 | Dreamcast[^42] | Not measured[^41] |
| _Dead or Alive 2_ | n.s. | Dreamcast | Not measured[^41] |
| _Weekend Warrior_ | 1997 | Mac OS (QuickDraw 3D) | Not measured |
| _Nanosaur_ | 1998 | Mac OS (QuickDraw 3D) | Not measured |
| _Bugdom_ | 1999 | Mac OS (QuickDraw 3D) | Not measured |
| _Star Wars Racer_ | 1999 | Nintendo 64 | Targeted 3000 polygons/frame[^43] |

<a id=Filling_the_Lists_Prioritized_Video_Games></a>

## Filling the Lists; Prioritized Video Games

For each in-scope game (generally a pre-2000 video game or a pre-2007 game for handhelds), there should be an entry on this list that gives information on:

- The minimum and recommended **processor speed, system memory, swap file space, video card, video memory, and number of simultaneous colors**.
- Supported **screen resolutions** up to 640 &times; 480, and whether resolutions higher than 640 &times; 480 are supported.
- Supported 2-D and 3-D **graphics features**.
- The targeted or measured **frame rate**.
- _Measurements_ of the **number of polygons or sprites per frame** and **memory usage** actually achieved in normal gameplay.
- The **release year** of the game.

By contrast, information on storage space (except swap file space), sound, input, and network support is not useful for the specification.

In general, popular video games and other widely distributed games with advanced graphical performance for their time are prioritized for listing, as long as they are in the scope of the specification.

In all cases, the source for the system requirements should be cited.

Among other in-scope video games, the following PC games before 2000, according to PCGamingWiki, required screen resolutions larger than 640 &times; 480, and most of them are 2-D games: _Timon & Pumbaa's Jungle Games_ (1995); _Tequila & Boom Boom_ (1995); _Romance of the Three Kingdoms IV: Wall of Fire_ (1995/1996);  _Links LS: 1998 Edition_ (1997); _Emergency: Fighters for Life_ (1998); _Championship Manager: Season 99/00_ (1999); _Heroes of Might and Magic III_ (1999); _Alien Nations_ (1999); _Pizza Syndicate_/_Fast Food Tycoon_ (1999).

> **Notes:**
>
> 1. With many entries, this listing can answer many useful questions about in-scope video games, such as: "Game X shows up to Y polygons per frame at screen resolution W \[and Z frames per second\]";[^44] "Game X shows no more than [16 or 256] simultaneous colors"; "Game X's scenes feature texture mapping of most polygons"; "Game X uses Y bytes of system memory while running on Windows 98"; "Game X shows up to Y sprites at a time [at screen resolution Z]".
> 2. Statements about typical computers or video games before 2000 are also of interest, such as: "In year X, Y% of PC users used screen resolution Z/had 3D video cards/employed a 256-color display mode"; "In year X, Y% of played video games were real-time 3-D/were played on so-and-so platform (for example, arcade, game console Z, PC)".
> 3. By contrast, statements like the following don't relate to specific games' performance and are not useful for the specification: "Game console/video card X can process up to Y [**triangles per second**](https://developer.arm.com/community/arm-community-blogs/b/mobile-graphics-and-gaming-blog/posts/triangles-per-second-performance-metric-or-chocolate-teapot)/polygons per frame/pixels per second"; "Game X renders Y triangles per second", without stating the frame rate or the screen resolution; "Game X issues Y draw calls per frame", since a single draw call can draw one triangle or tens of thousands; "Character models in game X average Y triangles".

<a id=Notes></a>

## Notes

[^1]: _MDK2_, _Soldier of Fortune_, and _Giants: Citizen Kabuto_ are PC games released in 2000 and so are outside this specification's scope.

[^2]: Source: Microsoft Knowledge Base article Q155996: "Deadly Tide: Minimum System Requirements".

[^3]: Source: Microsoft Knowledge Base article Q174850, "Age of Empires: Minimum System Requirements".

[^4]: Source: Microsoft Knowledge Base article Q191647, "Motocross Madness: Minimum System Requirements".

[^5]: Source: Microsoft Knowledge Base article Q240084, "Asheron's Call: Minimum System Requirements".

[^6]: Source: Microsoft Knowledge Base article Q157374, "Soccer: System Requirements".

[^7]: From the game's manual.

[^8]: _Actua Soccer_ [**averaged 776 triangles per frame**](http://www-graphics.stanford.edu/~bjohanso/asoccer_stats/) at 640 &times; 480 resolution.

[^9]: _Terminal Velocity_ [**averaged 498 triangles per frame**](http://www-graphics.stanford.edu/~bjohanso/tv_stats/) at 640 &times; 480 resolution.

[^10]: The Intel Pentium processor's speed was as low as 60 MHz: [**http://www.roylongbottom.org.uk/mips.htm**](http://www.roylongbottom.org.uk/mips.htm)

[^11]: Comes with low-resolution (320-by-200) and high-resolution (640-by-480) videos, per the game's manual.

[^12]: There is an option for Phong shading, but it is unknown whether this shading is implemented as a precomputed "light map", which would be within the spirit of the specification.

[^13]: From the README.TXT for WinQuake.

[^14]: Chapter 68 of Abrash, M., [**_Michael Abrash's Graphics Programming Black Book: Special Edition_**](https://github.com/jagregory/abrash-black-book), 1997.

[^15]: Chapter 70 of Abrash (1997).

[^16]: The game also employed _subdivision rasterization_ for drawing small and relatively distant triangles whose vertices are rounded to integers. See chapters 68-69 of Abrash (1997).

[^17]: From the manual for _Half-Life_.

[^18]: [**"Postmortem: Zombie's _SpecOps: Rangers Lead the Way_"**](https://www.gamedeveloper.com/design/postmortem-zombie-s-i-specops-rangers-lead-the-way-i-), Jan. 31, 2000.

[^19]: A benchmark of _Quake III Arena_ averaged about 3,250 and topped out at about 6,970 triangles per frame after back-face culling, at screen resolution 640 &times; 480. Antochi, Iosif, et al. "3D Graphics Benchmarks for Low-Power Architectures." 14th Annual Workshop on Circuits, Systems and Signal Processing. 2003; Antochi, Iosif, et al., "GraalBench: a 3D graphics benchmark suite for mobile phones", _ACM SIGPLAN Notices_ 39(7), 2004.

[^20]: John Carmack .plan, Sep. 2, 1999.

[^21]: The system requirements for Windows 3.0, 3.1, 3.11, 95, and 98 do not mention a minimum screen resolution.  It can be inferred that these versions set the resolution for VGA to 640 &times; 480 by default.   Indeed, for example,  the Multimedia PC Level 1 specification (Multimedia PC Marketing Council, "Multimedia PC Level 1 and Level 2 Specifications", May 1993, also in Microsoft Knowledge Base article Q106055 [1993]) defines the basic display mode as VGA's 640-by-480, 16-color mode.  Moreover, the drivers supplied with Windows 95 do not support resolutions lower than 640 &times; 480 (Microsoft Knowledge Base article Q122710, "Display Drivers Included with Windows 95 and Supported Modes").

[^22]: Source: Microsoft Knowledge Base article Q32905, "Windows Version History".

[^23]: Source: _Microsoft Windows 3.0 User's Guide_.

[^24]: The Intel 8088 processor's speed was about 4.8 MHz: [**http://www.roylongbottom.org.uk/mips.htm**](http://www.roylongbottom.org.uk/mips.htm)

[^25]: Support for the Color/Graphics Monitor Adapter (CGA) is limited to the 640-by-200, black-and white display mode.  See Microsoft Knowledge Base article Q83297, "Using a CGA Display Adapter with Windows".  According to that article, "Windows requires a minimum screen resolution" of 640 &times; 200.

[^26]: Source: Microsoft Knowledge Base article Q79749, "Windows 3.1 Runs in Standard and Enhanced Modes Only".

[^27]: The Intel 80286 processor's speed was as low as 6 MHz: [**http://www.roylongbottom.org.uk/mips.htm**](http://www.roylongbottom.org.uk/mips.htm)

[^28]: The Intel 80386 processor's speed was as low as 16 MHz: [**http://www.roylongbottom.org.uk/mips.htm**](http://www.roylongbottom.org.uk/mips.htm)

[^29]: _WinG Programmer's Reference_, 1994.

[^30]: Source: Microsoft Knowledge Base article Q89333, " Minimum System Requirements for Windows for Workgroups".

[^31]: The 386SX processor's speed was as low as 16 MHz: [**http://www.roylongbottom.org.uk/mips.htm**](http://www.roylongbottom.org.uk/mips.htm)

[^32]: Source: Microsoft Knowledge Base article Q138349, "Windows 95 Installation Requirements".

[^33]: The processing speed requirement and swap space guideline come from the _Microsoft Windows 95 Resource Kit_, ISBN 1-55615-678-2.

[^34]: It is assumed that "VGA" here means the 16-color, 640-by-480 graphics display mode, the highest-resolution one supported by the IBM VGA.  The _Microsoft Windows 98 Resource Kit_, ISBN 1-57231-644-6, has this requirement (for Windows 98) as "VGA (16-color)", which is assumed to mean the same mode.  (The IBM VGA supports two additional 16-color graphics display modes: 640 &times; 200 and 640 &times; 350.)

[^35]: Ledoux, S., "Getting Started with Direct3D: A Tour and Resource Guide". Microsoft Developer Network, Aug. 5, 1996.  DirectX 2 was integrated into Windows 95 OEM Service Release 2; see Microsoft Knowledge Base article Q155003, "Description of Windows 95 OEM Service Release 2".

[^36]: Source: Microsoft Knowledge Base article Q182751, "Minimum Hardware Requirements for Windows 98 Installation".

[^37]: Microsoft Knowledge Base article Q234305, "Availability of Windows 98 Second Edition".

[^38]: Multimedia PC Marketing Council, "Multimedia PC Level 1 and Level 2 Specifications", May 1993, also in Microsoft Knowledge Base article Q106055 of the same name (1993).  MPC level 3 was reported in _Dr. Dobbs' Journal_, Sep. 1995 ("Of Interest").

[^39]: Intended to inform the complexity of data, such as audio or video, read from a multimedia title's resources.

[^40]: _Test Drive Le Mans_ for Dreamcast came out in 2000 and is thus outside this specification's scope.

[^41]: Suspected to have more than 20,000 triangles per frame, a performance level beyond the scope of this specification.

[^42]: Dreamcast games generally target 60 frames per second and a screen resolution of 640 &times; 480.

[^43]: Also targeted texture sizes that appeared to respect the Nintendo 64's 4096-byte texture cache. [**https://x.com/jonk1969/status/1636183310203498496**](https://x.com/jonk1969/status/1636183310203498496)

[^44]: Statements like this are hard to find and cannot always be inferred from screenshots or videos of gameplay.  For example:<br>(1) "A typical scene in a current [PC] application has 2000 to 2500 triangles per frame" (R. Fosner, “DirectX 6.0 Goes Ballistic With Multiple New Features And Much Faster Code”, _Microsoft Systems Journal_ January 1999).<br>(2) According to the help for the 3DMark2000 benchmark, that benchmark comes with two game scenes that average up to 9,400 polygons in low detail and up to 55,000 in high detail.

[^45]: From the game's MicroProse manual.
