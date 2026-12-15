## Seeding

> `/System/Library/PrivateFrameworks/Seeding.framework/Versions/A/Seeding`

```diff

-131.0.0.0.0
-  __TEXT.__text: 0x22584
-  __TEXT.__objc_methlist: 0x199c
+132.0.0.0.0
+  __TEXT.__text: 0x225f8
+  __TEXT.__objc_methlist: 0x19ac
   __TEXT.__const: 0x120
   __TEXT.__gcc_except_tab: 0x714
-  __TEXT.__cstring: 0x26c1
+  __TEXT.__cstring: 0x26dd
   __TEXT.__oslogstring: 0x35bf
   __TEXT.__unwind_info: 0xce0
   __TEXT.__objc_stubs: 0x0

   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x11f8
+  __DATA_CONST.__objc_selrefs: 0x1200
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x50
   __DATA_CONST.__objc_arraydata: 0x30
   __DATA_CONST.__got: 0x2c8
   __AUTH_CONST.__const: 0x10a0
-  __AUTH_CONST.__cfstring: 0x1a60
+  __AUTH_CONST.__cfstring: 0x1aa0
   __AUTH_CONST.__objc_const: 0x3728
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH_CONST.__objc_dictobj: 0x78

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 825
-  Symbols:   1766
-  CStrings:  638
+  Functions: 826
+  Symbols:   1768
+  CStrings:  640
 
Symbols:
+ +[SDDevice deviceIsHomeView]
+ _objc_msgSend$deviceIsHomeView
Functions:
~ _SDPlatformFromString : 216 -> 244
~ _SDStringArrayFromPlatforms : 232 -> 256
~ +[SDDevice devicePlatform] : 40 -> 72
+ +[SDDevice deviceIsHomeView]
~ +[SDDevice deviceClassForProductType:] : 332 -> 356
CStrings:
+ "HomeAccessory"
+ "homeaccessory"
```
