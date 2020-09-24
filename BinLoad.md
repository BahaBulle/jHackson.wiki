Load a binary file in memory stream.

### Parameters
**Name** - string<br />
Name of the action.

**Title** - string<br />
Text write on log when executing this action.

**Todo** - bool (true/false)<br />
Enabled or not this action.

**Filename** - string<br />
Full path of the file to load in memory stream.

**To** - int<br />
Id of the destination memory stream.

### Example
    {
      "Title": "Load a file",
      "Name": "BinLoad",
      "FileName": "BinLoad.bin",
      "To": 1,
      "Todo": true
    }
