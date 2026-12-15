## newfs_apfs

> `/System/Library/Filesystems/apfs.fs/Contents/Resources/newfs_apfs`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-3288.60.11.0.1
-  __TEXT.__text: 0x545c0
+3288.80.7.0.0
+  __TEXT.__text: 0x54610
   __TEXT.__auth_stubs: 0x900
-  __TEXT.__cstring: 0x10766
+  __TEXT.__cstring: 0x10773
   __TEXT.__const: 0x84a1
   __TEXT.__oslogstring: 0x125
   __TEXT.__unwind_info: 0xb88

   - /usr/lib/libutil.dylib
   Functions: 810
   Symbols:   161
-  CStrings:  1395
+  CStrings:  1396
 
Functions:
~ sub_10001cbb0 : 888 -> 908
~ sub_100024f2c -> sub_100024f40 : 1540 -> 1556
~ sub_100027578 -> sub_10002759c : 2680 -> 2696
~ sub_100027ff0 -> sub_100028024 : 40 -> 68
CStrings:
+ "3288.80.7"
+ "btree_level_count"
- "3288.60.11.0.1"
```
