## Finding the flags

The list of locations a user can select from is available in `modules/user/src/main/Flags.scala` The 'flag code' corresponds to 24×24 px images of flags, all stored under `public/flags`.

We use flags from [GoSquared's Flag Icon Set](https://github.com/gosquared/flags), in the _shiny_ style.

## Adding new flags

GoSquared's flag icon set has not been updated in many years. If you want to add a flag which follows this style, you can follow this reverse-engineered process for approximating GoSquared's style.

<details>
<summary>Pre-requisites</summary>
This guide uses the following software:

* [Inkscape](https://inkscape.org/) to edit SVG
* [GIMP](https://www.gimp.org/) to resize and edit PNG
* [ImageMagick](https://imagemagick.org/) to apply the shiny overlay
* [oxipng](https://github.com/oxipng/oxipng) to optimise the resulting PNG.

</details>

<details open>
<summary>How to generate a flag step-by-step</summary>

1. Get a high-quality copy of the flag, ideally in SVG. Wikimedia Commons has many of them and usually in the public domain. If they are in the public domain, you do not need to add attributions in the credit.
2. Edit the SVG using Inkscape:
     1. Go to Transform -> Scale and change the height to 106.25%.
<br>If there are any graphic elements on top of the flag like insignia, please scale them separately, increasing both width and height for those to 106.25% also. Re-arrange as needed afterwards
     2. Go to File -> Document Properties... and select 'Resize to content'
     3. Save the SVG 
3. Convert SVG to PNG at a high size (this can be done from within Inkscape)
4. Edit PNG using GIMP:
    1. Using scale tool, scale down to 22×16 px, again using 'Linear' interpolation, and Clipping set to 'Crop with aspect'
    2. Select Image -> Crop to content
    3. Go Image -> Canvas size and set to 24×24 px. Click 'Centre' on the flag, and then 'Resize'
    4. Save the PNG (using the 'Export' or 'Overwrite' functions under the _File_ menu)
5. Get the 24 px shiny overlay from GoSquared: https://github.com/gosquared/flags/tree/master/src/overlays/normal
6. Apply the overlay: Run `magick composite 24.png YOUR_FLAG_NAME.png FINAL_FLAG_NAME.png` to apply shiny overlay onto your flag
7. Optimise the PNG: Run `oxipng -o max` on the final output to make it as small as possible.

</details>