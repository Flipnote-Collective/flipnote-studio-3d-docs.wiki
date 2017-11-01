# Overview

Flipnote (.kwz), Comments (.kwc), and Folder Icons (!.ico) all have very similar file structure. 

This documentation covers all of the section types found in these files, as many are shared between these formats. 

The last 0x100 bytes of these formats end in a SHA256 RSA-2048 checksum over the whole file.

## Section usage

|Magic|Description    |kwz|kwc|ico|
|:----|:--------------|:-:|:-:|:-:|
|KFH  |File Header| ✓ | ✓ |   |
|KIC  |ICon header    |   |   | ✓ |
|KTN  |ThumbNail      | ✓ |   |   |
|KMC  |Memo Color(?)  | ✓ | ✓ | ✓ |
|KMI  |Memo Info      | ✓ | ✓ | ✓ |
|KSN  |SouNd          | ✓ |   |   |

## Section Headers

Each section has its own header, these are 8 bytes long and follow the same structure:

|Offset|Length|Content         |Notes         |
|:-----|:-----|:---------------|:-------------|
|0     |4     |Magic           ||
|4     |4     |Section length  |Unsigned LE int, doesn't include length of the header|

## Section Documentation

Note that offsets are from the start of the section, so they include the 8-byte header. 

### KFH (File Header) section

