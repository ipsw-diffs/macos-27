## tailspind

> `/usr/libexec/tailspind`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_data`

```diff

-268.1.0.0.0
-  __TEXT.__text: 0xd590
-  __TEXT.__auth_stubs: 0xa60
-  __TEXT.__objc_stubs: 0x960
+268.2.0.0.0
+  __TEXT.__text: 0xdfc8
+  __TEXT.__auth_stubs: 0xb10
+  __TEXT.__objc_stubs: 0x9c0
   __TEXT.__objc_methlist: 0x254
   __TEXT.__const: 0x130
-  __TEXT.__cstring: 0x1289
+  __TEXT.__cstring: 0x1314
   __TEXT.__gcc_except_tab: 0x314
-  __TEXT.__oslogstring: 0x2492
+  __TEXT.__oslogstring: 0x2640
   __TEXT.__dlopen_cstrs: 0x5c
-  __TEXT.__objc_methname: 0xd2f
+  __TEXT.__objc_methname: 0xd74
   __TEXT.__objc_classname: 0x14
   __TEXT.__objc_methtype: 0x119
-  __TEXT.__unwind_info: 0x530
-  __DATA_CONST.__const: 0x430
-  __DATA_CONST.__cfstring: 0x780
+  __TEXT.__unwind_info: 0x548
+  __DATA_CONST.__const: 0x450
+  __DATA_CONST.__cfstring: 0x800
   __DATA_CONST.__objc_classlist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_superrefs: 0x8
-  __DATA_CONST.__auth_got: 0x540
-  __DATA_CONST.__got: 0x130
+  __DATA_CONST.__auth_got: 0x598
+  __DATA_CONST.__got: 0x138
   __DATA_CONST.__auth_ptr: 0x8
   __DATA.__objc_const: 0x3c0
-  __DATA.__objc_selrefs: 0x2f8
+  __DATA.__objc_selrefs: 0x310
   __DATA.__objc_ivar: 0x44
   __DATA.__objc_data: 0x50
   __DATA.__data: 0x2168
   __DATA.__crash_info: 0x148
-  __DATA.__bss: 0x5c8
+  __DATA.__bss: 0x5d0
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libdscsym.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libtailspin.dylib
-  Functions: 273
-  Symbols:   213
-  CStrings:  457
+  Functions: 281
+  Symbols:   225
+  CStrings:  470
 
Symbols:
+ _NSTemporaryDirectory
+ _TSPDumpOptions_FullFSyncAfterEvents
+ _close
+ _dup
+ _ffsctl
+ _fstat
+ _ftruncate
+ _madvise
+ _mkostemp
+ _mmap
+ _munmap
+ _pwrite
CStrings:
+ "F_FULLFSYNC of the file from %{public}s [%d] failed: %{errno}d"
+ "Lost the lease on the private dump file"
+ "Lost the lease on the private dump file for %{public}s [%d]"
+ "Private dump file was opened by another process, retrying"
+ "Unable to copy tailspin to client file: %d"
+ "Unable to copy tailspin to the file from %{public}s [%d]: %{errno}d"
+ "Unable to create private file: %d"
+ "Unable to save tailspin for %{public}s [%d]: unable to create private file: %{errno}d"
+ "Unable to take a lease on the private dump file, relying on FSIOC_FD_ONLY_OPEN_ONCE: %{errno}d"
+ "fileSystemRepresentation"
+ "mutableCopy"
+ "stringByAppendingPathComponent:"
+ "tailspind-dump.XXXXXX"
```
