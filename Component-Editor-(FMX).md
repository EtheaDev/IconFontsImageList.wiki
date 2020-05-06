# Advanced Component Editor (FMX)

## Operations ##
In this figure you can see the advanced component editor for FMX version of IconFontsImageList:

![https://github.com/EtheaDev/IconFontsImageList/blob/master/Demo/Images/ImageEditorFMX.jpg](https://github.com/EtheaDev/IconFontsImageList/blob/master/Demo/Images/ImageEditorFMX.jpg)

At the top of the editor you can set the properties of your IconFontsImageList instance: the Size property is used only if you don't use the AutoResizeBitmap option.

AutoResizeBitmap option give to any components that required a bitmap of the Icon Font to get a perfect resized bitmap of the requested dimensions.

## Source and Destination Collections synchronized ##
A big advantage when you use the component editor is that the Source and the Destination collections of the ImageList are always syncronized, one-by-one, so you can easily build your collection of icons, simply Adding/Insering or Deleting the icons in the editor.

At the center of the editor you can see a preview of the icons in the collection. Selecting an icon you can see the properties of the Source item and change it. When you change the IconName of the Source also the Destination acquire the same name.

### Mix Icon fonts with different Fonts ###

You can also specify a different Font or Color on every single icon, so you can use different Fonts to build your icons.

### Build multiple Icons from Font ###

Using the bottom panel named "IconBuilder" you can simply build icons from a range of values (in Hexadecimal) as you can see in the figure.