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

- [What you need](what-you-need.md)
- [Getting Started](getting-started.md)
- [Design Philosophy](design-philosophy.md)
- [Coordinate Systems](coordinate-systems.md)
- [YAPPgenerator API](yappgenerator-api.md)
- [YAPP Box Settings](yapp-box-settings.md)
  - [Multiple PCBs](yapp-box-settings/multiple-pcbs.md)
- [Standoffs](standoffs.md)
  - [pcbStands (advanced)](standoffs/pcbstands-advanced.md)
- [Connecting Base and Lid](connecting-base-and-lid.md)
  - [Connecting Base and Lid (advanced)](connecting-base-and-lid/connecting-base-and-lid-advanced.md)
- [Cutouts](cutouts.md)
  - [n(h) - yappFromInside](cutouts/n-h-yappfrominside.md)
  - [p(6) - Cutout Depth](cutouts/p-6-cutout-depth.md)
  - [Placement of the project box](cutouts/placement-of-the-project-box.md)
    - [Cutouts in the Base Plane](cutouts/placement-of-the-project-box/cutouts-in-the-base-plane.md)
    - [Cutouts in the Lid Plane](cutouts/placement-of-the-project-box/cutouts-in-the-lid-plane.md)
    - [Cutouts in the Front Plane](cutouts/placement-of-the-project-box/cutouts-in-the-front-plane.md)
    - [Cutouts in the Back Plane](cutouts/placement-of-the-project-box/cutouts-in-the-back-plane.md)
    - [Cutouts in the Left Plane](cutouts/placement-of-the-project-box/cutouts-in-the-left-plane.md)
    - [Cutouts in the Right Plane](cutouts/placement-of-the-project-box/cutouts-in-the-right-plane.md)
  - [Shapes](cutouts/shapes.md)
  - [Optional Parameters](cutouts/optional-parameters.md)
    - [p(7) - Angle](cutouts/optional-parameters/p-7-angle.md)
    - [n(a) = Polygon Definition](cutouts/optional-parameters/n-a-polygon-definition.md)
    - [n(b)/n(c) - Mask Definition](cutouts/optional-parameters/n-b-n-c-mask-definition.md)
    - [n(d) - Coordinate System](cutouts/optional-parameters/n-d-coordinate-system.md)
    - [n(e) - Position reference](cutouts/optional-parameters/n-e-position-reference.md)
    - [n(f) - Alternate Origin](cutouts/optional-parameters/n-f-alternate-origin.md)
    - [n(g) - PCB Selection](cutouts/optional-parameters/n-g-pcb-selection.md)
- [Box Mounts](box-mounts.md)
  - [boxMounts (advanced)](box-mounts/boxmounts-advanced.md)
- [Snap Joins](snap-joins.md)
- [Light Tubes](light-tubes.md)
- [Push Buttons](push-buttons.md)
  - [Optional Parameters](push-buttons/optional-parameters.md)
- [Ridge Extension](ridge-extension.md)
- [Labels](labels.md)
- [Images](images.md)
- [Hooks](hooks.md)
- [Debugging](debugging.md)
- [Advanced Options](advanced-options.md)
  - [Specify a PCB](advanced-options/specify-a-pcb.md)
  - [Position reference](advanced-options/position-reference.md)
  - [Polygon Definitions](advanced-options/polygon-definitions.md)
  - [Mask Definitions](advanced-options/mask-definitions.md)
- [Generating STL file from KiCad](generating-stl-file-from-kicad.md)
- [License](license.md)
