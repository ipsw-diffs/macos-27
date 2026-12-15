## rapportd

> `/usr/libexec/rapportd`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_acfuncs`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-751.300.72.0.0
-  __TEXT.__text: 0x18fb28
+751.400.1.0.0
+  __TEXT.__text: 0x18fb6c
   __TEXT.__auth_stubs: 0x35c0
-  __TEXT.__objc_stubs: 0x12940
-  __TEXT.__objc_methlist: 0x9c88
+  __TEXT.__objc_stubs: 0x12920
+  __TEXT.__objc_methlist: 0x9c78
   __TEXT.__const: 0x67e0
-  __TEXT.__cstring: 0x37536
+  __TEXT.__cstring: 0x37526
   __TEXT.__objc_classname: 0x105f
   __TEXT.__objc_methtype: 0x49a1
   __TEXT.__gcc_except_tab: 0x24d8
-  __TEXT.__objc_methname: 0x1bdc7
+  __TEXT.__objc_methname: 0x1bdb7
   __TEXT.__oslogstring: 0x34e2
   __TEXT.__swift5_typeref: 0x1854
   __TEXT.__swift5_capture: 0xb90

   __DATA_CONST.__got: 0xa38
   __DATA_CONST.__auth_ptr: 0x668
   __DATA.__objc_const: 0x11878
-  __DATA.__objc_selrefs: 0x5d98
+  __DATA.__objc_selrefs: 0x5d90
   __DATA.__objc_ivar: 0x10a0
   __DATA.__objc_data: 0x2d40
   __DATA.__data: 0x3a28

   - /usr/lib/swift/libswiftsimd.dylib
   Functions: 8307
   Symbols:   1373
-  CStrings:  11020
+  CStrings:  11019
 
Functions:
~ sub_100063070 : 164 -> 348
~ sub_100063114 -> sub_1000631cc : 128 -> 88
~ sub_100063194 -> sub_100063224 : 164 -> 128
~ sub_100063238 -> sub_1000632a4 : 144 -> 164
~ sub_1000632c8 -> sub_100063348 : 280 -> 144
~ sub_1000633e0 -> sub_1000633d8 : 156 -> 280
~ sub_10017ec68 -> sub_10017ecdc : 64 -> 68
~ sub_10017eca8 -> sub_10017ed20 : 124 -> 64
~ sub_10017ed24 -> sub_10017ed60 : 116 -> 124
CStrings:
+ "-[RPNWConnection dealloc]"
- "+[RPNWConnection removeConnection:]"
- "removeConnection:"
```
