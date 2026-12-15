## apfs_condenser

> `/System/Library/Filesystems/apfs.fs/Contents/Resources/apfs_condenser`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-3288.60.11.0.1
-  __TEXT.__text: 0x4d610
+3288.80.7.0.0
+  __TEXT.__text: 0x4d660
   __TEXT.__auth_stubs: 0x820
-  __TEXT.__cstring: 0xfc1c
+  __TEXT.__cstring: 0xfc29
   __TEXT.__const: 0x220
   __TEXT.__unwind_info: 0xa70
   __DATA_CONST.__const: 0x8f8

   - /usr/lib/libutil.dylib
   Functions: 692
   Symbols:   144
-  CStrings:  1295
+  CStrings:  1296
 
Functions:
~ sub_100020f24 : 888 -> 908
~ sub_1000292a0 -> sub_1000292b4 : 1540 -> 1556
~ sub_10002b8ec -> sub_10002b910 : 2680 -> 2696
~ sub_10002c364 -> sub_10002c398 : 40 -> 68
CStrings:
+ "3288.80.7"
+ "btree_level_count"
- "3288.60.11.0.1"
```
