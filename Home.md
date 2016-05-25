# Welcome to the GTX Extractor wiki!

This wiki shows documentations of Gfx2 (.gtx) file format.  

=== File Header ===

The file header consists of 12 bytes:

{| class="wikitable"
|+ File Header
|-
! Offset
! Size
! Description
|-
| 0x00
| 4
| File identifier, always <tt>0x00 0x20 0xAF 0x30</tt>
|-
| 0x04
| 4
| Number of images. In MKW this is always 1 with one exception: <tt>savebanner.tpl</tt> has 2 images.
|-
| 0x08
| 4
| Offset of the Image Table, always 0x0c in MKW.
|}
