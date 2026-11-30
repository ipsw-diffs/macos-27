## AccessibilityEvents

> `/System/Library/PrivateFrameworks/AccessibilitySupport.framework/Versions/A/Frameworks/AccessibilityEvents.framework/Versions/A/AccessibilityEvents`

### Sections with Same Size but Changed Content

- `__TEXT.__dlopen_cstrs`

```diff

-455.1.10.0.0
-  __TEXT.__text: 0x17770
+455.1.12.0.0
+  __TEXT.__text: 0x177b0
   __TEXT.__objc_methlist: 0x2ecc
   __TEXT.__const: 0x1d8
-  __TEXT.__cstring: 0xd5d
-  __TEXT.__oslogstring: 0x414
+  __TEXT.__cstring: 0xd42
+  __TEXT.__oslogstring: 0x456
   __TEXT.__gcc_except_tab: 0x2c0
   __TEXT.__ustring: 0x7e
   __TEXT.__dlopen_cstrs: 0x6a
-  __TEXT.__unwind_info: 0x9c0
+  __TEXT.__unwind_info: 0x9c8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_superrefs: 0xf0
   __DATA_CONST.__objc_arraydata: 0x78
   __DATA_CONST.__got: 0x220
-  __AUTH_CONST.__const: 0x540
+  __AUTH_CONST.__const: 0x560
   __AUTH_CONST.__cfstring: 0x17a0
   __AUTH_CONST.__objc_const: 0x81d8
   __AUTH_CONST.__objc_intobj: 0x12d8

   __AUTH.__objc_data: 0xb90
   __DATA.__objc_ivar: 0x474
   __DATA.__data: 0x480
-  __DATA.__bss: 0x1a0
+  __DATA.__bss: 0x1a8
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/Carbon.framework/Versions/A/Carbon
   - /System/Library/Frameworks/Cocoa.framework/Versions/A/Cocoa

   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 1056
-  Symbols:   2685
-  CStrings:  244
+  Functions: 1057
+  Symbols:   2687
+  CStrings:  243
 
Symbols:
+ ___41+[AXESidecarTouchEvent eventFromCGEvent:]_block_invoke
+ __os_log_impl
+ _eventFromCGEvent:.onceToken
- _abort_report_np
Functions:
~ +[AXESidecarTouchEvent eventFromCGEvent:] : 1060 -> 1100
+ ___41+[AXESidecarTouchEvent eventFromCGEvent:]_block_invoke
~ ___getAXEventRepresentationClass_block_invoke : 324 -> 256
+ +[AXESidecarTouchEvent eventFromCGEvent:].cold.1
- ___getAXEventRepresentationClass_block_invoke.cold.1
CStrings:
+ "AccessibilityUtilities unavailable; ignoring Sidecar touch events"
+ "softlink:o:path:/System/Library/PrivateFrameworks/AccessibilityUtilities.framework/AccessibilityUtilities"
- "%s"
- "Unable to find class %s"
- "softlink:r:path:/System/Library/PrivateFrameworks/AccessibilityUtilities.framework/AccessibilityUtilities"
```
