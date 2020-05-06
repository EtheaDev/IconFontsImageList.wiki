# Advanced Image Editor (VCL and FMX)

You can set IconFontsImageList properties using the classic Delphi Object inspector, in combination with the collection editor and the Structure editor, but it's most simple to use the advanced Image Editor supplied: double-click to the component to open the component editor as you can do with any Delphi component.

## VCL Version and operations ##
In this figure you can see the advanced component editor for VCL version:
![https://github.com/EtheaDev/IconFontsImageList/blob/master/Demo/Images/ImageEditor.jpg](https://github.com/EtheaDev/IconFontsImageList/blob/master/Demo/Images/ImageEditor.jpg)

At the top of the editor you can set the properties of your IconFontsImageList instance.

At the center of the editor you can see a preview of the icons in the collection. Selecting an icon you can see the IconFontsImageListItem properties and change it.

### Mix Icon fonts with different Fonts ###

You can also specify a different Font on every single icon, look at this example: the default fontname is "Font Awesome 5 brand regular" to render used to render the forst 10 icons, then the last 2 icons are rendered by "Material Design Icon" font.

![https://github.com/EtheaDev/IconFontsImageList/blob/master/Demo/Images/MixedFonts.jpg](https://github.com/EtheaDev/IconFontsImageList/blob/master/Demo/Images/MixedFonts.jpg)

### Build multiple Icons from Font ###

In this editor you can also [Import Icons from a Font](ImportFromFont) using the Custom Char Map made with IconFontsImageList itself.

## Export icons to file

Using "Export" button you can save a bitmap with all the icons of the ImageList, if you want to use them with a normal ImageList or for other scopes.

## FMX Version and operations ##
In this figure you can see the advanced component editor for FMX version:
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