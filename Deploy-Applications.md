## Deploy Applications

Those components needs Fonts installed into your OS to correct manage the icons, so remember to Deploy the correct fonts that you used in development, when you distribute your app.

There are different strategies about deploying Fonts, based on the deployment platform: look at

  * [Deploy VCL](Deploy-VCL)
  * [Deploy FMX/Mobile](Deploy-FMX)

The Demos uses the **Material Design Icons Desktop.ttf** Font file: you must install this file to run the Demos.

**PREVIEW**

In the same folder you can find a very useful preview of the icons present in the font opening the **cheatsheet.html** file.

![https://github.com/EtheaDev/IconFontsImageList/blob/master/Demo/Images/MaterialDesignIconsDesktopPreview.jpg](https://github.com/EtheaDev/IconFontsImageList/blob/master/Demo/Images/MaterialDesignIconsDesktopPreview.jpg)

**WARNING:**

Notice that the last release of this file is available in the project: [https://github.com/Templarian/MaterialDesign-Font](https://github.com/Templarian/MaterialDesign-Font) and it's always aligned with the Web-Font, but had a different filename. In our project we renamed the "filename" with the same "font name", necessary to Deploy FMX apps.

Old Demos before 1.8 VCL and 1.3 (FMX) uses and old file named "materialdesingicons-webfont.ttf" that is deprecated because the mapping from Char to Icons is changed into original project.

It is recommended to upgrade your application to use the new file provided!