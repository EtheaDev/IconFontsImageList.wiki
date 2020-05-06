# Usage of the FMX components

In FMX there are two components: IconFontsImage and IconFontsImageList.

The IconFontsImageList component is very easy to use.

Before using it, remember to install the WebFont that contains the icons to use. Look at those ones for example:

[material-design-icons](https://materialdesignicons.com)

[segoe-ui-symbol-font](https://docs.microsoft.com/it-it/windows/uwp/design/style/segoe-ui-symbol-font)

Drop the component into your Form or Datamodule, and define the size of the Icons in pixel, the FontName, the FontColor IconName. You can also specify the Opacity. 

Then fill the IconFontsItems collection with the characters used to build the Icons into the ImageList. If you don't specify FontName, FontColor, MaskColor the Icons will be generated using the default values of the IconFontsImageList. The 

You easily do that also with * [The Advanced Component Editor](Component-Editor-(FMX)).

Notice that no bitmaps are stored into dfm but only the definitions to build them:

```pascal
  object IconFontsImageList: TIconFontsImageList
    Source = <
      item
        MultiResBitmap.Height = 64
        MultiResBitmap.Width = 64
        MultiResBitmap.LoadSize = 0
        MultiResBitmap = <
          item
            Size = 120
          end>
        IconName = 'mdi-account'
        FontName = 'Material Design Icons'
        FontIconDec = 61444
        Opacity = 1.000000000000000000
      end
      item
        MultiResBitmap = <
          item
            Size = 96
          end>
        IconName = 'Login'
        FontName = 'Material Design Icons'
        FontIconDec = 61445
        FontColor = claRed
        Opacity = 1.000000000000000000
      end
      item
        MultiResBitmap = <
          item
            Size = 297
          end>
        IconName = 'User'
        FontName = 'Material Design Icons'
        FontIconDec = 61448
        Opacity = 1.000000000000000000
      end>
    Destination = <
      item
        Layers = <
          item
            Name = 'mdi-account'
            SourceRect.Right = 120.000000000000000000
            SourceRect.Bottom = 120.000000000000000000
          end>
      end
      item
        Layers = <
          item
            Name = 'Login'
            SourceRect.Right = 96.000000000000000000
            SourceRect.Bottom = 96.000000000000000000
          end>
      end
      item
        Layers = <
          item
            Name = 'User'
            SourceRect.Right = 297.000000000000000000
            SourceRect.Bottom = 297.000000000000000000
          end>
      end>
    FontName = 'Material Design Icons'
    FontColor = claBlack
    Opacity = 1.000000000000000000
    Left = 208
    Top = 144
  end
```
Notice than the "Login" Icon uses a specific color.

In the [Demo](Demo-(FMX)) supplied you can see the features in action...

Discover the [component properties and methods here](Overview-(FMX))