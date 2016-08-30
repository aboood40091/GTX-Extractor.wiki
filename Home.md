# Welcome to the GTX Extractor wiki!
This wiki shows documentations of Gfx2 (.gtx) file format.  
  
# File Header
The file header consists of 32 bytes:  
_______________________________________________________________________________________________  
Offset: 0x00  
Size: 4  
Description: Magic number, always <tt>0x47 0x66 0x78 0x32</tt> (Gfx2)  
_______________________________________________________________________________________________  
Offset: 0x04  
Size: 4  
Description: Size of header in bytes - must match exactly, or header (and hence file) is unreadable, always <tt>0x20</tt>  
_______________________________________________________________________________________________  
Offset: 0x08  
Size: 4  
Description: Major version number - must match exactly or header is unreadable, always <tt>0x07</tt> in NSMBU  
_______________________________________________________________________________________________  
Offset: 0x0C  
Size: 4  
Description: Minor version number - will warn if lower, always <tt>0x01</tt> in NSMBU  
_______________________________________________________________________________________________  
Offset: 0x10  
Size: 4  
Description: GPU version for which this file is designed for, cast to u32 (file is GPU dependent after all), always <tt>0x02</tt> in NSMBU  
_______________________________________________________________________________________________  
Offset: 0x14  
Size: 4  
Description: Align mode of this file, always <tt>0x01</tt> in NSMBU  
_______________________________________________________________________________________________  
Offset: 0x18  
Size: 4  
Description: Padding, always <tt>0x00</tt>  
_______________________________________________________________________________________________  
Offset: 0x1C  
Size: 4  
Description: Padding, always <tt>0x00</tt>  
_______________________________________________________________________________________________  
  
# Block Header
The block header directly follows the file header, it consists of 32 bytes:  
_______________________________________________________________________________________________  
Offset: 0x00  
Size: 4  
Description: Magic number for block headers, always <tt>0x42 0x4C 0x4B 0x7B</tt> (BLK{)  
_______________________________________________________________________________________________  
Offset: 0x04  
Size: 4  
Description: Size of block header in bytes, always <tt>0x20</tt>  
_______________________________________________________________________________________________  
Offset: 0x08  
Size: 4  
Description: Major version number - must match exactly or this block is unreadable, always <tt>0x01</tt> in NSMBU  
_______________________________________________________________________________________________  
Offset: 0x0C  
Size: 4  
Description: Minor version number - will warn if lower, always <tt>0x00</tt> in NSMBU  
_______________________________________________________________________________________________  
Offset: 0x10  
Size: 4  
Description: Block type, it determines the type of the following data 
_______________________________________________________________________________________________  
Offset: 0x14  
Size: 4  
Description: Size of the following data block, in bytes, always <tt>0x9C</tt> if the block type is <tt>0x0B</tt>  
_______________________________________________________________________________________________  
Offset: 0x18  
Size: 4  
Description: A unique identifier for this block, allowing it to be referenced by other blocks, always <tt>0x00</tt>  
_______________________________________________________________________________________________  
Offset: 0x1C  
Size: 4  
Description: An incrementing index for each instance of a given type, always <tt>0x00</tt>  
_______________________________________________________________________________________________  
  
# Image info
The image info directly follows the block header that has a block type <tt>0x0B</tt>:  
_______________________________________________________________________________________________  
Offset: 0x00  
Type: Unknow  
Size: 4 bytes  
Description: Dimension  
_______________________________________________________________________________________________  
Offset: 0x04  
Type: u32  
Size: 4 bytes  
Description: Width  
_______________________________________________________________________________________________  
Offset: 0x08  
Type: u32  
Size: 4 bytes  
Description: Height  
_______________________________________________________________________________________________  
Offset: 0x0C  
Type: u32  
Size: 4 bytes  
Description: Depth  
_______________________________________________________________________________________________  
Offset: 0x10  
Type: u32  
Size: 4 bytes  
Description: Number of Mips  
_______________________________________________________________________________________________  
Offset: 0x14  
Type: Unknown  
Size: 4 bytes  
Description: Format  
_______________________________________________________________________________________________  
Offset: 0x18  
Type: Unknown  
Size: 4 bytes  
Description: AA Mode  
_______________________________________________________________________________________________  
Offset: 0x1C  
Type: Unknown  
Size: 4 bytes  
Description: Use of this file (texture, shader, etc...)  
_______________________________________________________________________________________________  
Offset: 0x20  
Type: u32  
Description: Image size  
_______________________________________________________________________________________________  
Offset: 0x24  
Type: u32  
Size: 4 bytes  
Description: Image Pointer  
_______________________________________________________________________________________________  
Offset: 0x28  
Type: u32  
Size: 4 bytes  
Description: Mip size  
_______________________________________________________________________________________________  
Offset: 0x2C  
Type: u32  
Size: 4 bytes  
Description: Mip Pointer  
_______________________________________________________________________________________________  
Offset: 0x30  
Type: Unknown  
Size: 4 bytes  
Description: Tile mode  
_______________________________________________________________________________________________  
Offset: 0x34  
Type: u32  
Size: 4 bytes  
Description: Swizzle  
_______________________________________________________________________________________________  
Offset: 0x38  
Type: u32  
Size: 4 bytes  
Description: Alignment  
_______________________________________________________________________________________________  
Offset: 0x3C  
Type: u32  
Size: 4 bytes  
Description: Pitch  
_______________________________________________________________________________________________  
Offset: 0x40  
Type: u32  
Size: 13 bytes  
Description: Mip Offset  
_______________________________________________________________________________________________  
  
# Image data
The (swizzled) image data directly follows the block header that has a block type <tt>0x0C</tt>  
  
# Image mipmaps
The (swizzled) image mipmap data directly follows the block header that has a block type <tt>0x0D</tt>  
  
# Image Formats
WIP, coming soon.