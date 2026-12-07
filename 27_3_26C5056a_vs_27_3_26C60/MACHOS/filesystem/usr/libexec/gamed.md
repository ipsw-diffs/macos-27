## gamed

> `/usr/libexec/gamed`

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

 821.2.11.0.0
-  __TEXT.__text: 0x369694
-  __TEXT.__auth_stubs: 0x4640
-  __TEXT.__objc_stubs: 0x1bb80
+  __TEXT.__text: 0x369730
+  __TEXT.__auth_stubs: 0x4650
+  __TEXT.__objc_stubs: 0x1bba0
   __TEXT.__objc_methlist: 0xe604
   __TEXT.__const: 0x6da80
   __TEXT.__objc_classname: 0x2a27
-  __TEXT.__oslogstring: 0x18d29
+  __TEXT.__oslogstring: 0x18d89
   __TEXT.__cstring: 0x19da1
   __TEXT.__objc_methname: 0x243a7
   __TEXT.__objc_methtype: 0x73fd

   __TEXT.__swift_as_cont: 0x8cc
   __TEXT.__swift5_protos: 0x1c
   __TEXT.__swift5_mpenum: 0x1c
-  __TEXT.__unwind_info: 0xafa8
+  __TEXT.__unwind_info: 0xafb0
   __TEXT.__eh_frame: 0xbb20
   __DATA_CONST.__const: 0x1bc20
   __DATA_CONST.__cfstring: 0xc1e0

   __DATA_CONST.__objc_arraydata: 0x378
   __DATA_CONST.__objc_dictobj: 0x280
   __DATA_CONST.__objc_arrayobj: 0x138
-  __DATA_CONST.__auth_got: 0x2338
+  __DATA_CONST.__auth_got: 0x2340
   __DATA_CONST.__got: 0x20b0
   __DATA_CONST.__auth_ptr: 0xd18
   __DATA.__objc_const: 0x20970

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 12657
-  Symbols:   2432
-  CStrings:  10634
+  Functions: 12658
+  Symbols:   2433
+  CStrings:  10635
 
Symbols:
+ _GKURLResolvesInsideImageCache
CStrings:
+ "shouldAcceptNewConnection: rejecting untrusted signer claiming reserved bundleID=%@ (pid:%d)"
```
