Informations of data to write.

### Parameters
**Adress** - long<br />
Adress where write data.<br />

**Endian** - EnumEndianType<br />
Endian type of the data :
* LittleEndian
* BigEndian

**Type** - EnumDataType<br />
Type of the data :
* Array8 : Array of bytes (8 bits).
* Array16 : Array of bytes (16 bits).
* Array32 : Array of bytes (32 bits).
* Array64 : Array of bytes (64 bits).
* U8 : unsigned byte (8 bits).
* U16 : unsigned 2 bytes (16 bits).
* U32 : unsigned 4 bytes (32 bits).
* U64 : unsigned 8 bytes (64 bits).
* Str : string

**Value** - object<br />
Value to write. The type depends on Type

### Example
    "DataParameters": {
      "Adress": 73680,
      "Endian": "BigEndian",
      "Type": "U8",
      "Value": 255
    }
