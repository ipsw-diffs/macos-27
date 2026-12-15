## nfcd

> `/usr/libexec/nfcd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-372.5.0.0.0
-  __TEXT.__text: 0x16e8cc
-  __TEXT.__auth_stubs: 0x13e0
+373.2.1.0.0
+  __TEXT.__text: 0x16e9dc
+  __TEXT.__auth_stubs: 0x13f0
   __TEXT.__objc_stubs: 0x9e60
   __TEXT.__objc_methlist: 0x7628
   __TEXT.__const: 0x10cc
-  __TEXT.__cstring: 0x1866f
+  __TEXT.__cstring: 0x1867a
   __TEXT.__oslogstring: 0x184c8
   __TEXT.__objc_classname: 0x14ee
   __TEXT.__objc_methname: 0x10a08
   __TEXT.__objc_methtype: 0x3dd8
   __TEXT.__unwind_info: 0x27a0
   __DATA_CONST.__const: 0x6db0
-  __DATA_CONST.__cfstring: 0xe8a0
+  __DATA_CONST.__cfstring: 0xe8c0
   __DATA_CONST.__objc_classlist: 0x4d0
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x278
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x158
   __DATA_CONST.__objc_superrefs: 0x338
-  __DATA_CONST.__objc_intobj: 0x5f10
+  __DATA_CONST.__objc_intobj: 0x5f28
   __DATA_CONST.__objc_arraydata: 0x1a38
   __DATA_CONST.__objc_dictobj: 0xbe0
   __DATA_CONST.__objc_arrayobj: 0x180
-  __DATA_CONST.__auth_got: 0x9f8
+  __DATA_CONST.__auth_got: 0xa00
   __DATA_CONST.__got: 0x6e8
   __DATA.__objc_const: 0x10180
   __DATA.__objc_selrefs: 0x3a70

   - /usr/lib/libnfshared.dylib
   - /usr/lib/libobjc.A.dylib
   Functions: 3126
-  Symbols:   504
-  CStrings:  8788
+  Symbols:   505
+  CStrings:  8789
 
Symbols:
+ _NFIsProductType
Functions:
~ sub_10000a868 : 416 -> 412
~ sub_100113040 -> sub_10011303c : 5304 -> 5332
~ sub_10014e854 -> sub_10014e86c : 4736 -> 4772
~ sub_100163af4 -> sub_100163b30 : 628 -> 840
CStrings:
+ "LogL1DPC"
+ "NFCD built from (B&I) Stockholm_Base-373.2.1"
- "NFCD built from (B&I) Stockholm_Base-372.5"
```
