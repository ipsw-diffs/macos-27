## ScopedBookmarkAgent

> `/System/Library/CoreServices/ScopedBookmarkAgent`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-609.2.2.0.0
-  __TEXT.__text: 0xc790
-  __TEXT.__auth_stubs: 0xb30
+609.3.3.0.0
+  __TEXT.__text: 0xc608
+  __TEXT.__auth_stubs: 0xb20
   __TEXT.__objc_stubs: 0xca0
   __TEXT.__objc_methlist: 0x208
-  __TEXT.__gcc_except_tab: 0x1180
+  __TEXT.__gcc_except_tab: 0x1164
   __TEXT.__const: 0x8c
   __TEXT.__objc_methname: 0xad8
-  __TEXT.__cstring: 0x12b5
-  __TEXT.__oslogstring: 0x17a4
+  __TEXT.__cstring: 0x1279
+  __TEXT.__oslogstring: 0x1792
   __TEXT.__objc_classname: 0x13
   __TEXT.__objc_methtype: 0x15c
-  __TEXT.__unwind_info: 0x4b8
+  __TEXT.__unwind_info: 0x4b0
   __DATA_CONST.__const: 0x170
-  __DATA_CONST.__cfstring: 0x9a0
+  __DATA_CONST.__cfstring: 0x960
   __DATA_CONST.__objc_classlist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_superrefs: 0x10
   __DATA_CONST.__objc_intobj: 0x18
   __DATA_CONST.__objc_arraydata: 0x28
   __DATA_CONST.__objc_arrayobj: 0x48
-  __DATA_CONST.__auth_got: 0x5a8
+  __DATA_CONST.__auth_got: 0x5a0
   __DATA_CONST.__got: 0x240
   __DATA_CONST.__auth_ptr: 0x10
   __DATA.__objc_const: 0x470

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 199
-  Symbols:   559
-  CStrings:  444
+  Functions: 195
+  Symbols:   557
+  CStrings:  442
 
Symbols:
- _OUTLINED_FUNCTION_14
- _sandbox_query_user_intent_for_process_with_audit_token
CStrings:
+ "/System/Volumes/Data"
+ "19:37:38"
+ "Dec  4 2026"
+ "PID %d: %{public}@ (sandbox_check result=%d)"
+ "Process is not allowed to create bookmark to '/' without access granted to it. Use an open panel to convey intent from the user."
+ "file-issue-extension"
- "18:00:25"
- "Error checking intent for PID %d: %{errno}d"
- "Nov 14 2026"
- "PID %d: %{public}@"
- "Process does not have access to '/'."
- "Process is not allowed to create bookmark to '/' without explicit user intent. Use an open panel to convey intent from the user."
- "Process is not allowed to create bookmark to '/'."
- "file-read-data"
```
