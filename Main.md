# Getting started
To get started, you'll need to import the library to your project (.NET7 Winforms) and some pictureboxes[^1] on a form. The pictureboxes can be any size, but for  Radial dials, they should be 1:1 squares for *Quarter* and *ThreeQuarter* dials, 1:2 (or 2:1) for *Semi* dials. This is only recommended for the optimal appearance but shouldn't have any bearing on how they operate.

In the demo images, the pictureboxes have their `BorderStyle` property set to "FixedSingle". This is for the very thin grey borders around the dials

# Radial Dials
## Variants
There are currently 3 radial dial (RD) shapes: *Quarter*, *Semi* and *ThreeQuarter*.

![Pasted image 20230102011440](https://user-images.githubusercontent.com/95362658/210191360-bbc8e3b3-b6c8-404c-ac0c-29f0e542513f.png)

They can be configured through the *DialShape* enum (e.g. `DialShape.Quarter`).
Further, there are two kinds, filled and non-filled:

![Pasted image 20230102011944](https://user-images.githubusercontent.com/95362658/210191367-5e61213c-d975-4c53-a6c8-2948043a054a.png)


## Creating a radial dial
### Configuration
To create a dial (with the pre-requisite of a picturebox[^1] in place), you need to create a RadialDial object:
```C# 
RadialDial RD1 
```

With this in place, you can  then configure it with it's constructor:
```
(
	[_Region], [_DShape], [_DOrientation], [_Line], [_Background], [_BorderColour], []
)
```
```C#
RD1 = new RadialDial
    (
        pbx_DialSpeed.DisplayRectangle, 
        DialShape.Quarter,
	    DialOrientation.NorthWest, 
	    Color.Green, Color.Gray, Color.Black, 
	    5f, 250
	);
```
 - Firstly, you need to pass in the rectangle it'll work in. We'll use the picturebox's `DisplayRectangle` property. 
 - `DialShape.Quarter` just defines the type of dial, with a choice of *Quarter*, *Semi* and *ThreeQuarter*.
 - The DialOrientation property defines what quarter the dial starts from when drawing. For anything larger than a *Quarter* dial, it draws the remaining quarters in the next clockwise area. So a semi dial set to `DialOrientation.NorthWest` will look like:

  ![Pasted image 20230102013741](https://user-images.githubusercontent.com/95362658/210191381-d6ff4266-6646-4bdb-bffa-7ef21ff0d323.png) The dial is in the first "quarter", pointing north-westerly.
-  The colours correspond to the dial's Background, Border and Line (needle) colours respectively. It's recommended to use the built-in `Color` struct to select from pre-defined colours, but custom colours should work.
- the final two arguments are the needle's thickness and the max value of the dial.

### InitiGraphics and Draw
Next, you'll need to navigate to the picturebox's `Paint()` method. In here, you'll need to call the dial's `InitGraphics()` and `Draw()` methods:
```C#
private void pbx_DialSpeed_Paint(object sender, PaintEventArgs e)
{
    RD1.InitGraphics(e);
    RD1.Draw();
}
```
This passes the control's `PaintEventArgs` object to the dial so it can actually draw on the control and calls the `Draw()` method. The `Paint()` method is called everytime the control (or parent control) is invalidated, which is the next step.
If you want a *filled* dial, you can change `.Draw()` for `.FDraw()`. 


### UpdateVal()
You'll need to insert the dial's `UpdateVal()` function somewhere relating to it's incoming value. For the demonstration, this will be in a `NumericUpDown`'s `ValueChanged()` method. This is called everytime the control's value is updated.
```C#
private void nud_InputSpeed_ValueChanged(object sender, EventArgs e)
{
    RD1.UpdateVal((float)nud_InputSpeed.Value);
    pbx_DialSpeed.Invalidate();
}
```
So here, the value from the nud is passed through to the dial, and the picturebox it's drawing to is invalidated, forcing it to be re-drawn: updating the dial.


# Tiltmeters
Tiltmeters currently only have a single variant and are well due some, but for now:

TBF

# Barcharts
TBF

[^1]: The pictureboxes are optional, but recommended. You can use other controls (I think? I've only tested with panels) but only pictureboxes natively support double buffering which stops it flickering when re-painting. Alternatively, you can make a custom rectangle object and use that instead of a picturebox's `.DisplayRectangle`, and use the form's paint method and *PaintEvents* object, but that's extra hassle. Forms do have a `DoubleBuffered` property.