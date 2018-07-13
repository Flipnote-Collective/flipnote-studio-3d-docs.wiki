The KWZ format is used to store Flipnote animations. The body of the file is structured into sections where each starts with an 8-byte header, then the last 256 bytes is an SHA256 RSA-2048 signature over the whole file.

Variants of the format are also used for [folder icons](#folder-icons) and [comments](#comments).

#### Section Headers

| Type    | Details |
|:--------|:--------|
| char[4] | Section magic (only first 3 chars are used?) |
| uint32  | Section size (not including header) |

## Sections

### KFH (File Header)

| Offset | Type   | Details |
|:-------|:-------|:--------|
| 0x0    | uint32 | CRC32 checksum |
| 0x4    | uint32 | Creation timestamp |
| 0x8    | uint32 | Last edit timestamp |
| 0xC    | uint32 | App version? - seen as `0`, `1` or `3` so far |
| 0x10   | hex[10] | Root author ID | 
| 0x1A   | hex[10] | Parent author ID | 
| 0x24   | hex[10] | Current author ID | 
| 0x2E   | uint16[11] | Root author name |
| 0x44   | uint16[11] | Parent author name |
| 0x5A   | uint16[11] | Current author name |
| 0x70   | char[28] | Root filename |
| 0x8C   | char[28] | Parent filename |
| 0xA8   | char[28] | Current filename |
| 0xC4   | uint16 | Frame count |
| 0xC6   | uint16 | Thumbnail frame index |
| 0xC8   | uint16 | [Flags](#kfh-flags) |
| 0xCA   | uint8 | Frame speed |
| 0xCB   | uint8 | Layer visibility flags |

Timestamps are stored as the number of seconds since midnight 1 Jan 2000. 

Author names are null-padded UTF-16 LE strings, author IDs are usually displayed with dashes like `xxxx-xxxx-xxxx-xxxxxx` (using lowercase hex).
 
Filenames are base32-encoded using a custom character sequence of `cwmfjordvegbalksnthpyxquiz012345`. The decoded filename can be unpacked to get the author ID, creation timestamp and modified timestamp.

Starting at the lowest bit, layer visibility flags are in the order of Layer A, layer B, layer C. The bit will be set to `1` if the layer is invisible. 

#### KFH flags:

| Bit index (0 = lowest) | Details |
|:----------|:--------|
| 0 | Lock flag |
| 1 | Loop playback flag |
| 4 | Toolset flag |

#### Flipnote Playback Speeds:

| Value | Frames / Seconds |
|:------|:-----------------|
| 0     | 1 / 5 |
| 1     | 1 / 2 |
| 2     | 1 / 1 |
| 3     | 2 / 1 |
| 4     | 4 / 1 |
| 5     | 6 / 1 |
| 6     | 8 / 1 |
| 7     | 12 / 1 |
| 8     | 20 / 1 |
| 9     | 24 / 1 |
| 10    | 30 / 1 |

### KFH (Thumbnail)

This section starts with a CRC32 checksum followed by the Flipnote's thumbnail stored as JPEG image data. 
Thumbnails are 80px x 64px, with a black line at the bottom which is normally cropped when displayed in the app.

### KMC (Frame Data)

Starts with a CRC32 checksum followed by compressed frame data. Frames are stored in sequence, split into layer A, layer B, and layer C.

TODO: detail frame decompression

#### Frame data notes:

* Frame size is 320 x 240px (but under normal circumstances the outer edges can't be used since the app puts a border around the bottom screen).
* Each layer in a frame is divided into 1200 8x8 pixel tiles.
* After decompression, each layer is 0x9600 bytes long.
* One tile = 8 horizontal lines of 8 pixels.
* Each tile line is a uint16 offset or index into a table of all possible combinations of pixels that could be used in an 8-pixel line (yes, really). 
* Any frames that follow the first frame can be change-based.

### KMI (Frame Meta)

This section starts with a CRC32 checksum followed by a table of frame metadata. Each frame entry in the table is 28 bytes long:

#### Frame Meta Entry

| Type   | Details |
|:-------|---------|
| 4 bits | Diffing flags |
| 4 bits | Layer A color 1 |
| 4 bits | Layer A color 2 |
| 4 bits | Layer B color 1 |
| 4 bits | Layer B color 2 |
| 4 bits | Layer C color 1 |
| 4 bits | Layer C color 2 |
| uint16 | Layer A size |
| uint16 | Layer B size |
| uint16 | Layer C size |
| hex[10] | Frame author ID |
| uint8 | Layer A depth |
| uint8 | Layer B depth |
| uint8 | Layer C depth |
| uint8 | Sound flags |
| uint32 | Camera flag |

Layer depths range from 0 (nearest) to 6 (furthest). 

The camera flag is usually 0, but will be 0x0007 if the frame uses a photo.

Diffing flags are stored in the order of Layer A, layer B, layer C starting from the lowest bit. The bit will be set to `0` if the layer is based on the same layer from the previous frame.

Each color is stored as a palette index.

#### Palette 

| Index | Name	 | HEX color |
|:------|:-------|:----------|
| 0	| white	 | #ffffff   |
| 1     | black  | #141414   |
| 2     | red    | #ff1717   |
| 3     | yellow | #ffe600   |
| 4     | green  | #008232   |
| 5     | blue   | #06aeff   |
| 6     | transparent (paper only)   | #ffffff |

### KSN (Sound Data)

#### Sound Header

| Type   | Description |
|:-------|:------------|
| uint32 | [Flipnote speed](#flipnote-playback-speeds) when recorded |
| uint32 | BGM size |
| uint32 | Sound effect 1 (A) size |
| uint32 | Sound effect 2 (X) size |
| uint32 | Sound effect 3 (Y) size |
| uint32 | Sound effect 4 (up) size |
| uint32 | CRC32 checksum |

After the header, the audio tracks are stored in the order of BGM, SE1, SE2, SE3, and SE4. Audio data is mono-channel 4-bit ADPCM with nibbles flipped, sampled at 16364Hz (crystal clear output is still under investigation).

## Notes

### Comments

Flipnote Gallery World comments use a variant of the KWZ format with the extension `.kwc`. The only difference is that comments do not have KTN or KSN sections, and can only ever have 1 frame. Additionally, the diffing flag in the frame's meta entry is always `0x7`.

### Folder Icons

Icons used for SD card folders are also a variant of the KWZ format, which only use the KMC and KMI sections. 