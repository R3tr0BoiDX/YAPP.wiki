[Taken from here](https://mrwheel-docs.gitbook.io/yappgenerator_en/cutouts/placement-of-the-project-box/cutouts-in-the-front-plane.md).

# Cutouts in the Front Plane

<figure><img src="https://raw.githubusercontent.com/wiki/R3tr0BoiDX/YAPP/assets/YAPPcutoutsFront.png" alt=""><figcaption></figcaption></figure>

This code:

```
cutoutsFront =  
[
    [10, 0, 10, 14, 0, yappRectangle, yappDefault,   0, yappCenter]
   ,[35, 0, 10, 14, 0, yappRectangle, yappDefault, -20, yappCenter]
   ,[60, 0, 10, 14, 0, yappRectangle, yappDefault, -45, yappCenter, yappCoordPCB]
];
```

Will produce this:

<figure><img src="https://raw.githubusercontent.com/wiki/R3tr0BoiDX/YAPP/assets/YAPPcutoutsFront-c.png" alt=""><figcaption></figcaption></figure>
