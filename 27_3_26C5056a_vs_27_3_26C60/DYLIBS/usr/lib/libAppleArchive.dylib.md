## libAppleArchive.dylib

> `/usr/lib/libAppleArchive.dylib`

```diff

 469.60.2.0.0
-  __TEXT.__text: 0x83b0c
-  __TEXT.__cstring: 0x1454c
+  __TEXT.__text: 0x83bc4
+  __TEXT.__cstring: 0x14581
   __TEXT.__const: 0x920
   __TEXT.__oslogstring: 0x31
   __TEXT.__unwind_info: 0x10a0

   - /usr/lib/liblzma.5.dylib
   Functions: 1077
   Symbols:   1320
-  CStrings:  2930
+  CStrings:  2932
 
Symbols:
+ __qtn_file_init_with_fd
- __qtn_file_init_with_path
Functions:
~ _AAExtractArchiveOutputStreamSetQuarantine : 200 -> 384
CStrings:
+ "extractStreamSetQuarantine"
+ "qtn_file_init_with_fd: %d"
```
