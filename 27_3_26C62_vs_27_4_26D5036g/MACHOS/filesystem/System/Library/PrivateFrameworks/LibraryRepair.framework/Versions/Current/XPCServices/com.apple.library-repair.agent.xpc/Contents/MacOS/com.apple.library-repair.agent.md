## com.apple.library-repair.agent

> `/System/Library/PrivateFrameworks/LibraryRepair.framework/Versions/Current/XPCServices/com.apple.library-repair.agent.xpc/Contents/MacOS/com.apple.library-repair.agent`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__got`
- `__DATA.__objc_selrefs`

```diff

-21.0.0.0.0
-  __TEXT.__text: 0x26cc
-  __TEXT.__auth_stubs: 0x650
+22.80.1.0.0
+  __TEXT.__text: 0x287c
+  __TEXT.__auth_stubs: 0x690
   __TEXT.__objc_stubs: 0x2e0
   __TEXT.__const: 0x48
-  __TEXT.__cstring: 0x12bf
+  __TEXT.__cstring: 0x1315
   __TEXT.__objc_methname: 0x1b7
   __TEXT.__unwind_info: 0xa0
   __DATA_CONST.__const: 0xa8
   __DATA_CONST.__cfstring: 0x240
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__auth_got: 0x330
+  __DATA_CONST.__auth_got: 0x350
   __DATA_CONST.__got: 0xa0
   __DATA.__objc_selrefs: 0xb8
   __DATA.__bss: 0x9

   - /System/Library/PrivateFrameworks/ConfigurationProfiles.framework/Versions/A/ConfigurationProfiles
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 16
-  Symbols:   134
-  CStrings:  141
+  Functions: 15
+  Symbols:   138
+  CStrings:  144
 
Symbols:
+ ___strlcpy_chk
+ _fts_set
+ _openat
+ _strlen
CStrings:
+ "service target does not exist, or not a directory (%d): %s"
+ "service target is missing"
+ "service target path is too long: %s"
+ "skipping \"%s\" (%d)"
- "service target does not exist, or not a directory: %s"
```
