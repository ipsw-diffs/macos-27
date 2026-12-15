## tccd

> `/System/Library/PrivateFrameworks/TCC.framework/Support/tccd`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-925.3.4.0.0
-  __TEXT.__text: 0x9dc08
+926.0.2.0.0
+  __TEXT.__text: 0x9dc78
   __TEXT.__auth_stubs: 0x1700
   __TEXT.__lazy_helpers: 0x54
-  __TEXT.__objc_stubs: 0xafc0
-  __TEXT.__objc_methlist: 0x4b1c
+  __TEXT.__objc_stubs: 0xafe0
+  __TEXT.__objc_methlist: 0x4b34
   __TEXT.__cstring: 0x15614
   __TEXT.__const: 0x688
   __TEXT.__gcc_except_tab: 0x3d4c
-  __TEXT.__objc_methname: 0x12180
+  __TEXT.__objc_methname: 0x121c8
   __TEXT.__oslogstring: 0x10a89
   __TEXT.__objc_classname: 0x584
   __TEXT.__objc_methtype: 0x17be
-  __TEXT.__unwind_info: 0x2490
+  __TEXT.__unwind_info: 0x2498
   __DATA_CONST.__const: 0x2a40
   __DATA_CONST.__cfstring: 0x9d40
   __DATA_CONST.__objc_classlist: 0x1c0

   __DATA_CONST.__got: 0x518
   __DATA_CONST.__auth_ptr: 0x38
   __DATA.__objc_const: 0x9140
-  __DATA.__objc_selrefs: 0x32d8
+  __DATA.__objc_selrefs: 0x32e8
   __DATA.__objc_ivar: 0x780
   __DATA.__objc_data: 0x1180
   __DATA.__lazy_load_got: 0x8

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  Functions: 2942
+  Functions: 2944
   Symbols:   531
-  CStrings:  5878
+  CStrings:  5880
 
Functions:
~ sub_100035a28 : 260 -> 8
+ sub_100035a30
+ sub_100035e68
CStrings:
+ "bundleWithIdentifier:usePlaceholder:"
+ "initWithIdentifier:usePlaceholder:"
```