|Offset|Length (Bytes) |Content            |Notes             |
|:-----|:-----|:------------------|:-----------------|
|0     |8     |Section header     |(See above)       |
|8     |4     |CRC32 of section contents (excludes header) | Big endian |
|12    |4     |Creation timestamp | Unsigned LE int, seconds since midnight Jan 1st, 2000 |
|16    |4     |Last Edit timestamp | " |
|20    |4     |Version (?)         | Unsigned LE int - seen as `0`, `1` or `3` so far|
|24    |10    |Root Creator Flipnote Studio ID | HEX, null byte at the end |
|34    |10    |Parent Creator Flipnote Studio ID | " |
|44    |10    |Current Creator Flipnote Studio ID | " |
|54    |22    |Root Creator Username | UTF-16 LE, null padded |
|76    |22    |Parent Creator Username | " |
|98    |22    |Current Creator Username | " |
|120   |28    |Root Filename           | Encoding specified [here]() |
|148   |28    |Parent Filename         | " |
|176   |28    |Current Filename        | " |
|204   |2     |Frame Count         | Unsigned LE int |
|206   |2     |Thumbnail Frame Index        | Unsigned LE int (begins at 0) |
|208   |2     |Various Flags       | TODO |
|210   |1     |Flipnote Speed      | Speeds [here](#flipnote-playback-speeds) |
|211   |1     |Layer Visibility Flags             | TODO |

### KIC (ICon header) section

This section is always seen empty (with a section length of 0)

### KTN (ThumbNail) section

|Offset|Length (Bytes) |Content            |Notes             |
|:-----|:-----|:------------------|:-----------------|
|0     |8     |Section header     |(See above)       |
|8     |4     |Unknown            |                  |
|12    |4     |JPG image data     |80px x 64px, there is a black border at the bottom |

### KMC (Memo Color) section

|Offset|Length (Bytes) |Content            |Notes             |
|:-----|:-----|:------------------|:-----------------|
|0     |8     |Section header     |(See above)       |
|8     |4     |Unknown value      | |
|12    |      |Frame Data         | Format unknown, notes below |

#### Frame data notes:

* Frame size is 320 x 240px (but under normal circumstances the outer edges cant be used, since the app puts a border around the bottom screen).
* Each layer in a frame is divided into 1200 8x8 pixel tiles.
* Layer data is compressed using an unknown method. According to @MrNbaYoh, `sub_222F0C` handles decompression.
* After decompression, each layer is 0x9600 bytes long.
* One tile = 8 horizontal lines of 8 pixels. Each tiles's data starts with its lowermost line.
* Each tile line is a uint16 offset or index into a table of all possible combinations of pixels that could be used in an 8-pixel line (yes, really). 
* Any frames that follow the first frame can alternatively be change-based. We don't know how this works yet.

### KMI (Memo Info) section

This section contains 28 bytes of data for each frame.
Offsets here are relative to the start of each frame's data.

|Offset|Length (Bytes) |Content         |Notes             |
|:-----|:--------------|:---------------|:-----------------|
|0     |4 bits         |Unknown         |Always seen as F, E, 8, 9 or 7|
|      |4 bits         |Paper color     |[Palette indices documented here](#kmc-pen-and-paper-color-palette)|
|      |4 bits         |Layer A color 1 |"|
|      |4 bits         |Layer A color 2 |"|
|      |4 bits         |Layer B color 1 |"|
|      |4 bits         |Layer B color 3 |"|
|      |4 bits         |Layer C color 1 |"|
|      |4 bits         |Layer C color 3 |"|
|4     |2              |Frame's Layer A size in KMC section |Unsigned LE int|
|6     |2              |Frame's Layer B size in KMC section |Unsigned LE int|
|8     |2              |Frame's Layer C size in KMC section |Unsigned LE int|
|10    |10             |Frame Author Flinote Studio ID ||
|20    |1              |Layer A 3D depth |Unsigned LE int|
|21    |1              |Layer B 3D depth |Unsigned LE int|
|22    |1              |Layer C 3D depth |Unsigned LE int|
|23    |1              |Sound effect flags ||
|24    |4              |Camera usage? Seems to be 0x0000 if not used, 0x0700 if used|

### KSN (SouNd) section

|Offset|Length (Bytes) |Content            |Notes             |
|:-----|:-----|:------------------|:-----------------|
|0     |8     |Section header     |(See above)       |
|8     |4     |Flipnote Speed when recorded |Speeds [documented here](#flipnote-playback-speeds) |
|12    |4     |BGM data length    |Unsigned LE int|
|16    |4     |Sound Effect 1(A) data length |Unsigned LE int|
|20    |4     |Sound Effect 2(X) data length |Unsigned LE int|
|24    |4     |Sound Effect 3(Y) data length |Unsigned LE int|
|28    |4     |Sound Effect 4(UP) data length |Unsigned LE int|
|32    |{BGM length}     |BGM data ||
|    |{Sound Effect 1 length}     |Sound Effect 1 data ||
|    |{Sound Effect 2 length}     |Sound Effect 2 data ||
|    |{Sound Effect 3 length}     |Sound Effect 3 data ||
|    |{Sound Effect 4 length}     |Sound Effect 4 data ||

## Notes

#### Flipnote Playback Speeds:
|In-App Number | Frames / Seconds |
|:-------------|:-----------------|
| 0 | 1 / 5 |
| 1 | 1 / 2 |
| 2 | 1 / 1 |
| 3 | 2 / 1 |
| 4 | 4 / 1 |
| 5 | 6 / 1 |
| 6 | 8 / 1 |
| 7 | 12 / 1 |
| 8 | 20 / 1 |
| 9 | 24 / 1 |
| 10 | 30 / 1 |

### KMI pen and paper color palette:

| Index | Name | HEX Value |
|:------|:-----|:----------|
| 0 | white | #ffffff |
| 1 | black | #141414 |
| 2 | red   | #ff1717 |
| 3 | yellow| #ffe600 |
| 4 | green | #008232 |
| 5 | blue  | #06aeff |
| 6 (paper only) | transparent ||

### Filename encoding:

KWZ and KWC filenames are base32-encoded using a custom character sequence of `cwmfjordvegbalksnthpyxquiz012345`

After the filename has been decoded the resulting data can be unpacked to get:

|Offset|Length (Bytes) |Content            |
|:-----|:--------------|:------------------|
| 0    | 10            | Creator ID        |
| 10   | 8             | Creation Timestamp (signed int?) |
| 18   | 8             | Modified Timestamp (signed int?) |