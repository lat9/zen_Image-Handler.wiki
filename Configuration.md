This page contains information and, in most cases, sub-links regarding the configuration of IH<sup>5</sup>.

## Configuration :: Images
Image Handler<sup>5</sup> works out of the box. There's no need to configure anything if you are ok with the presets, but if you want to change the way IH deals with your images navigate to your Zen Cart admin's **Configuration :: Images** (after installation!).

If you are using _Fual Slimbox_ or _ColorBox for Zen Cart_ with IH<sup>5</sup>, be sure to read <span style="color: red;">this</span> section.

IH<sup>5</sup> creates images (based on your image settings) in the `bmz_cache` directory. It does not replace or modify the original images.  You can use the IH<sup>5</sup> admin-level image manager without using any of the storefront image-related features.

The IH installation adds settings to your admin's ***Configuration :: Images*** page, as shown below.
![IH Configuration](https://github.com/user-attachments/assets/b6834f2e-9815-4e33-b67b-5a24e1be4535)

You can tweak everything to your liking. The parameters are self explanatory and feature additional descriptions when you select them. These parameters enable you to tweak settings for:

- cache-file naming method
- preferred filetypes
- compression quality
- background color
- watermarking
- gravity for watermarking

The parameters to configure image dimensions have been enhanced to not only accept numerical values, but to accept parameters with an appended `!` which results in a force-canvas-size mode. Images are re-sized to fit and placed centered inside the fixed canvas instead of resizing the image to just one of the dimensions if it doesn't feature the same aspect ratio as the settings. 

That sounds too complicated? Trust me, it isn't. Just see for yourself: Configure a nice colored background and test both values with and without the appended `!`. Read more about it in this document's [Image Dimensions](https://github.com/lat9/zen_Image-Handler/wiki/Configuration#image-dimensions) section.

## Cache File-Naming Conventions
Starting with IH<sup>5</sup>, you can choose the naming convention used for re-sized files created by the image-handler, one of _Hashed_,  _Readable_ or _Mirrored_.

### Hashed
This is the convention used by image-handler versions prior to 4.3.4. The handler uses an MD5 hash to compress the resized file's original path, name and parameters to produce file names similar to `8240eb50da20af3ecec990d3e56099fa.image.50x40.gif` in the directory `bmz_cache\8`. It can be "very difficult" to determine which original file is associated with that resized file!.

If you are currently using an Image Handler version prior to 4.3.4, this naming-convention will be initially configured on your IH upgrade. Some stores use HTML `img` tags in their category and/or product descriptions that reference an image's "hashed" name and this default is set to ensure that downward compatibility.

### Readable
This is the convention introduced image-handler versions later than 4.3.3. The handler concatenates the original file's path, name and parameters to produce file names similar to `matrox-mg400-32mbgif.image.50x40` in the directory `bmz_cache\m`. It's a little easier to determine which original file is associated with that resized filename!

If you are performing an initial install or upgrading Image Handler from a version later than 4.3.3, this naming will be initially configured for your IH<sup>5</sup> installation.

### Mirrored
This is a convention introduced with image-handler version 5.1.9. The handler concatenates the original name and parameters to produce file names similar to  _Readable_.  The difference is that instead of storing the files under a single letter directory (the first character of the file name), The files are stored in a mirror of the original directory structure. This is useful if you have many images that start with the same letter allowing them to be spread through directories as the original files.

For example:
If you have a file called `matrox.gif` in the directory `images\Graphics\cards` You would create a file like `matrox-mg400-32mbgif.image.50x40.gif` in the directory `bmz_cache\Graphics\cards`.

### [Preferred Filetypes](c_filetypes.md)
### Compression Quality
You can specify the quality for rendering to jpg for small, medium and large images. This setting defaults to `85` for all three on a scale from 0 to 100 and is pretty good unless you need either extremely loss-less compression or extremely small images. Higher values result in better quality larger files (and possibly longer loading times for larger files).
### [Background Color](c_background.md)
### [Watermarking](c_watermark.md)
### [Image Dimensions](c_dimensions.md)