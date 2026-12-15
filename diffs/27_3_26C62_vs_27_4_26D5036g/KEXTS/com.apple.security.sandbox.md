## com.apple.security.sandbox

> `com.apple.security.sandbox`

```diff

-3051.61.1.0.0
+3051.80.11.0.0
   __TEXT.__os_log: 0x27c2
   __TEXT.__const: 0x22857
   __TEXT.__cstring: 0x7e19
-  __TEXT_EXEC.__text: 0x53134
+  __TEXT_EXEC.__text: 0x531bc
   __TEXT_EXEC.__auth_stubs: 0x15d0
   __DATA.__data: 0x3b0
   __DATA.__bss: 0x80124
Symbols:
+ _free_queued_events.kalloc_type_view_1568
+ _mount_info_alloc.kalloc_type_view_1931
+ _mount_info_release.kalloc_type_view_1966
+ _pending_swap_begin.kalloc_type_view_2155
+ _pending_swap_release.kalloc_type_view_2105
+ _schedule_microstackshot.kalloc_type_view_1762
+ _schedule_microstackshot.kalloc_type_view_1790
+ _schedule_microstackshot.kalloc_type_view_1813
+ _storage_class_for_vnode.kalloc_type_view_3816
+ _storage_class_for_vnode.kalloc_type_view_3827
+ _submit_queued_events_to_sandboxd.kalloc_type_view_1652
+ _thread_ustackshot_destroy.kalloc_type_view_1728
+ _thread_ustackshot_destroy.kalloc_type_view_1731
- _free_queued_events.kalloc_type_view_1559
- _mount_info_alloc.kalloc_type_view_1872
- _mount_info_release.kalloc_type_view_1907
- _pending_swap_begin.kalloc_type_view_2146
- _pending_swap_release.kalloc_type_view_2101
- _schedule_microstackshot.kalloc_type_view_1753
- _schedule_microstackshot.kalloc_type_view_1781
- _schedule_microstackshot.kalloc_type_view_1804
- _storage_class_for_vnode.kalloc_type_view_3789
- _storage_class_for_vnode.kalloc_type_view_3800
- _submit_queued_events_to_sandboxd.kalloc_type_view_1643
- _thread_ustackshot_destroy.kalloc_type_view_1719
- _thread_ustackshot_destroy.kalloc_type_view_1722
Functions:
~ _swap_vnode_label_macl_ref : 140 -> 148
~ _hook_vnode_label_copy : 124 -> 164
~ _hook_vnode_notify_begin_rename_swap : 224 -> 276
~ _transfer_entries_to_file : 392 -> 396
~ _macl_copy_for_vnode : 2344 -> 2376
```
