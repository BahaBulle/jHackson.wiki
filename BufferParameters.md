Informations of the memory stream.

Only one of AdressEnd or Size is necessary.

### Parameters
**AdressStart** - long<br />
Start adress of data in the memory stream.<br />
0 if not specified.

**AdressEnd** - long<br />
End adress of data in the memory stream.<br />
AdressStart + Size if not specified.

**Size** - long<br />
Size of data in the memory stream.<br />
AdressEnd - AdressStart if not specified.

### Example
    "Source": {
      "AdressStart": 0,
      "AdressEnd": 4096,
      "Size": 4096
    }
