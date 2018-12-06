Making bCodes involves first creating and then printing bCode images. The size of the printed bCodes depends on the `bcode_maker.jar` parameter settings and the resolution of your printer. The formula for calculating the bCode side length in mm is `(square.side.length * 12 + padding * 2) / printer_resolution * 25.4`.

For example, if your printer has a resolution of 800 dpi and you use a `square.side.length` of 5 pixels and a `padding` of 2 pixels, your bCodes will have a side length of 2.032 mm. To make such bCodes, run

```shell
java -jar bcode_maker.jar square.side.length=5 padding=2 bcode.file=bcodes.png
```

This will create an image named [bcodes.png](bcodes.png). Printing this image will result in a sheet of bCodes, which can be cut out and attached to bees, ants, or other small insects.