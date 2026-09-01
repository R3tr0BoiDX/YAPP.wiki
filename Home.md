> For the complete documentation index, see [llms.txt](https://mrwheel-docs.gitbook.io/yappgenerator_en/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://mrwheel-docs.gitbook.io/yappgenerator_en/yappgenerator_en.md).

# Yet Another Parametric Projectbox generator

{% hint style="info" %}
This documentation applies to v3.0 (from Februari 2024) and is 'work in progress'
{% endhint %}

{% hint style="success" %}
[My gitbook ](https://mrwheel-docs.gitbook.io/mrwheel_gitbooks)bookshelf
{% endhint %}

With every electronic circuit I make, there comes a moment when the project is “finished”…. almost!

The last step is always to find a suitable projectbox and even then it is difficult to provide a (often plastic) projectbox with cutouts of the right size and in the right place.

Fortunately I have a 3D printer and in theory I can make a projectbox myself, but it always takes a lot of time. For standard processor boards you can find 3D STL files on the internet, but if you have “designed” a printed circuit board yourself, the only way is a “*parameter controlled*” solution that you can read in Fusion 360 or in openSCAD. Then you can specify the size of the box via parameters and sometimes a little more, but it never really “fits” well or it is so complex that you have to graduate before you can make something useful with it.

I made a solution that can provide almost any printed circuit board with a nice projectbox: *the **YAPP generator***!

See [this post](https://willem.aandewiel.nl/index.php/2022/01/02/yet-another-parametric-projectbox-generator/) for more information!

In this book I explain what the principles of this **`YAPPgenerator`** are and how you can use it to 3D print beautiful projectboxes!

<figure><img src="https://willem.aandewiel.nl/wp-content/uploads/2022/08/ESPotifyEcho_Design-1.gif" alt=""><figcaption></figcaption></figure>

With the YAPPgenerator as a basis you can make complex project boxes

{% hint style="info" %}
The name ***YAPPgenerator*** is inspired by the Great and Famous [YACC](https://en.wikipedia.org/wiki/Yacc) (Yet Another Compiler Compiler)
{% endhint %}

## Contents

- [What you need](https://github.com/R3tr0BoiDX/YAPP/wiki/what-you-need)
- [Getting Started](https://github.com/R3tr0BoiDX/YAPP/wiki/getting-started)
- [Design Philosophy](https://github.com/R3tr0BoiDX/YAPP/wiki/design-philosophy)
- [Coordinate Systems](https://github.com/R3tr0BoiDX/YAPP/wiki/coordinate-systems)
- [YAPPgenerator API](https://github.com/R3tr0BoiDX/YAPP/wiki/yappgenerator-api)
- [YAPP Box Settings](https://github.com/R3tr0BoiDX/YAPP/wiki/yapp-box-settings)
  - [Multiple PCBs](https://github.com/R3tr0BoiDX/YAPP/wiki/multiple-pcbs)
- [Standoffs](https://github.com/R3tr0BoiDX/YAPP/wiki/standoffs)
  - [pcbStands (advanced)](https://github.com/R3tr0BoiDX/YAPP/wiki/pcbstands-advanced)
- [Connecting Base and Lid](https://github.com/R3tr0BoiDX/YAPP/wiki/connecting-base-and-lid)
  - [Connecting Base and Lid (advanced)](https://github.com/R3tr0BoiDX/YAPP/wiki/connecting-base-and-lid-advanced)
- [Cutouts](https://github.com/R3tr0BoiDX/YAPP/wiki/cutouts)
  - [n(h) - yappFromInside](https://github.com/R3tr0BoiDX/YAPP/wiki/n-h-yappfrominside)
  - [p(6) - Cutout Depth](https://github.com/R3tr0BoiDX/YAPP/wiki/p-6-cutout-depth)
  - [Placement of the project box](https://github.com/R3tr0BoiDX/YAPP/wiki/placement-of-the-project-box)
    - [Cutouts in the Base Plane](https://github.com/R3tr0BoiDX/YAPP/wiki/cutouts-in-the-base-plane)
    - [Cutouts in the Lid Plane](https://github.com/R3tr0BoiDX/YAPP/wiki/cutouts-in-the-lid-plane)
    - [Cutouts in the Front Plane](https://github.com/R3tr0BoiDX/YAPP/wiki/cutouts-in-the-front-plane)
    - [Cutouts in the Back Plane](https://github.com/R3tr0BoiDX/YAPP/wiki/cutouts-in-the-back-plane)
    - [Cutouts in the Left Plane](https://github.com/R3tr0BoiDX/YAPP/wiki/cutouts-in-the-left-plane)
    - [Cutouts in the Right Plane](https://github.com/R3tr0BoiDX/YAPP/wiki/cutouts-in-the-right-plane)
  - [Shapes](https://github.com/R3tr0BoiDX/YAPP/wiki/shapes)
  - [Optional Parameters](https://github.com/R3tr0BoiDX/YAPP/wiki/optional-parameters)
    - [p(7) - Angle](https://github.com/R3tr0BoiDX/YAPP/wiki/p-7-angle)
    - [n(a) = Polygon Definition](https://github.com/R3tr0BoiDX/YAPP/wiki/n-a-polygon-definition)
    - [n(b)/n(c) - Mask Definition](https://github.com/R3tr0BoiDX/YAPP/wiki/n-b-n-c-mask-definition)
    - [n(d) - Coordinate System](https://github.com/R3tr0BoiDX/YAPP/wiki/n-d-coordinate-system)
    - [n(e) - Position reference](https://github.com/R3tr0BoiDX/YAPP/wiki/n-e-position-reference)
    - [n(f) - Alternate Origin](https://github.com/R3tr0BoiDX/YAPP/wiki/n-f-alternate-origin)
    - [n(g) - PCB Selection](https://github.com/R3tr0BoiDX/YAPP/wiki/n-g-pcb-selection)
- [Box Mounts](https://github.com/R3tr0BoiDX/YAPP/wiki/box-mounts)
  - [boxMounts (advanced)](https://github.com/R3tr0BoiDX/YAPP/wiki/boxmounts-advanced)
- [Snap Joins](https://github.com/R3tr0BoiDX/YAPP/wiki/snap-joins)
- [Light Tubes](https://github.com/R3tr0BoiDX/YAPP/wiki/light-tubes)
- [Push Buttons](https://github.com/R3tr0BoiDX/YAPP/wiki/push-buttons)
  - [Optional Parameters](https://github.com/R3tr0BoiDX/YAPP/wiki/push-button-optional-parameters)
- [Ridge Extension](https://github.com/R3tr0BoiDX/YAPP/wiki/ridge-extension)
- [Labels](https://github.com/R3tr0BoiDX/YAPP/wiki/labels)
- [Images](https://github.com/R3tr0BoiDX/YAPP/wiki/images)
- [Hooks](https://github.com/R3tr0BoiDX/YAPP/wiki/hooks)
- [Debugging](https://github.com/R3tr0BoiDX/YAPP/wiki/debugging)
- [Advanced Options](https://github.com/R3tr0BoiDX/YAPP/wiki/advanced-options)
  - [Specify a PCB](https://github.com/R3tr0BoiDX/YAPP/wiki/specify-a-pcb)
  - [Position reference](https://github.com/R3tr0BoiDX/YAPP/wiki/position-reference)
  - [Polygon Definitions](https://github.com/R3tr0BoiDX/YAPP/wiki/polygon-definitions)
  - [Mask Definitions](https://github.com/R3tr0BoiDX/YAPP/wiki/mask-definitions)
- [Generating STL file from KiCad](https://github.com/R3tr0BoiDX/YAPP/wiki/generating-stl-file-from-kicad)
- [License](https://github.com/R3tr0BoiDX/YAPP/wiki/license)
