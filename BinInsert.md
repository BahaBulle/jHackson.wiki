Insert data in a memory stream.

### Parameters
**Name** - string<br />
Name of the action.

**Title** - string<br />
Text write on log when executing this action.

**Todo** - bool (true/false)<br />
Enabled or not this action.

**To** - int<br />
Id of the destination memory stream.

**DataParameters** - array of [DataParameters](DataParameters)<br />
Informations of the data to insert.

### Example
    {
      "Title": "Insert value",
      "Name": "BinInsert",
      "To": 1,
      "Todo": true,
      "DataParameters": {
        "Adress": 73680,
        "Endian": "BigEndian",
        "Type": "U8",
        "Value": 255
      }
    }
