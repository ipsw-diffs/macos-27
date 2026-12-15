## sm_stats

> `/System/Library/Filesystems/apfs.fs/Contents/Resources/sm_stats`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-3288.60.11.0.1
-  __TEXT.__text: 0x43ce8
+3288.80.7.0.0
+  __TEXT.__text: 0x43d38
   __TEXT.__auth_stubs: 0x730
-  __TEXT.__cstring: 0xcf50
+  __TEXT.__cstring: 0xcf62
   __TEXT.__const: 0x1c8
   __TEXT.__unwind_info: 0x8f8
   __DATA_CONST.__const: 0x6f8

   - /usr/lib/libutil.dylib
   Functions: 597
   Symbols:   130
-  CStrings:  1058
+  CStrings:  1059
 
Functions:
~ sub_100014214 : 888 -> 908
~ sub_10001c268 -> sub_10001c27c : 1540 -> 1556
~ sub_10001ded8 -> sub_10001defc : 2680 -> 2696
~ sub_10001e950 -> sub_10001e984 : 40 -> 68
CStrings:
+ "btree_level_count"
```
