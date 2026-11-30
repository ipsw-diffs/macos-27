## exclave_sharedcache

> `Firmware/image4/exclavecore_bundle.t8152.RELEASE.restore.im4p/exclave_sharedcache`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_entry`
- `__TEXT.__chain_fixups`
- `__DATA.__TIGHTBEAM_VT`
- `__DATA.__TIGHTBEAM`
- `__DATA.__data`
- `__DATA.__mod_init_func`
- `__DATA.__auth_ptr`
- `__DATA.__shared_cache`
- `__DATA.__got`
- `__PDATA.__auth_ptr`
- `__PDATA.__data`
- `__PDATA.__shared_cache`

```diff

 1777.60.18.0.1
-  __TEXT.__text: 0x5e19c8
+  __TEXT.__text: 0x5e376c
   __TEXT.__lcxx_override: 0xd0
-  __TEXT.__cstring: 0x506e1
+  __TEXT.__cstring: 0x50811
   __TEXT.__const: 0x121c24
   __TEXT.__swift5_typeref: 0x1354c
   __TEXT.__swift5_reflstr: 0x125f8

   __TEXT.__term_offsets: 0x0
   __TEXT.__thread_starts: 0x0
   __TEXT.__chain_fixups: 0xb0
-  __TEXT.__eh_frame: 0x33ecc
+  __TEXT.__eh_frame: 0x33df4
   __DATA.__TIGHTBEAM_VT: 0x720
   __DATA.__TIGHTBEAM: 0x1d8
-  __DATA.__const: 0x3c958
+  __DATA.__const: 0x3c988
   __DATA.__data: 0x16f90
   __DATA.__mod_init_func: 0x40
   __DATA.__ENDPOINTS: 0x1aa59

   __DATA.__bss: 0xe590
   __DATA.__common: 0x6ca
   __PDATA.__auth_ptr: 0x280
-  __PDATA.__const: 0x6910
+  __PDATA.__const: 0x69a0
   __PDATA.__objc_imageinfo: 0x8
   __PDATA.__mod_init_func: 0x18
   __PDATA.__data: 0x2af0

   __DATA_CONST.__mod_term_func: 0x0
   Functions: 653
   Symbols:   1
-  CStrings:  7328
+  CStrings:  7329
 
Functions:
~ sub_808dfdc : 171740 -> 173372
~ sub_80b8030 -> sub_80b8690 : 208 -> 240
~ sub_80bbf60 -> sub_80bc5e0 : 139928 -> 139944
~ sub_812ee3c -> sub_812f4cc : 308252 -> 309488
~ sub_817a258 -> sub_817adbc : 83188 -> 83576
~ sub_818e74c -> sub_818f434 : 890040 -> 891172
~ sub_8269444 -> sub_826a598 : 15444 -> 16392
~ sub_8282688 -> sub_8283b90 : 601112 -> 602472
~ sub_84ed180 -> sub_84eebd8 : 1412 -> 1424
~ sub_84ed77c -> sub_84ef1e0 : 252 -> 264
~ sub_84f229c -> sub_84f3d0c : 1248 -> 1260
~ sub_857fe0c -> sub_8581888 : 385496 -> 386304
~ sub_85ddfe4 -> sub_85dfd88 : 4004 -> 4008
CStrings:
+ "Tightbeam array count overflows the array allocation size"
```
