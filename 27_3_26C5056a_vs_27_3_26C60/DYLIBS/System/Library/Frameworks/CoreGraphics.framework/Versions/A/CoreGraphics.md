## CoreGraphics

> `/System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics`

```diff

 2050.2.3.0.0
-  __TEXT.__text: 0x54ffc4
+  __TEXT.__text: 0x550108
   __TEXT.__resolver_help: 0xd8
   __TEXT.__delay_helper: 0x1f4
   __TEXT.__objc_methlist: 0x4658
   __TEXT.__const: 0x1e2070
-  __TEXT.__cstring: 0x4920c
+  __TEXT.__cstring: 0x4930a
   __TEXT.__dlopen_cstrs: 0xd5
   __TEXT.__constg_swiftt: 0x1918
   __TEXT.__swift5_typeref: 0x1a76

   - /usr/lib/swift/libswift_Builtin_float.dylib
   Functions: 15289
   Symbols:   22478
-  CStrings:  12276
+  CStrings:  12282
 
Functions:
~ _convert_indexed : 5644 -> 5568
~ _CGPDFImageCreate : 1384 -> 1392
~ _create_mask : 472 -> 480
~ _CGPDFImageCreateInline : 1852 -> 1900
~ _create_smask : 800 -> 808
~ _get_pixel_ptr : 32 -> 20
~ _CGImageCreateCopyByApplyingSoftMask : 1204 -> 1464
~ _scan : 468 -> 484
~ _CGPDFShadingType6Init : 840 -> 904
CStrings:
+ "%s: vImageConvert_Planar1toPlanar8 failed"
+ "%s: vImagePermuteChannels_ARGB8888 failed"
+ "%s: vImageScale_Planar8 failed"
+ "CG-SEC-185803178: invalid function for type 6/7 shading (range dimension does not match color space)."
+ "Invalid image size"
+ "Invalid mask size"
```
