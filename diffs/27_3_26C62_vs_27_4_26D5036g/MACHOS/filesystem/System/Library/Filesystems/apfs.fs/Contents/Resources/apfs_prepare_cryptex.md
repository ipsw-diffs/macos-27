## apfs_prepare_cryptex

> `/System/Library/Filesystems/apfs.fs/Contents/Resources/apfs_prepare_cryptex`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-3288.60.11.0.1
-  __TEXT.__text: 0x6fce8
+3288.80.7.0.0
+  __TEXT.__text: 0x6fd38
   __TEXT.__auth_stubs: 0x840
   __TEXT.__const: 0xc4fa
-  __TEXT.__cstring: 0x18556
+  __TEXT.__cstring: 0x18563
   __TEXT.__unwind_info: 0xf88
   __DATA_CONST.__const: 0x1140
   __DATA_CONST.__cfstring: 0x160

   - /usr/lib/libutil.dylib
   Functions: 1028
   Symbols:   148
-  CStrings:  2097
+  CStrings:  2098
 
Functions:
~ sub_1000160c0 : 888 -> 908
~ sub_10001e454 -> sub_10001e468 : 1540 -> 1556
~ sub_100020aa0 -> sub_100020ac4 : 2680 -> 2696
~ sub_100021518 -> sub_10002154c : 40 -> 68
CStrings:
+ "3288.80.7"
+ "btree_level_count"
- "3288.60.11.0.1"
```
