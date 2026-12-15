## com.apple.Photos.CPLDiagnose

> `/System/Library/PrivateFrameworks/CloudPhotoLibrary.framework/Versions/Current/XPCServices/com.apple.Photos.CPLDiagnose.xpc/Contents/MacOS/com.apple.Photos.CPLDiagnose`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methtype`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-921.0.104.0.0
-  __TEXT.__text: 0x21aa8
-  __TEXT.__auth_stubs: 0xe60
-  __TEXT.__objc_stubs: 0x4460
-  __TEXT.__objc_methlist: 0x1f90
+930.0.120.0.0
+  __TEXT.__text: 0x22128
+  __TEXT.__auth_stubs: 0xea0
+  __TEXT.__objc_stubs: 0x44c0
+  __TEXT.__objc_methlist: 0x1fb0
   __TEXT.__const: 0xc0
-  __TEXT.__gcc_except_tab: 0x4d4
+  __TEXT.__gcc_except_tab: 0x4e0
   __TEXT.__oslogstring: 0x853
-  __TEXT.__cstring: 0x6913
-  __TEXT.__objc_methname: 0x4ff3
+  __TEXT.__cstring: 0x6a16
+  __TEXT.__objc_methname: 0x5076
   __TEXT.__objc_classname: 0x29b
   __TEXT.__objc_methtype: 0xb10
-  __TEXT.__unwind_info: 0xa38
+  __TEXT.__unwind_info: 0xa48
   __DATA_CONST.__const: 0xed8
-  __DATA_CONST.__cfstring: 0x5ca0
+  __DATA_CONST.__cfstring: 0x5d80
   __DATA_CONST.__objc_classlist: 0x98
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x70

   __DATA_CONST.__objc_protorefs: 0x28
   __DATA_CONST.__objc_superrefs: 0x88
   __DATA_CONST.__objc_intobj: 0x30
-  __DATA_CONST.__objc_arraydata: 0x178
-  __DATA_CONST.__objc_arrayobj: 0xf0
-  __DATA_CONST.__auth_got: 0x740
+  __DATA_CONST.__objc_arraydata: 0x188
+  __DATA_CONST.__objc_arrayobj: 0x108
+  __DATA_CONST.__auth_got: 0x760
   __DATA_CONST.__got: 0x300
   __DATA_CONST.__auth_ptr: 0x10
-  __DATA.__objc_const: 0x2c70
-  __DATA.__objc_selrefs: 0x1490
-  __DATA.__objc_ivar: 0x230
+  __DATA.__objc_const: 0x2cd8
+  __DATA.__objc_selrefs: 0x14a8
+  __DATA.__objc_ivar: 0x238
   __DATA.__objc_data: 0x5f0
   __DATA.__data: 0x558
   __DATA.__bss: 0x100

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libsysdiagnose.dylib
-  Functions: 783
-  Symbols:   382
-  CStrings:  2021
+  Functions: 788
+  Symbols:   386
+  CStrings:  2035
 
Symbols:
+ _fchown
+ _fcntl
+ _fdopen
+ _fstat
+ _lstat
- _chown
CStrings:
+ "/private"
+ "/tmp"
+ "/var"
+ "Refusing to use %@: not a directory we created"
+ "Refusing to write archive at path %@: not a sole-owned regular file we created"
+ "TQ,R,N,V_archiveInode"
+ "Ti,R,N,V_archiveDevice"
+ "_archiveDevice"
+ "_archiveInode"
+ "_validateOutputFolderIdentity"
+ "a"
+ "archive identity was never captured at creation time"
+ "archive path no longer refers to the sole-owned regular file we created"
+ "archiveDevice"
+ "archiveInode"
- "  Failed: %s"
```
