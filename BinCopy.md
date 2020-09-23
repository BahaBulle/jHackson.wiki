Copy binary data from stream to another.

### Parameters
**Name** - string<br />
Name of the action.

**Title** - string<br />
Text write on log when executing this action.

**Todo** - bool (true/false)<br />
Enabled or not this action.

**From** - int<br />
Id of the source memory stream.

**To** - int<br />
Id of the destination memory stream.

**Source** - [BufferParameters](BufferParameters)<br />
Informations of the source data.

**Destination** - [BufferParameters](BufferParameters)<br />
Informations of the destination data.

### Example
    {
      "Title": "Get data",
      "Todo": true,
      "Name": "BinCopy",
      "From": 1,
      "To": 2,
      "Source": {
        "AdressStart": 0,
        "Size": 1000
      },
      "Destination": {
        "AdressStart": 0,
        "Size": 1000
    }