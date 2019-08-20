Homegirl uses GIF files as fonts. Each character is stored as a frame and the character width is stored as the frame's duration in centiseconds.

[See example](https://raw.githubusercontent.com/poeticAndroid/homegirl/master/system_drive/fonts/Victoria.8b.gif)

Managing fonts
--------------
**`text.loadfont(filename): font`**  
Load a font and return it.

**`text.forgetfont(font)`**  
Forget about that font.

Printing text on the screen
---------------------------
These functions require that a [screen or other viewport](view) is created and active.

**`text.copymode([mode]): mode`**  
Get/set the [copy mode](image) regarding text. this is `2` by default.

**`text.draw(text, font, x, y): width, height`**  
Draw given text with given font at given spot and return the size of the text in pixels.
