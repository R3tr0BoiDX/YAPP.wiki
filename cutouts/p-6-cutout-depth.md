> For the complete documentation index, see [llms.txt](https://mrwheel-docs.gitbook.io/yappgenerator_en/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://mrwheel-docs.gitbook.io/yappgenerator_en/cutouts/p-6-cutout-depth.md).

# p(6) - Cutout Depth

In the previous paragraph we have only used the basic options for most of the objects but as you have seen from the API's, most objects have more options to tailer the project box to your needs.\
We will now dive in the advanced cutouts options.

All cutout objects have the following optional parameters:

p(6) - depth

This parameter defines how far from the outside of the lid this cutout should extend. This can be handy if you need a pcbStand or connector that is close to this cutout.\
Look at this code:

```
cutoutsLeft = 
[
    [13, 0,  15,  10, 2, yappRoundedRect, yappCoordPCB, yappCenter]
];
```

And:

```
cutoutsLeft = 
[
    [13, 0,  15,  10, 2, yappRoundedRect, 10, yappCoordPCB, yappCenter]
];
```

The result for the first object is on the left, for the second on the right:

<figure><img src="/files/QGV9uytAZWGRja36HlON" alt=""><figcaption></figcaption></figure>
