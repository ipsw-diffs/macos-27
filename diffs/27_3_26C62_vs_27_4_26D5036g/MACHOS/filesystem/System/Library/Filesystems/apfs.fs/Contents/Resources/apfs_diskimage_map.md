## apfs_diskimage_map

> `/System/Library/Filesystems/apfs.fs/Contents/Resources/apfs_diskimage_map`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-3288.60.11.0.1
-  __TEXT.__text: 0x4be6c
+3288.80.7.0.0
+  __TEXT.__text: 0x4bebc
   __TEXT.__auth_stubs: 0x7c0
-  __TEXT.__cstring: 0xf185
+  __TEXT.__cstring: 0xf197
   __TEXT.__const: 0x210
   __TEXT.__unwind_info: 0xa80
   __DATA_CONST.__const: 0x798

   - /usr/lib/libutil.dylib
   Functions: 700
   Symbols:   138
-  CStrings:  1234
+  CStrings:  1235
 
Functions:
~ sub_10000823c : 888 -> 908
~ sub_1000105b8 -> sub_1000105cc : 1540 -> 1556
~ sub_100012228 -> sub_10001224c : 2680 -> 2696
~ sub_100012ca0 -> sub_100012cd4 : 40 -> 68
CStrings:
+ "btree_level_count"
```
