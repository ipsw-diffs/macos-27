## rsync

> `/usr/bin/rsync`

### Sections with Same Size but Changed Content

- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA.__data`

```diff

 189.61.1.0.0
-  __TEXT.__text: 0x47aa0
+  __TEXT.__text: 0x47f8c
   __TEXT.__auth_stubs: 0xcc0
   __TEXT.__const: 0x57a0
-  __TEXT.__cstring: 0x7c71
-  __TEXT.__oslogstring: 0x302c
-  __TEXT.__unwind_info: 0x1318
+  __TEXT.__cstring: 0x7ce9
+  __TEXT.__oslogstring: 0x30a4
+  __TEXT.__unwind_info: 0x1328
   __TEXT.__eh_frame: 0x50
   __DATA_CONST.__const: 0x18c8
   __DATA_CONST.__auth_got: 0x660

   - /usr/lib/libresolv.9.dylib
   - /usr/lib/libsbuf.dylib
   - /usr/lib/libutil.dylib
-  Functions: 1210
+  Functions: 1216
   Symbols:   228
-  CStrings:  1536
+  CStrings:  1540
 
CStrings:
+ "%s: parent %s is missing or not a directory"
+ "%s: parent %s is not a directory"
+ "%s: path too long"
+ "flist_recv_check_parents"
```
