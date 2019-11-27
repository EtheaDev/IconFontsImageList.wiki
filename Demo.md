# Demo

Using the Demo project located in: IconFontsImageList\Demo\DXXX you can see how it simple to use this component, expecially to make operation normally difficult with standard ImageList, like resizing and changing colors.

## Resize icons:

Using the slider at bottom-left of the Main form, you can resize in realtime all the icons used in the Demo. The only method to use is:

```pascal
IconFontsImageList.Size := TrackBar.Position;
```
The imagelist redraw all the Icons with perfect rescaling!

![https://github.com/EtheaDev/IconFontsImageList/blob/master/Demo/Images/DemoChangeSize.gif](https://github.com/EtheaDev/IconFontsImageList/blob/master/Demo/Images/DemoChangeSize.gif)

## Change Icons color:
Using the GroupBox at top-left of the Main form, you can see a tipical usage of this component: when a user change the appereance (Style) of the application, you can change the color of all the Icons, with a single line of code:
```pascal
  if LStyleName = 'Windows' then
    IconFontsImageList.UpdateIconsAttributes(clBlack, clBtnFace)
  else if LStyleName = 'Windows10' then
    IconFontsImageList.UpdateIconsAttributes(clBlack, clWhite)
  else if LStyleName = 'Windows10 SlateGray' then
    IconFontsImageList.UpdateIconsAttributes(clWhite, clBlack)
  else if LStyleName = 'Windows10 Blue' then
    IconFontsImageList.UpdateIconsAttributes(clBlue, clGray)
  else if LStyleName = 'Windows10 Dark' then
    IconFontsImageList.UpdateIconsAttributes(clSilver, clBlack)
  else if LStyleName = 'Windows10 Green' then
    IconFontsImageList.UpdateIconsAttributes(clOlive, clGreen)
  else if LStyleName = 'Windows10 Purple' then
    IconFontsImageList.UpdateIconsAttributes(clRed, clPurple);
```
![https://github.com/EtheaDev/IconFontsImageList/blob/master/Demo/Images/DemoChangeStyle.gif](https://github.com/EtheaDev/IconFontsImageList/blob/master/Demo/Images/DemoChangeStyle.gif)

## Performance:
With the demo you can test the performance of the component to build hundreds of Icons in a very fast way.
Try to rebuild Icons using the IconBuilder panel of the Main form.

