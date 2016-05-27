# Welcome to the GTX Extractor wiki!
This wiki shows documentations of Gfx2 (.gtx) file format.  
  
# File Header
The file header consists of 32 bytes:  
_______________________________________________________________________________________________  
Offset: 0x00  
Size: 4  
Description: File identifier, always <tt>0x47 0x66 0x78 0x32</tt> (Gfx2)  
_______________________________________________________________________________________________  
Offset: 0x04  
Size: 4  
Description: Unknown, always <tt>0x20</tt> in NSMBU  
_______________________________________________________________________________________________  
Offset: 0x08  
Size: 4  
Description: Unknown, always <tt>0x07</tt> in NSMBU  
_______________________________________________________________________________________________  
Offset: 0x0C  
Size: 4  
Description: Unknown, always <tt>0x01</tt> in NSMBU  
_______________________________________________________________________________________________  
Offset: 0x10  
Size: 4  
Description: Unknown, always <tt>0x02</tt> in NSMBU  
_______________________________________________________________________________________________  
Offset: 0x14  
Size: 4  
Description: Unknown, always <tt>0x01</tt> in NSMBU  
_______________________________________________________________________________________________  
Offset: 0x18  
Size: 4  
Description: Padding, always <tt>0x00</tt> in NSMBU  
_______________________________________________________________________________________________  
Offset: 0x1C  
Size: 4  
Description: Padding, always <tt>0x00</tt> in NSMBU  
_______________________________________________________________________________________________  
  
# Image Header
The image header usually follows, after padding to the nearest 0x20 bytes., it consists of 32 bytes:  
  
_______________________________________________________________________________________________  
Offset: 0x00  
Size: 4  
Description: File identifier, always <tt>0x42 0x4C 0x4B 0x7B</tt> (BLK{)  
_______________________________________________________________________________________________  
Offset: 0x04  
Size: 4  
Description: Unknown, always <tt>0x20</tt> in NSMBU  
_______________________________________________________________________________________________  
Offset: 0x08  
Size: 4  
Description: Unknown, always <tt>0x01</tt> in NSMBU  
_______________________________________________________________________________________________  
Offset: 0x0C  
Size: 4  
Description: Padding?, always <tt>0x00</tt> in NSMBU  
_______________________________________________________________________________________________  
Offset: 0x10  
Size: 4  
Description: Unknown, always <tt>0x0B</tt> in NSMBU  
_______________________________________________________________________________________________  
Offset: 0x14  
Size: 4  
Description: Size of data, always <tt>0x9C</tt> in NSMBU  
_______________________________________________________________________________________________  
Offset: 0x18  
Size: 4  
Description: Padding, always <tt>0x00</tt> in NSMBU  
_______________________________________________________________________________________________  
Offset: 0x1C  
Size: 4  
Description: Padding, always <tt>0x00</tt> in NSMBU  
_______________________________________________________________________________________________