## apfs_invert

> `/System/Library/Filesystems/apfs.fs/Contents/Resources/apfs_invert`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-3288.60.11.0.1
-  __TEXT.__text: 0x52440
+3288.80.7.0.0
+  __TEXT.__text: 0x52490
   __TEXT.__auth_stubs: 0x800
-  __TEXT.__cstring: 0x11064
+  __TEXT.__cstring: 0x11071
   __TEXT.__const: 0x8418
   __TEXT.__unwind_info: 0xb50
   __DATA_CONST.__const: 0x838

   - /usr/lib/libutil.dylib
   Functions: 757
   Symbols:   143
-  CStrings:  1404
+  CStrings:  1405
 
Functions:
~ sub_100028380 : 888 -> 908
~ sub_1000306fc -> sub_100030710 : 1540 -> 1556
~ sub_100032d48 -> sub_100032d6c : 2680 -> 2696
~ sub_1000337c0 -> sub_1000337f4 : 40 -> 68
CStrings:
+ "3288.80.7"
+ "btree_level_count"
- "3288.60.11.0.1"
```
