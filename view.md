The display system of Homegirl consists of a tree of viewports. The top level of viewports are screens which are layered on top of each other. Each screen be configured in different screen modes and color depths and can have their own tree of viewports which inherit the pixel resolution and colors of the screen.

The first screen created since console startup will become the main screen. Any program can create viewports (to make windows) on the main screen. With the right permission, programs can also manage the main screen by passing `nil` as the `view` parameter in most of these functions.

Creating and removing viewports
-------------------------------
**`view.newscreen(mode, colorbits): view`**  
Create a new screen in given screen mode and colorbits, make it active and return it. The number of colors will be 2 raised to the power of `colorbits`.

Mode | Width | Height | | Mode | Width | Height
-----|-------|--------|-|------|-------|-------
   0 |    80 |     45 | |   16 |    80 |    60
   1 |   160 |     45 | |   17 |   160 |    60
   2 |   320 |     45 | |   18 |   320 |    60
   3 |   640 |     45 | |   19 |   640 |    60
   4 |    80 |     90 | |   20 |    80 |   120
   5 |   160 |     90 | |   21 |   160 |   120
   6 |   320 |     90 | |   22 |   320 |   120
   7 |   640 |     90 | |   23 |   640 |   120
   8 |    80 |    180 | |   24 |    80 |   240
   9 |   160 |    180 | |   25 |   160 |   240
  10 |   320 |    180 | |   26 |   320 |   240
  11 |   640 |    180 | |   27 |   640 |   240
  12 |    80 |    360 | |   28 |    80 |   480
  13 |   160 |    360 | |   29 |   160 |   480
  14 |   320 |    360 | |   30 |   320 |   480
  15 |   640 |    360 | |   31 |   640 |   480

**`view.new(parentview, left, top, width, height): view`**  
Create a new subviewport to given parent viewport, make it active and return it. If `parentview` is `nil`, then the viewport will be created on the main screen.

**`view.remove(view)`**  
Remove and forget about given viewport.

Managing viewports
------------------
**`view.screenmode(view[, mode, colorbits]): mode, colorbits`**  
If given viewport is a screen, this will get/set its screen mode and colorbits.

**`view.active([view]): view`**  
Get/set the currently active viewport.

**`view.position(view[, left, top]): left, top`**  
Get/set the position of given viewport.

**`view.size(view[, width, height]): width, height`**  
Get/set the size of given viewport.

**`view.visible(view[, isvisible]): isvisible`**  
Get/set whether given viewport is visible.

**`view.focused(view[, isfocused]): isfocused`**  
Get/set whether given viewport has input focus.

**`view.zindex(view[, index]): index`**  
Get/set the z-index of given viewport. `0` sends the viewport to the back of its parent. `-1` brings it to the front.

**`view.children(view): views[]`**  
Get all sub-viewports of given viewport.

**`view.owner(view): programname`**  
Get the programname of the program that created the given viewport.

**`view.attribute(view, name[, value]): value`**  
Get/set a given attribute of a given viewport.
