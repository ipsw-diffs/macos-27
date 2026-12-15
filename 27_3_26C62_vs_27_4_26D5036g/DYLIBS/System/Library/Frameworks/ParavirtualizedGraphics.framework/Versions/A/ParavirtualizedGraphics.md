## ParavirtualizedGraphics

> `/System/Library/Frameworks/ParavirtualizedGraphics.framework/Versions/A/ParavirtualizedGraphics`

```diff

-71.3.5.0.0
-  __TEXT.__text: 0x4c1a0
-  __TEXT.__objc_methlist: 0x2df0
+71.3.6.0.0
+  __TEXT.__text: 0x4c214
+  __TEXT.__objc_methlist: 0x2df8
   __TEXT.__const: 0x3551
   __TEXT.__gcc_except_tab: 0x3a84
   __TEXT.__cstring: 0x4fe4
-  __TEXT.__oslogstring: 0x27fc
-  __TEXT.__unwind_info: 0x1e10
+  __TEXT.__oslogstring: 0x2839
+  __TEXT.__unwind_info: 0x1e18
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_classlist: 0x168
   __DATA_CONST.__objc_protolist: 0x80
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1750
+  __DATA_CONST.__objc_selrefs: 0x1758
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x128
   __DATA_CONST.__got: 0x308
   __AUTH_CONST.__const: 0x928
   __AUTH_CONST.__cfstring: 0x11a0
-  __AUTH_CONST.__objc_const: 0x5ee0
+  __AUTH_CONST.__objc_const: 0x5ef8
   __AUTH_CONST.__weak_auth_got: 0x18
   __AUTH_CONST.__auth_got: 0x520
   __AUTH.__objc_data: 0xe10

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 1617
-  Symbols:   3153
-  CStrings:  799
+  Functions: 1618
+  Symbols:   3156
+  CStrings:  800
 
Symbols:
+ +[PGIOSurfaceHostDevice hostOnlySurfacesAllowed]
+ __OBJC_$_CLASS_PROP_LIST_PGIOSurfaceHostDevice
+ _objc_msgSend$hostOnlySurfacesAllowed
Functions:
+ +[PGIOSurfaceHostDevice hostOnlySurfacesAllowed]
~ -[_PGDevice checkEnableProtectedContent] : 140 -> 244
CStrings:
+ "Host-only IOSurfaces disallowed, disabling protected content"
```
