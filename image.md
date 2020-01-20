Homegirl and load and save frames from GIF animations. Each frame has its own palette (converted from 24 to 12 bit colors) and exposure duration. Since the screen can only show up to 256 colors at once, GIF files that depend on accumulating palettes will not work.

Creating and managing images
----------------------------
**`image.new(width, height, colorbits): img`**  
Create a blank image with given width, height and [colorbits](view) and return it.

**`image.load(filename[, maxframes]): img[]`**  
Read a GIF file and return a table of its frames.

**`image.save(filename, img[]): success`**  
Write a given table of images to a GIF file and return `true` if succesful.

**`image.size(img): width, height`**  
Get the width and height of a given image.

**`image.colordepth(img): colorbits`**  
Get the number of colorbits per pixel of a given image.

**`image.forget(img)`**  
Erase image from memory.


Manipulating images
-------------------
**`image.duration(img[, milliseconds]): milliseconds`**  
Get/set the exposure time of a given image.

**`image.pixel(img, x, y[, color]): color`**  
Get/set the color of a given pixel in a given image.

**`image.palette(img, color[, red, green, blue]): red, green, blue`**  
Get/set the RGB values of a given color index. Each value can range from 0 to 15.

**`image.bgcolor(img[, color]): color`**  
Get/set the current background color of a given image.


Drawing images
--------------
These functions require that a [screen or other viewport](view) is created and active.

**`image.copymode([mode]): mode`**  
Get/set the current copy mode of the active viewport.

Mode | Name | Effect
-----|------|-------
0 | replace | copy all pixels  
1 | matte   | copy all but background pixels  
2 | color   | draw all but background pixels in foreground color
3 | xor     | XOR source pixels to destination pixels
4 | min     | lowest color index of source and destination apply
5 | max     | highest color index of source and destination apply
6 | add     | sum of source and destination apply
7 | matchReplace | copy all pixels, matching the source color to the nearest in the palette  
8 | matchMatte   | copy all but background pixels, matching the source color to the nearest in the palette  
9 | averageColor | average source and destination color  
10 | darkerColor | darker of source and destination color  
11 | lighterColor | lighter of source and destination color  


**`image.tri(img, x1,y1, x2,y2, x3,y3, imgx1,imgy1, imgx2,imgy2, imgx3,imgy3)`**  
Draw a given triangular portion of given image to a given triangular spot on the active viewport.

**`image.draw(img, x, y, imgx, imgy, width, height[, imgwidth, imgheight])`**  
Draw a given rectangular portion of given image to a given rectangular spot on the active viewport.

**`image.copy(img, x, y, imgx, imgy, width, height)`**  
Copy a given portion of the active viewport to a given spot on given image. (Copy mode will always be 0 here.)

**`image.usepalette(img)`**  
Copy the palette from a given image to the active screen. This only works if a screen is active.

**`image.copypalette(img)`**  
Copy the palette from the active screen to given image.

**`image.busypointer(img, Xoffset, Yoffset)`**  
Set the given image as busy pointer. Color palette works the same as with `image.pointer`.

**`image.pointer(img, Xoffset, Yoffset)`**  
Set the given image as mouse pointer for the active viewport. Only 4 color images are supported and the colors are automatically assigned to the following:

Index | Color
------|------
0 | transparent
1 | darkest color in the palette
2 | lightest color in the palette
3 | most saturated color in the palette
