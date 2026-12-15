## slurpAPFSMeta

> `/System/Library/Filesystems/apfs.fs/Contents/Resources/slurpAPFSMeta`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-3288.60.11.0.1
-  __TEXT.__text: 0x37740
+3288.80.7.0.0
+  __TEXT.__text: 0x37790
   __TEXT.__auth_stubs: 0x830
-  __TEXT.__cstring: 0x8ce8
+  __TEXT.__cstring: 0x8cfa
   __TEXT.__const: 0x1b0
   __TEXT.__unwind_info: 0x848
   __DATA_CONST.__const: 0x470

   - /usr/lib/libSystem.B.dylib
   Functions: 535
   Symbols:   144
-  CStrings:  761
+  CStrings:  762
 
Functions:
~ sub_10000af8c : 888 -> 908
~ sub_100012a14 -> sub_100012a28 : 1540 -> 1556
~ sub_100014684 -> sub_1000146a8 : 2680 -> 2696
~ sub_1000150fc -> sub_100015130 : 40 -> 68
CStrings:
+ "btree_level_count"
```
