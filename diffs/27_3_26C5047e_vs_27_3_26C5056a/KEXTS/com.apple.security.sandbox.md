## com.apple.security.sandbox

> `com.apple.security.sandbox`

```diff

-3051.60.23.0.1
+3051.61.1.0.0
   __TEXT.__os_log: 0x27c2
-  __TEXT.__const: 0x22877
-  __TEXT.__cstring: 0x7e31
-  __TEXT_EXEC.__text: 0x531b0
-  __TEXT_EXEC.__auth_stubs: 0x15e0
-  __DATA.__data: 0x400
-  __DATA.__bss: 0x8012c
+  __TEXT.__const: 0x22857
+  __TEXT.__cstring: 0x7e19
+  __TEXT_EXEC.__text: 0x53134
+  __TEXT_EXEC.__auth_stubs: 0x15d0
+  __DATA.__data: 0x3b0
+  __DATA.__bss: 0x80124
   __DATA_CONST.__const: 0x40d8
   __DATA_CONST.__kalloc_type: 0x1840
   __DATA_CONST.__kalloc_var: 0x550
-  __DATA_CONST.__auth_got: 0xaf0
+  __DATA_CONST.__auth_got: 0xae8
   __DATA_CONST.__got: 0x100
   __DATA_CONST.__auth_ptr: 0x8
-  Functions: 981
-  Symbols:   1971
-  CStrings:  1630
+  Functions: 980
+  Symbols:   1968
+  CStrings:  1629
 
Symbols:
+ _pending_approval_entry_create.kalloc_type_view_1797
+ _pending_approval_entry_create.kalloc_type_view_1804
+ _pending_approval_entry_release.kalloc_type_view_1776
+ _sandcastle_init.kalloc_type_view_3586
- _pending_approval_entry_create.kalloc_type_view_1815
- _pending_approval_entry_create.kalloc_type_view_1822
- _pending_approval_entry_release.kalloc_type_view_1794
- _private_folders_enabled
- _sandcastle_init.kalloc_type_view_3616
- _sysctl__security_mac_sandbox_private_folders_enabled
- _sysctl_sandbox_private_folders_enabled
Functions:
~ _hook_policy_initbsd : 148 -> 136
- _sysctl_sandbox_private_folders_enabled
~ _sandcastle_apply_approval_modifier : 3564 -> 3552
CStrings:
- "private_folders_enabled"
```
