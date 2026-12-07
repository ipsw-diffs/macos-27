## IPConfiguration

> `/System/Library/SystemConfiguration/IPConfiguration.bundle/Contents/MacOS/IPConfiguration`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__const`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__data`

```diff

 557.60.4.0.0
-  __TEXT.__text: 0x5d7d4
-  __TEXT.__auth_stubs: 0x11c0
+  __TEXT.__text: 0x5da38
+  __TEXT.__auth_stubs: 0x11e0
   __TEXT.__const: 0x320
-  __TEXT.__cstring: 0x4366
-  __TEXT.__oslogstring: 0x63c4
-  __TEXT.__unwind_info: 0xf28
+  __TEXT.__cstring: 0x4368
+  __TEXT.__oslogstring: 0x642a
+  __TEXT.__unwind_info: 0xf30
   __DATA_CONST.__const: 0x1e58
-  __DATA_CONST.__cfstring: 0x2ca0
+  __DATA_CONST.__cfstring: 0x2cc0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__auth_got: 0x8e0
+  __DATA_CONST.__auth_got: 0x8f0
   __DATA_CONST.__got: 0x408
   __DATA_CONST.__auth_ptr: 0x100
   __DATA.__data: 0x118

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 1046
-  Symbols:   528
-  CStrings:  1768
+  Functions: 1047
+  Symbols:   530
+  CStrings:  1771
 
Symbols:
+ _CFStringCreateWithSubstring
+ _CFStringFind
CStrings:
+ "%s: ignoring PvD ID '%@' that isn't a valid hostname"
+ "."
+ "Ignoring PvD ID '%@' that isn't a valid hostname"
```
