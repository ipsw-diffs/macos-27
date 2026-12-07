## sharingd

> `/usr/libexec/sharingd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 2131.30.65.1.1
-  __TEXT.__text: 0x5357c0
-  __TEXT.__auth_stubs: 0x9c70
+  __TEXT.__text: 0x535ce8
+  __TEXT.__auth_stubs: 0x9c60
   __TEXT.__objc_stubs: 0x294c0
   __TEXT.__objc_methlist: 0x19268
   __TEXT.__const: 0x12760

   __TEXT.__objc_classname: 0x4731
   __TEXT.__objc_methname: 0x3ca95
   __TEXT.__objc_methtype: 0x9723
-  __TEXT.__oslogstring: 0x2dcb1
+  __TEXT.__oslogstring: 0x2dd71
   __TEXT.__gcc_except_tab: 0x2c98
   __TEXT.__ustring: 0x50
   __TEXT.__dlopen_cstrs: 0x1c0

   __DATA_CONST.__objc_arrayobj: 0x348
   __DATA_CONST.__objc_dictobj: 0x15b8
   __DATA_CONST.__objc_doubleobj: 0x20
-  __DATA_CONST.__auth_got: 0x4e48
+  __DATA_CONST.__auth_got: 0x4e40
   __DATA_CONST.__got: 0x2f18
   __DATA_CONST.__auth_ptr: 0x1538
   __DATA.__objc_const: 0x2f948

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 21093
-  Symbols:   4314
-  CStrings:  21540
+  Functions: 21094
+  Symbols:   4313
+  CStrings:  21543
 
Symbols:
- _$s10Foundation4DataV15withUnsafeBytesyxxSPyq_GKXEKr0_lF
CStrings:
+ "Rejecting AirDrop stream header with negative declared length %ld"
+ "Rejecting truncated AirDrop stream header (%ld bytes)"
+ "SDAirDropCompressor: rejecting bogus chunk size %ld"
```
