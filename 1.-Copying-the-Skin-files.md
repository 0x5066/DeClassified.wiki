To even start you off, you'll first need to copy over the skin files from your skin, to the "skin" folder inside DeClassified.
It's very important to keep a copy of the DeClassified provided GENEX.BMP file as it gives you a clue on the Scrollbar Background image! (Something the Modern Skin engine requires, as it cannot reuse the individual pixels in GENEX.BMP for color definitions)

![image](https://user-images.githubusercontent.com/38136789/190882468-8ac8fa53-4760-44d4-8e72-7890a94907fb.png)

If you don't intend on providing WACUP specific assets, you can safely ignore the other images prefixed with _wacup, and you can uncomment `<script file="scripts/WACUPDetect.maki"/>` in skin.xml and append _nowacup to `<script file="scripts/eq_iso_mode.maki"/>` in eqmain.xml.

If you don't supply a eqmain_iso.bmp, you can entirely uncomment `<script file="scripts/eq_layers.maki"/>`

Once done, you can quickly check how things are, and if all was done correctly, you should have something like this (obviously differs in your skin and your own requirements):

![image](https://user-images.githubusercontent.com/38136789/190883015-9661856e-7d95-42d7-842d-d718a857581b.png)

Not too shabby, eh?

We're not done though!
There's lots still to do..