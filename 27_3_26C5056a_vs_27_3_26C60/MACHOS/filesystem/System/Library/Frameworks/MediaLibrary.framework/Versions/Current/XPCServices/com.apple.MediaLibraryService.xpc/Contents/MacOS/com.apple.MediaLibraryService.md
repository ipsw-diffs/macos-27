## com.apple.MediaLibraryService

> `/System/Library/Frameworks/MediaLibrary.framework/Versions/Current/XPCServices/com.apple.MediaLibraryService.xpc/Contents/MacOS/com.apple.MediaLibraryService`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 813.1.0.0.0
-  __TEXT.__text: 0x5650
-  __TEXT.__auth_stubs: 0x2a0
+  __TEXT.__text: 0x575c
+  __TEXT.__auth_stubs: 0x2f0
   __TEXT.__objc_stubs: 0x1760
   __TEXT.__objc_methlist: 0x67c
   __TEXT.__const: 0x88
-  __TEXT.__cstring: 0x1067
+  __TEXT.__cstring: 0x10b1
   __TEXT.__gcc_except_tab: 0x1e0
   __TEXT.__objc_methname: 0x16ef
   __TEXT.__objc_classname: 0xac
   __TEXT.__objc_methtype: 0x4e4
   __TEXT.__unwind_info: 0x288
   __DATA_CONST.__const: 0x120
-  __DATA_CONST.__cfstring: 0xe00
+  __DATA_CONST.__cfstring: 0xe20
   __DATA_CONST.__objc_classlist: 0x18
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8

   __DATA_CONST.__objc_superrefs: 0x18
   __DATA_CONST.__objc_arraydata: 0x8
   __DATA_CONST.__objc_arrayobj: 0x18
-  __DATA_CONST.__auth_got: 0x160
-  __DATA_CONST.__got: 0x168
+  __DATA_CONST.__auth_got: 0x188
+  __DATA_CONST.__got: 0x170
   __DATA.__objc_const: 0xa38
   __DATA.__objc_selrefs: 0x6f0
   __DATA.__objc_ivar: 0x44

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   Functions: 114
-  Symbols:   114
-  CStrings:  443
+  Symbols:   120
+  CStrings:  444
 
Symbols:
+ _SANDBOX_EXTENSION_CANONICAL
+ ___error
+ _close
+ _fcntl
+ _fstat
+ _open
Functions:
~ sub_100002780 : 240 -> 508
CStrings:
+ "Not issuing sandbox extension for directory reached through a symlink: %@"
```
