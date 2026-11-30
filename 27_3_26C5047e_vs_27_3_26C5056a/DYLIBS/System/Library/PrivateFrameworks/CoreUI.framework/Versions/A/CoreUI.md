## CoreUI

> `/System/Library/PrivateFrameworks/CoreUI.framework/Versions/A/CoreUI`

```diff

-1011.4.0.0.0
-  __TEXT.__text: 0x125fac
+1011.5.0.0.0
+  __TEXT.__text: 0x126194
   __TEXT.__delay_stubs: 0x140
   __TEXT.__delay_helper: 0xa4
   __TEXT.__objc_methlist: 0xb618
   __TEXT.__const: 0xa858
   __TEXT.__gcc_except_tab: 0x30bc
-  __TEXT.__cstring: 0x2c1c2
+  __TEXT.__cstring: 0x2c372
   __TEXT.__oslogstring: 0x250
   __TEXT.__swift5_typeref: 0x3b0
   __TEXT.__swift5_capture: 0x168

   __TEXT.__swift5_mpenum: 0x18
   __TEXT.__swift5_proto: 0x20
   __TEXT.__swift5_types: 0x5c
-  __TEXT.__unwind_info: 0x5c78
+  __TEXT.__unwind_info: 0x5c80
   __TEXT.__eh_frame: 0x120
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 6745
-  Symbols:   13909
-  CStrings:  6234
+  Functions: 6747
+  Symbols:   13913
+  CStrings:  6239
 
Symbols:
+ GCC_except_table101
+ GCC_except_table104
+ ___CSIBitmapIsInsideData
+ ___blockFormatForASTCBlockSize
Functions:
~ -[_CSIRenditionBlockData expandCSIBitmapData:fromSlice:makeReadOnly:] : 1716 -> 1720
~ ___csiCopyImageTextureDataWithOptions : 560 -> 572
~ _CUIExpandATECompressedDataIntoBuffer : 1196 -> 1112
+ ___blockFormatForASTCBlockSize
~ _CUIATECompressedDataFromBuffer : 1188 -> 1296
~ -[_CUIThemeTextureImageRendition _initWithCSIHeader:version:] : 800 -> 892
+ ___CSIBitmapIsInsideData
~ -[_CUIThemePixelRendition _initWithCSIHeader:version:] : 3180 -> 3196
~ ___csiTextureDataLockData : 56 -> 80
CStrings:
+ "CFDataRef CUIATECompressedDataFromBuffer(const u_int8_t *, int, uint32_t *, uint32_t *, uint32_t *, uint32_t *, uint32_t *, CFBooleanRef *, u_int32_t)"
+ "CoreUI: %s buffer (%u bytes) is too small for the ATE data header"
+ "CoreUI: %s declared sizes (compressed %u, uncompressed %u) do not fit in the buffer (%zu bytes)"
+ "CoreUI: %s embedded image width (%u) exceeds allocated buffer (%zu rowbytes)"
+ "CoreUI: CSI image index %u (offset %u) or its data is outside the rendition data: '%@'"
+ "CoreUI: CSI image index %u or its data is outside the rendition data: '%@'"
+ "_Bool CUIExpandATECompressedDataIntoBuffer(const u_int8_t *, _Bool, u_int8_t *, enum CSIPixelFormat, size_t, u_int32_t, u_int32_t)"
- "CFDataRef CUIATECompressedDataFromBuffer(const u_int8_t *, int, uint32_t *, uint32_t *, uint32_t *, uint32_t *, uint32_t *, CFBooleanRef *)"
- "_Bool CUIExpandATECompressedDataIntoBuffer(const u_int8_t *, _Bool, u_int8_t *, enum CSIPixelFormat, size_t, u_int32_t)"
```
