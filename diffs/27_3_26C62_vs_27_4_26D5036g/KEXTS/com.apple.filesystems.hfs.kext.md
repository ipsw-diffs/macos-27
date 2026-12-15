## com.apple.filesystems.hfs.kext

> `com.apple.filesystems.hfs.kext`

```diff

-753.60.5.0.0
+753.80.3.0.0
   __TEXT.__const: 0x1ab0
-  __TEXT.__cstring: 0xaf9f
-  __TEXT_EXEC.__text: 0x4ef3c
+  __TEXT.__cstring: 0xafc9
+  __TEXT_EXEC.__text: 0x4efdc
   __TEXT_EXEC.__auth_stubs: 0x1850
   __DATA.__data: 0x4d0
   __DATA.__common: 0x10

   __DATA_CONST.__auth_ptr: 0x8
   Functions: 510
   Symbols:   1569
-  CStrings:  886
+  CStrings:  887
 
Symbols:
+ _abort_transaction.kalloc_type_view_4662
+ _abort_transaction.kalloc_type_view_4685
+ _finish_end_transaction.kalloc_type_view_4242
+ _finish_end_transaction.kalloc_type_view_4366
+ _hfs_create_attr_btree.kalloc_type_view_724
+ _hfs_create_attr_btree.kalloc_type_view_941
+ _journal_allocate_transaction.kalloc_type_view_2619
+ _journal_allocate_transaction.kalloc_type_view_2623
+ _journal_close.kalloc_type_view_2436
+ _journal_create.kalloc_type_view_1788
+ _journal_create.kalloc_type_view_1902
+ _journal_modify_block_end.kalloc_type_view_2990
+ _journal_open.kalloc_type_view_1960
+ _journal_open.kalloc_type_view_2215
- _abort_transaction.kalloc_type_view_4627
- _abort_transaction.kalloc_type_view_4650
- _finish_end_transaction.kalloc_type_view_4207
- _finish_end_transaction.kalloc_type_view_4331
- _hfs_create_attr_btree.kalloc_type_view_711
- _hfs_create_attr_btree.kalloc_type_view_928
- _journal_allocate_transaction.kalloc_type_view_2600
- _journal_allocate_transaction.kalloc_type_view_2604
- _journal_close.kalloc_type_view_2417
- _journal_create.kalloc_type_view_1782
- _journal_create.kalloc_type_view_1896
- _journal_modify_block_end.kalloc_type_view_2955
- _journal_open.kalloc_type_view_1954
- _journal_open.kalloc_type_view_2196
Functions:
~ _GetBTreeBlock : 492 -> 532
~ _size_up_tbuffer : 360 -> 376
~ _journal_open : 1924 -> 1952
~ _journal_modify_block_end : 1820 -> 1896
CStrings:
+ "jnl: %s: open: jhdr_size looks bad (%d) \n"
```
