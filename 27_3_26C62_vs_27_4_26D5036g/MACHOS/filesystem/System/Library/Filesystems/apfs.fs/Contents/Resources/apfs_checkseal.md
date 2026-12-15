## apfs_checkseal

> `/System/Library/Filesystems/apfs.fs/Contents/Resources/apfs_checkseal`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-3288.60.11.0.1
-  __TEXT.__text: 0x4fd60
+3288.80.7.0.0
+  __TEXT.__text: 0x4fdb0
   __TEXT.__auth_stubs: 0x790
   __TEXT.__const: 0x4c0
-  __TEXT.__cstring: 0x1046f
+  __TEXT.__cstring: 0x10481
   __TEXT.__unwind_info: 0xb58
   __DATA_CONST.__const: 0x7b8
   __DATA_CONST.__cfstring: 0x160

   - /usr/lib/libutil.dylib
   Functions: 754
   Symbols:   136
-  CStrings:  1310
+  CStrings:  1311
 
Functions:
~ sub_10000a68c : 888 -> 908
~ sub_100012a08 -> sub_100012a1c : 1540 -> 1556
~ sub_100015054 -> sub_100015078 : 2680 -> 2696
~ sub_100015acc -> sub_100015b00 : 40 -> 68
CStrings:
+ "btree_level_count"
```
