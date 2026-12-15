## apfs_shrink_diskimage

> `/System/Library/Filesystems/apfs.fs/Contents/Resources/apfs_shrink_diskimage`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-3288.60.11.0.1
-  __TEXT.__text: 0x597d8
+3288.80.7.0.0
+  __TEXT.__text: 0x59828
   __TEXT.__auth_stubs: 0x7e0
-  __TEXT.__cstring: 0x1307c
+  __TEXT.__cstring: 0x1308e
   __TEXT.__const: 0x230
   __TEXT.__unwind_info: 0xba0
   __DATA_CONST.__const: 0x728

   - /usr/lib/libutil.dylib
   Functions: 777
   Symbols:   140
-  CStrings:  1508
+  CStrings:  1509
 
Functions:
~ sub_100007120 : 888 -> 908
~ sub_10000f49c -> sub_10000f4b0 : 1540 -> 1556
~ sub_100011ae8 -> sub_100011b0c : 2680 -> 2696
~ sub_100012560 -> sub_100012594 : 40 -> 68
CStrings:
+ "btree_level_count"
```
