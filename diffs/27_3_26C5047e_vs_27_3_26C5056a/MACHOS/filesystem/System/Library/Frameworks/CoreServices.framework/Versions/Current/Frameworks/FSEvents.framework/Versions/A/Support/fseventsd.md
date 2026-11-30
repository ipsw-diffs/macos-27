## fseventsd

> `/System/Library/Frameworks/CoreServices.framework/Versions/Current/Frameworks/FSEvents.framework/Versions/A/Support/fseventsd`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`

```diff

-1433.60.1.0.0
-  __TEXT.__text: 0x174bc
-  __TEXT.__auth_stubs: 0xe40
+1433.60.1.0.1
+  __TEXT.__text: 0x1752c
+  __TEXT.__auth_stubs: 0xe50
   __TEXT.__cstring: 0x1056
   __TEXT.__const: 0x1a8
-  __TEXT.__oslogstring: 0x3308
-  __TEXT.__unwind_info: 0x650
+  __TEXT.__oslogstring: 0x3364
+  __TEXT.__unwind_info: 0x658
   __DATA_CONST.__const: 0x318
   __DATA_CONST.__cfstring: 0x4c0
-  __DATA_CONST.__auth_got: 0x720
+  __DATA_CONST.__auth_got: 0x728
   __DATA_CONST.__got: 0xb8
   __DATA_CONST.__auth_ptr: 0x10
   __DATA.__data: 0x232

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 404
-  Symbols:   255
+  Functions: 405
+  Symbols:   256
   CStrings:  483
 
Symbols:
+ _memchr
CStrings:
+ "%s: invalid exclude_path_offsets or unterminated path in exclude_paths_blob (exclude_paths_blobCnt(%d))"
+ "%s: invalid path_offsets or unterminated path in paths_blob (paths_blobCnt(%d))"
+ "%s: num_paths(%d) > MAX_NUM_PATHS || num_exclude_paths(%d) > FSEVENTS_MAX_EXCLUSION_PATHS"
- "%s: exclude_path_offsets[%d] > exclude_paths_blobCnt(%d)"
- "%s: num_paths(%d) > MAX_NUM_PATHS || num_exclude_paths(%d) > MAX_NUM_PATHS*PATH_MAX"
- "%s: path_offsets[%d] > paths_blobCnt(%d)"
```
