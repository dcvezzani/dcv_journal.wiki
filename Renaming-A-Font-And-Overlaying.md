I wanted to use two fonts, overlaying each other so I could get a white font with black outline.  Doing so makes the text pop when placed on a colored background.  The fonts originally came from two separate files, but when they are imported into Font Book, they are combined under the same name, with the secondary names respectively "Regular" and "Burn".  My browser can't distinguish between the two secondary names and instead, is fixed on the primary name, essentially randomly picking a font from one of the secondary names.

Snippet from a decompressed TTF font file: 

![pasted_image_6_14_16__6_25_am](https://cloud.githubusercontent.com/assets/218810/16044339/e595b918-31f8-11e6-95bc-35f71b92c59d.png)

To achieve more granular control, I first considered CSS configuration, but that produced no luck.  I did find, however, some instructions on how to use a command line, python script for uncompressing TTF files as TTX, creating a new primary name and then converting back to TTF again.  Once imported, I could then use both fonts in my browser.

Changing the font name: 

![change-font-name](https://cloud.githubusercontent.com/assets/218810/16044867/05ffa14e-31fb-11e6-9b4c-232241e6237c.gif)

_Note: Obviously, this is only significant for local development and rendering.  I'm using the browser to generate images that I will be using for an online card game._

* http://superuser.com/questions/608848/how-to-change-name-of-font#answer-694451
* http://www.fontgeek.net/blog/?p=343
