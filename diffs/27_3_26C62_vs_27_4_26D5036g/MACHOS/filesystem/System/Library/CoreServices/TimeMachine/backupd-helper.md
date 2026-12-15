## backupd-helper

> `/System/Library/CoreServices/TimeMachine/backupd-helper`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_data`

```diff

-2616.3.1.0.0
-  __TEXT.__text: 0xc9f4
-  __TEXT.__auth_stubs: 0x700
-  __TEXT.__objc_stubs: 0x20c0
-  __TEXT.__objc_methlist: 0x374
+2616.3.3.0.0
+  __TEXT.__text: 0xce5c
+  __TEXT.__auth_stubs: 0x760
+  __TEXT.__objc_stubs: 0x2140
+  __TEXT.__objc_methlist: 0x38c
   __TEXT.__const: 0x72
   __TEXT.__gcc_except_tab: 0xdc
-  __TEXT.__cstring: 0x29fb
-  __TEXT.__objc_methname: 0x1dda
+  __TEXT.__cstring: 0x2aef
+  __TEXT.__objc_methname: 0x1e2e
   __TEXT.__objc_classname: 0x95
-  __TEXT.__objc_methtype: 0x1e3
-  __TEXT.__unwind_info: 0x2e0
+  __TEXT.__objc_methtype: 0x1ef
+  __TEXT.__unwind_info: 0x2e8
   __DATA_CONST.__const: 0x6b8
-  __DATA_CONST.__cfstring: 0x1980
+  __DATA_CONST.__cfstring: 0x1a60
   __DATA_CONST.__objc_classlist: 0x18
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_imageinfo: 0x8

   __DATA_CONST.__objc_arraydata: 0x60
   __DATA_CONST.__objc_arrayobj: 0x30
   __DATA_CONST.__objc_dictobj: 0x28
-  __DATA_CONST.__auth_got: 0x390
+  __DATA_CONST.__auth_got: 0x3c0
   __DATA_CONST.__got: 0x220
   __DATA_CONST.__auth_ptr: 0x8
   __DATA.__objc_const: 0x300
-  __DATA.__objc_selrefs: 0x8e0
+  __DATA.__objc_selrefs: 0x900
   __DATA.__objc_ivar: 0x4
   __DATA.__objc_data: 0xf0
   __DATA.__data: 0x88

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 144
-  Symbols:   213
-  CStrings:  583
+  Functions: 146
+  Symbols:   219
+  CStrings:  595
 
Symbols:
+ _close
+ _fstat
+ _open
+ _openat
+ _strchr
+ _unlinkat
CStrings:
+ "."
+ ".."
+ "/"
+ "Existing mount discovered at local snapshot directory %@, not cleaning it up!"
+ "Unable to open %@ for cleanup, error: %d"
+ "Unable to stat %@ for cleanup, error: %d"
+ "Unexpected ownership (uid: %d, gid: %d, mode: %o) on %@, not cleaning it up!"
+ "_basePathIsSafeForCleanup"
+ "_openBasePathForCleanup:"
+ "i24@0:8^i16"
+ "isEqualToArray:"
+ "subarrayWithRange:"
+ "tm_volumeStoreDirectoryName"
- "fileExistsAtPath:isDirectory:"
```
