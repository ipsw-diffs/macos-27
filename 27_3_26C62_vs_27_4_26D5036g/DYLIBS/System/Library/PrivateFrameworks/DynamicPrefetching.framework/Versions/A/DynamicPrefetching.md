## DynamicPrefetching

> `/System/Library/PrivateFrameworks/DynamicPrefetching.framework/Versions/A/DynamicPrefetching`

```diff

-4.0.0.0.0
+4.80.2.0.0
   __TEXT.__text: 0x3f54
   __TEXT.__objc_methlist: 0x29c
   __TEXT.__const: 0x12b
   __TEXT.__gcc_except_tab: 0x438
   __TEXT.__cstring: 0x321
-  __TEXT.__oslogstring: 0x639
+  __TEXT.__oslogstring: 0x629
   __TEXT.__unwind_info: 0x320
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
Symbols:
+ __ZN11Prefetching25detected_prefetch_io_tierEv
- __ZN11Prefetching26storage_controller_is_ans2Ev
CStrings:
+ "storage_controller: no known NVMe controller generation matched; defaulting to unknown (non-ANS2)"
- "storage_controller: no known NVMe controller generation matched; defaulting to unknown (Tier-1 prefetch disabled)"
```
