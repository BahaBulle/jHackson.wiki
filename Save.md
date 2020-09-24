Save a memory stream in a [FileFormat](FileFormat) file.

### Parameters
**Name** - string<br />
Name of the action.

**Title** - string<br />
Text write on log when executing this action.

**Todo** - bool (true/false)<br />
Enabled or not this action.

**From** - int<br />
Id of the source memory stream.

**FileName** - string<br />
Full path of the destination file.

**Format** - string<br />
[FileFormat](FileFormat) of the destination file.

**Source** - [BufferParameters](BufferParameters)<br />
Informations of the source data.

**ImageParameters** - [ImageParameters](ImageParameters)<br />
Informations of the image.

### Examples
    {
      "Title": "Save binary file on disk",
      "Name": "Save",
      "FileName": "SaveBin.bin",
      "From": 1,
      "Format": "Bin",
      "Todo": false
    }

    {
      "Title": "Save BMP file on disk",
      "Name": "Save",
      "FileName": "SaveBmp.bmp",
      "From": 1,
      "Format": "Bmp",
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
      },
      "Todo": true
    }
