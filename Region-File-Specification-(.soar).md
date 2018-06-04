.soar files are used to store the voxel data on disk.

# Version History
The versions are listed with their corresponding integer representation in the .soar file and
the date they were created. The version is not stored in the .soar file, instead it is stored 
in Region/version.dat. For instance, for Version 0, the version.dat would contain the single 4 byte integer 1000.

Version 0 = 1000 (3 Nov 2014)

# .soar Version 0 specification
**Endianness = Little Endian**

## Bytes 0-16383  
***Chunk Lookup Table***  
* Each Entry is 4 bytes.
* Each entry is a 4 byte int that represents the chunks sector offset. 0 indicates the chunk does not exist in the file. 1 corresponds to the first sector in the file, which is at byte 16384.

## Bytes 16384+
***Chunk Sectors***  
* Each sector has length 512
* Chunk sectors will contain the chunk data. Chunk data must begin at the beginning of a sector boundary, but can extend into multiple sectors.  

**Chunks**  

* Bytes 0-3 are compression type as integer. Combination of flags RLE = 0x1, ZLIB = 0x10.
* Bytes 4-7 are timestamp as integer.
* Bytes 8-11 are size of data in bytes.
* Bytes 12+ are a series of sections starting with 2 byte integer tags. All data in each tag section are compressed using the RLE if the flag is set unless otherwise specified. All data at Bytes 12+ are compressed
together using ZLIB if the flag is set.

**Tag Sections**  

> **0x1** = Voxel Data  
> * Block ID Data: Array of 2 byte integer block IDs. Uncompressed length = 32768 integers.  
> * Light Data: Array of 2 byte integer lamp light values. Uncompressed length = 32768 integers.  
> * Sunlight Data: Array of 1 byte integer sunlight values. Uncompressed length = 32768 integers.   
> * Tertiary Data: Array of 2 byte integer extra data values. Uncompressed length = 32768 integers.  