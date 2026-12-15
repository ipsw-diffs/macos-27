## APFS

> `/System/Library/PrivateFrameworks/APFS.framework/Versions/A/APFS`

```diff

-3288.60.11.0.1
-  __TEXT.__text: 0x56fe4
+3288.80.7.0.0
+  __TEXT.__text: 0x57034
   __TEXT.__const: 0x8540
-  __TEXT.__cstring: 0xeba6
+  __TEXT.__cstring: 0xebb3
   __TEXT.__oslogstring: 0x1467
   __TEXT.__gcc_except_tab: 0x1c
   __TEXT.__unwind_info: 0xda0

   - /usr/lib/libutil.dylib
   Functions: 932
   Symbols:   1151
-  CStrings:  1453
+  CStrings:  1454
 
Functions:
~ _btree_node_sanity_check : 888 -> 908
~ _bt_merge_up : 1544 -> 1564
~ _btree_iterate_nodes : 2696 -> 2708
~ _btree_level_count : 40 -> 68
CStrings:
+ "3288.80.7"
+ "btree_level_count"
- "3288.60.11.0.1"
```
