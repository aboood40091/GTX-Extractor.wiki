# Welcome to the GTX Extractor wiki!

This wiki shows documentations of Gfx2 (.gtx) file format.  

# File Header

The file header consists of 12 bytes:  
________________________________________________________________________  
| Offset | Size | Description                                          |  
|----------------------------------------------------------------------|  
| 0x00   |  4   | File identifier, always <tt>0x47 0x66 0x78 0x32</tt> |  
|----------------------------------------------------------------------|  
| 0x04   |  4   | Unknown, always <tt>0x20</tt> in NSMBU               |  
________________________________________________________________________  