Informations of the image.

### Parameters
**Format** - string<br />
[ImageFormat](ImageFormat) of the image.<br />

**Height** - int<br />
Height of the image in pixels.

**Width** - int<br />
Width of the image in pixels.

**TileHeight** - int<br />
Height of a tile in pixels.

**TileWidth** - int<br />
Width of a tile in pixels.

**Palette** - array of RGBA colors<br />
Colors to use in the image.

### Example
    "ImageParameters": {
      "Width": 128,
      "Height": 96,
      "Format": "2BPP GB",
      "TileHeight": 8,
      "TileWidth": 8,
      "Palette": [
        {
          "Alpha": 255,
          "Red": 0,
          "Green": 0,
          "Blue": 0
        },
        {
          "Alpha": 255,
          "Red": 8,
          "Green": 82,
          "Blue": 66
        },
        {
          "Alpha": 255,
          "Red": 90,
          "Green": 140,
          "Blue": 255
        },
        {
          "Alpha": 255,
          "Red": 239,
          "Green": 239,
          "Blue": 239
        }
      ]
    }
