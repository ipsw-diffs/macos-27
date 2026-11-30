## exclave_roottask

> `Firmware/image4/exclavecore_bundle.t8152.RELEASE.restore.im4p/exclave_roottask`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__swift5_capture`
- `__TEXT.__swift5_entry`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_types2`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__chain_fixups`
- `__DATA.__data`
- `__DATA.__shared_cache`
- `__DATA.__mod_init_func`
- `__DATA.__auth_ptr`
- `__DATA.__got`
- `__DATA.__thread_vars`

```diff

-1490.60.7.0.0
-  __TEXT.__text: 0x4f34e0
+1490.61.2.0.0
+  __TEXT.__text: 0x4f4000
   __TEXT.__lcxx_override: 0xd0
   __TEXT.__const: 0xf2930
-  __TEXT.__cstring: 0x3e8f2
-  __TEXT.__swift5_typeref: 0xd148
+  __TEXT.__cstring: 0x3ea32
+  __TEXT.__swift5_typeref: 0xd158
   __TEXT.__swift5_capture: 0x15c4
   __TEXT.__swift5_entry: 0x8
   __TEXT.__swift5_reflstr: 0xb3ec
   __TEXT.__swift5_assocty: 0x7448
-  __TEXT.__swift5_fieldmd: 0x12724
-  __TEXT.__constg_swiftt: 0x16580
+  __TEXT.__swift5_fieldmd: 0x12734
+  __TEXT.__constg_swiftt: 0x1659c
   __TEXT.__swift5_builtin: 0xeec
   __TEXT.__swift5_mpenum: 0x534
   __TEXT.__swift5_protos: 0x49c
   __TEXT.__swift5_proto: 0x2ecc
-  __TEXT.__swift5_types: 0x15ac
+  __TEXT.__swift5_types: 0x15b0
   __TEXT.__swift5_types2: 0x58
   __TEXT.__objc_methtype: 0x246
   __TEXT.__swift_as_entry: 0x230

   __TEXT.__term_offsets: 0x0
   __TEXT.__thread_starts: 0x0
   __TEXT.__chain_fixups: 0x80
-  __TEXT.__eh_frame: 0x22334
+  __TEXT.__eh_frame: 0x2239c
   __DATA.__data: 0xd020
   __DATA.__shared_cache: 0x70
   __DATA.__mod_init_func: 0x58
   __DATA.__auth_ptr: 0x1188
-  __DATA.__const: 0x35a30
+  __DATA.__const: 0x35a80
   __DATA.__ENDPOINTS: 0xa46
   __DATA.__DEVICETREE: 0x30
   __DATA.__got: 0x190

   __PDATA.__shared_cache: 0x0
   Functions: 837
   Symbols:   29
-  CStrings:  6125
+  CStrings:  6127
 
Functions:
~ sub_c0068284 : 238860 -> 239068
~ sub_c00ce604 -> sub_c00ce6d4 : 32392 -> 31448
~ sub_c00d653c -> sub_c00d625c : 4372 -> 4416
~ sub_c00d7650 -> sub_c00d739c : 115216 -> 115240
~ sub_c00fb0d4 -> sub_c00fae38 : 30664 -> 30720
~ sub_c010289c -> sub_c0102638 : 80812 -> 80968
~ sub_c0116734 -> sub_c011656c : 31268 -> 31320
~ sub_c011e720 -> sub_c011e58c : 464 -> 344
~ sub_c011e8f0 -> sub_c011e6e4 : 7904 -> 8024
~ sub_c012e9f8 -> sub_c012e864 : 63820 -> 63924
~ sub_c013e344 -> sub_c013e218 : 97684 -> 98832
~ sub_c0156250 -> sub_c01565a0 : 240 -> 224
~ sub_c015d908 -> sub_c015dc48 : 482660 -> 484596
~ sub_c0386e78 -> sub_c0387948 : 364 -> 376
~ sub_c03870d0 -> sub_c0387bac : 28 -> 40
~ sub_c03870ec -> sub_c0387bd4 : 156 -> 144
~ sub_c04e5304 -> sub_c04e5de0 : 57484 -> 57552
CStrings:
+ "No init endpoint for asid "
+ "Tightbeam array count overflows the array allocation size"
+ "getOrAllocateComponentResourceCapFromEdge(edge:permissions:)"
+ "init(indirectTag:cap:compBadge:clientNotificationType:)"
- "getOrAllocateComponentResourceCapFromEdge(edge:)"
- "init(indirectTag:cap:identifier:compBadge:clientNotificationType:)"
```
