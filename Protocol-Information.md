An overiew of the ArchLord protocol.

First we will discuss the packet header in a generalized high level.
The packet header has this structure


```
struct
{
    UInt8	GuardByte;
    UInt16 	PacketSize;
    UInt16	PacketType;
    UInt32 	SessionID;
    UInt32	Timestamp;
    UInt8	PacketFlags[FlagLength];
}
```

The GuardByte will always be D6, this is the international designation for this byte.

The PacketSize is the size of the packet taking the header size into account.

The PacketType is the Opcode for the protocol. This is a "main" Opcode, each internal system wil have a singular byte associated with it. They set it up to be 2 bytes as a future proof, however they never ended up utilizing the entire space, and so we only use the first byte. The PacketType tells us all the field information for the packet.

The SessionID is a packet identifier for the server so it knows who is talking to it.

The Timestamp is what it sounds like, just a packet timestamp.

The PacketFlags define the actual structure of the packet. Packets are read in by a bitwise AND, and if it is 1 then we have a field there and must handle it. PacketFlags are a "variable" length, and are predefined based on it's PacketType. Potential sizes are 1 byte, 2 bytes, and 4 bytes.

Now for a little bit of extra informtion related to the packet fields.

Packets have non-structure predefined field information that contains both a type and a size. An example of this is as follows,

```
typeMap[Alef::AGPMSTARTUPENCRYPTION_PACKET_TYPE] = buildTypeVec({ Alef::INT8, Alef::MEMORY_BLOCK });
sizeMap[Alef::AGPMSTARTUPENCRYPTION_PACKET_TYPE] = buildSizeVec({ 1, 1 });
```
Potential Types can be one of the following, 

```
enum AlefType
{
	CHAR, // 0
	INT8, // 1
	UINT8, // 2
	INT16, // 3
	UINT16, // 4
	INT32, // 5
	UINT32, // 6
	INT64, // 7
	UINT64, // 8
	FLOAT, // 9
	VEC3F, // 0xa (10)
	MATRIX, // 0xb (11)
	PACKET, // 0xc (12)
	MEMORY_BLOCK, // 0xd (13)
	POS_BASEMETER, // 0xe (14)
	WCHAR, // 0xf (15)
	MAX, // 0x10 (16)
};
```

The sizes define how many of the types are contained within the singular field. 

The protocol supports packets within packets, however these packets have no type associated with them but do have a predefined flaglength, so they must be handled accordingly. We handle these internally as a "minipacket" and as such have no type associated with them, so in order for the emulator to know how to deal with them we give them a defined internal type.