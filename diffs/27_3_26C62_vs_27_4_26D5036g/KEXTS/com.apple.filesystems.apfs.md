## com.apple.filesystems.apfs

> `com.apple.filesystems.apfs`

```diff

-3288.60.11.0.1
+3288.80.7.0.0
   __TEXT.__const: 0xa00
-  __TEXT.__cstring: 0x553e2
-  __TEXT_EXEC.__text: 0x1645c0
+  __TEXT.__cstring: 0x553e1
+  __TEXT_EXEC.__text: 0x164618
   __TEXT_EXEC.__auth_stubs: 0x2630
-  __DATA.__data: 0x7bc
+  __DATA.__data: 0x7c4
   __DATA.__bss: 0xb10
   __DATA_CONST.__mod_init_func: 0x10
   __DATA_CONST.__mod_term_func: 0x10

   __DATA_CONST.__auth_got: 0x1318
   __DATA_CONST.__got: 0x160
   __DATA_CONST.__auth_ptr: 0x8
-  Functions: 2509
-  Symbols:   4576
+  Functions: 2510
+  Symbols:   4577
   CStrings:  7334
 
Symbols:
+ _bt_merge_up.kalloc_type_view_4606
+ _bt_merge_up.kalloc_type_view_4719
+ _btree_evict_range.kalloc_type_view_7054
+ _btree_evict_range.kalloc_type_view_7198
+ _btree_iterate_nodes.kalloc_type_view_6484
+ _btree_iterate_nodes.kalloc_type_view_6633
+ _btree_level_count
- _bt_merge_up.kalloc_type_view_4602
- _bt_merge_up.kalloc_type_view_4715
- _btree_evict_range.kalloc_type_view_7040
- _btree_evict_range.kalloc_type_view_7191
- _btree_iterate_nodes.kalloc_type_view_6480
- _btree_iterate_nodes.kalloc_type_view_6629
Functions:
~ _btree_check_recent_sanity : 1504 -> 1484
~ _btree_node_init_ext : 2072 -> 2092
+ _btree_level_count
~ _btree_iterate_nodes : 1588 -> 1576
CStrings:
+ "2026/12/04"
+ "23:09:22"
+ "3288.80.7"
+ "Dec  4 2026"
+ "apfs-3288.80.7"
+ "btree_level_count"
- "15:33:18"
- "15:33:19"
- "2026/11/14"
- "3288.60.11.0.1"
- "Nov 14 2026"
- "apfs-3288.60.11.0.1"
```
