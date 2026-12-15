## CoreVideo

> `/System/Library/Frameworks/CoreVideo.framework/Versions/A/CoreVideo`

```diff

-780.2.0.0.0
-  __TEXT.__text: 0x7bc30
-  __TEXT.__cstring: 0x185c0
+784.1.0.0.0
+  __TEXT.__text: 0x7c104
+  __TEXT.__cstring: 0x189d0
   __TEXT.__objc_databytes: 0x483
   __TEXT.__const: 0x5f1a
   __TEXT.__oslogstring: 0x253

   - /usr/lib/swift/libswift_Builtin_float.dylib
   Functions: 3978
   Symbols:   4396
-  CStrings:  1278
+  CStrings:  1284
 
Functions:
~ _CVPixelBufferCreateWithBytes : 1484 -> 1800
~ _CVPixelBufferCreateWithPlanarBytes : 1964 -> 2884
CStrings:
+ "CVPixelBufferCreateWithPlanarBytes returning err %d because the planes span %u bytes which does not fit inside dataSize %u. Width %u, Height %u, planeWidth[0] %u, planeHeight[0] %u, planeBytesPerRow[0] %u, planeWidth[1] %u, planeHeight[1] %u, planeBytesPerRow[1] %u, pixel format %c%c%c%c"
+ "WARNING: CVPixelBufferCreateWithBytes bytesPerRow %u is too small for width %u (bytesPerElement %u, elementsPerBlock %u)."
+ "WARNING: CVPixelBufferCreateWithBytes pixel format %c%c%c%c is planar (%ld planes); use CVPixelBufferCreateWithPlanarBytes()."
+ "WARNING: CVPixelBufferCreateWithPlanarBytes planeBaseAddress %p + plane size %d overflows the address space for planeIndex %d."
+ "WARNING: CVPixelBufferCreateWithPlanarBytes planeHeight %d * planeBytesPerRow %d overflows for planeIndex %d."
+ "WARNING: CVPixelBufferCreateWithPlanarBytes planes %u do not fit inside dataPtr %p, dataPtr+dataSize (%u bytes)."
+ "WARNING: CVPixelBufferCreateWithPlanarBytes planes span %u bytes which does not fit inside dataSize %u. Width %u, Height %u, planeWidth[0] %u, planeHeight[0] %u, planeBytesPerRow[0] %u, planeWidth[1] %u, planeHeight[1] %u, planeBytesPerRow[1] %u, pixel format %c%c%c%c"
- "CVPixelBufferCreateWithPlanarBytes returning err %d because the planes span %d bytes which does not fit inside dataSize %d"
```
