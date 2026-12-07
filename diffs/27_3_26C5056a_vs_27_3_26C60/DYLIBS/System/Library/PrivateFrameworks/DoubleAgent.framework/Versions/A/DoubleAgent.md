## DoubleAgent

> `/System/Library/PrivateFrameworks/DoubleAgent.framework/Versions/A/DoubleAgent`

```diff

 46.60.2.0.0
-  __TEXT.__text: 0x3f34
+  __TEXT.__text: 0x3ffc
   __TEXT.__objc_methlist: 0x3f4
   __TEXT.__const: 0x98
-  __TEXT.__cstring: 0x30e
-  __TEXT.__oslogstring: 0x4fc
-  __TEXT.__unwind_info: 0x190
+  __TEXT.__cstring: 0x334
+  __TEXT.__oslogstring: 0x55b
+  __TEXT.__unwind_info: 0x198
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 106
+  Functions: 107
   Symbols:   200
-  CStrings:  47
+  CStrings:  49
 
Functions:
~ -[AppleDoubleParser parseAttrHeader:] : 616 -> 736
+ -[AppleDoubleParser parseAttrHeader:].cold.1
CStrings:
+ "%s: The xattr entries don't tile the data area in table order. Setting the file as 'readOnly'."
+ "-[AppleDoubleParser parseAttrHeader:]"
```
