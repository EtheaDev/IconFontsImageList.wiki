# Overview of the VCL component

## TIconFontsImageList component

TIconFontsImageList is a VCL component for Delphi derived from TImageList component, that auto-build icons using a collection of TIconFontsImageListItems.

![https://github.com/EtheaDev/IconFontsImageList/blob/master/Packages/IconFontsImageListComponentIcon.png](https://github.com/EtheaDev/IconFontsImageList/blob/master/Packages/IconFontsImageListComponentIcon.png)

The Component is available at "Ethea" page, after installing the design-time Package located in \Packages\DXXX\dclIconFontsImageList.dpk

### Properties

At component level you can define:
* Size (in pixel) of the icons
* StoreBitmap (default false) to save Bitmap into dfm (available only from Delphi 10.3): with other Delphi version the bitmap is always stored into dfm such any other ImageList.

and some default values if not defined at Item level:
* FontName 
* FontColor
* MaskColor

At item level you can define:
* Character: WideString (with support of surrogate pair) (not stored)
* FontIconDec: Icon value in decimal (stored in dfm)
* FontIconHex: Icon value in hexadecimal (not stored)
* IconName (optional)
* FontName (if different from default)
* FontColor (if different from default)
* MaskColor (if different from default)

### Methods
**Method available for single Icon:**
* AddIcon
* Delete
* Replace

**Multiple Icons methods:**
* AddIcons
* UpdateIconsAttributes
* ClearIcons
* RedrawImages

**Implicit Methods:**

Setting "FontName", "FontColor" or "MaskColor" updates all attributes of any item with no specific value assigned.
Setting "Size" resize all Icons at new size: you cannot have icons in different size in the same IconFontImageList.

### Advanced Component Editor
At design time is very easy to build the Icons using the   * [The Advanced Component Editor](Component-Editor-(VCL)) supplied with the component.

## TIconFontImage component
TIconFontImage is a VCL component for Delphi derived from TImage component, to easily show a single Icon at any resolution.

![https://github.com/EtheaDev/IconFontsImageList/blob/master/Packages/IconFontImageComponentIcon.png](https://github.com/EtheaDev/IconFontsImageList/blob/master/Packages/IconFontImageComponentIcon.png)

You can use the component linked to an IconFontsImageList, using "ImageIndex" property, or you can specify all the Icon properties.

## Properties
### With an ImageList:
* ImageList (TIconFontsImageList)
* ImageIndex

### Without an ImageList:
* FontName 
* FontColor
* Opacity (from 255 to 0: default 255)
* DisabledFactor (255 to 0: default 100)
* FontIconDec: Character value in decimal (stored into dfm)
* Character: Character value (not stored)
* FontIconHex: Character value in hexadecimal (not stored)
* Width
* Height
* IconName (optional)
* Stretch
* Center

Look how to use the component with the [Demo Project (VCL)](Demo-(VCL))