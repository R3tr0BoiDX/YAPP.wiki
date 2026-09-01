[Taken from here](https://mrwheel-docs.gitbook.io/yappgenerator_en/generating-stl-file-from-kicad.md).

# Generating STL file from KiCad

Making a projectbox with all the holes in the right place is quite a challenge.

Luckily for the makers that use **`KiCad`** as a PCB making tool there is a rescue!

### Tools needed

If not already done you first have to install the latest version of [FreeCAD](https://www.freecad.org/).\
Then you have to install the **`KiCadStepUp`** tool with the **`Addon Manager`**.

<figure><img src="https://raw.githubusercontent.com/wiki/R3tr0BoiDX/YAPP/assets/FreeCAD_Addon-Manager.png" alt=""><figcaption></figcaption></figure>

### Creating a STEP file with KiCad

Start the **`PCB Editor`**

<figure><img src="https://raw.githubusercontent.com/wiki/R3tr0BoiDX/YAPP/assets/KiCad_Select-PCB-Editor.png" alt=""><figcaption></figcaption></figure>

From the **`File`** menu select **`Export -> STEP`**

<figure><img src="https://raw.githubusercontent.com/wiki/R3tr0BoiDX/YAPP/assets/KiCad_Select-Export-STEP.png" alt=""><figcaption></figcaption></figure>

In the popUp **`[Browse]`** to the map where you want to save the STEP file and click on **`[Export]`**.

<figure><img src="https://raw.githubusercontent.com/wiki/R3tr0BoiDX/YAPP/assets/KiCad_popUp-Export.png" alt=""><figcaption></figcaption></figure>

### Start FreeCAD

<figure><img src="https://raw.githubusercontent.com/wiki/R3tr0BoiDX/YAPP/assets/FreeCAD_Splash.png" alt=""><figcaption></figcaption></figure>

Click on the select box ..

<figure><img src="https://raw.githubusercontent.com/wiki/R3tr0BoiDX/YAPP/assets/FreeCAD_Select_Setup.png" alt=""><figcaption></figcaption></figure>

.. and select the **`KiCadStepUp`** tool

<figure><img src="https://raw.githubusercontent.com/wiki/R3tr0BoiDX/YAPP/assets/KiCad_SelectStepUp-tool.png" alt=""><figcaption></figcaption></figure>

Go to **`File->Open`** and select the STEP file from the KiCad Export

<figure><img src="https://raw.githubusercontent.com/wiki/R3tr0BoiDX/YAPP/assets/KiCad_Open-STEP-file.png" alt=""><figcaption></figcaption></figure>

.. and click on **`[Open]`**

<figure><img src="https://raw.githubusercontent.com/wiki/R3tr0BoiDX/YAPP/assets/KiCad_Select-STEP-file.png" alt=""><figcaption></figcaption></figure>

After a while you see the result of this import

<figure><img src="https://raw.githubusercontent.com/wiki/R3tr0BoiDX/YAPP/assets/KiCad_Window2.png" alt=""><figcaption></figcaption></figure>

Now all you have to do is **`Export`** this file

<figure><img src="https://raw.githubusercontent.com/wiki/R3tr0BoiDX/YAPP/assets/KiCad_Export_Active.png" alt=""><figcaption></figcaption></figure>

Select "**`STL Mesh`**" as type ..

<figure><img src="https://raw.githubusercontent.com/wiki/R3tr0BoiDX/YAPP/assets/KiCad_Export-As-STL.png" alt=""><figcaption></figcaption></figure>

.. and click on **`[Save]`**

The result is a nice STL file

<figure><img src="https://raw.githubusercontent.com/wiki/R3tr0BoiDX/YAPP/assets/KiCad_Show_Resulting-STL.png" alt=""><figcaption></figcaption></figure>

## Use this STL file with the YAPPgenerator

Add the following code to the beginning of your **`.scad`** file:

```
myPcb = "./STL/DSMRloggerESP32_PCB.stl";

if (true)
{
  translate([42,43,4.6]) 
  {
    rotate([0,0,90]) color("darkgray") import(myPcb);
  }
}
```

**`myPcb`** has to point to the generated **`.stl`** file\
With **`translate()`** and **`rotate()`** you can place the **`.stl`** file to the exact location of your projectbox. This is a bit fiddling in the beginning but once set it does not change anymore.

<figure><img src="https://raw.githubusercontent.com/wiki/R3tr0BoiDX/YAPP/assets/YAPP_PCB_fiddling.png" alt=""><figcaption></figcaption></figure>
