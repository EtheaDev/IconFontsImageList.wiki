# Advanced Component Editor (VCL)

You can set IconFontsImageList properties using the classic Delphi Object inspector, in combination with the collection editor and the Structure editor, but it's most simple to use the advanced Image Editor supplied: double-click to the component to open the component editor as you can do with any Delphi component.

## Operations
In this figure you can see the advanced component editor for VCL version:
![https://github.com/EtheaDev/IconFontsImageList/blob/master/Demo/Images/ImageEditor.jpg](https://github.com/EtheaDev/IconFontsImageList/blob/master/Demo/Images/ImageEditor.jpg)

At the top of the editor you can set the properties of your IconFontsImageList instance.

At the center of the editor you can see a preview of the icons in the collection. Selecting an icon you can see the IconFontsImageListItem properties and change it.

### Mix Icon fonts with different Fonts

You can also specify a different Font on every single icon, look at this example: the default fontname is "Font Awesome 5 brand regular" to render used to render the forst 10 icons, then the last 2 icons are rendered by "Material Design Icon" font.

![https://github.com/EtheaDev/IconFontsImageList/blob/master/Demo/Images/MixedFonts.jpg](https://github.com/EtheaDev/IconFontsImageList/blob/master/Demo/Images/MixedFonts.jpg)

### Build multiple Icons from Font

In this editor you can also [Import Icons from a Font](ImportFromFont) using the Custom Char Map made with IconFontsImageList itself.

### Export icons to file

Using "Export" button you can save a bitmap with all the icons of the ImageList, if you want to use them with a normal ImageList or for other scopes.