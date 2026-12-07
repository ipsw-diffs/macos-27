## com.apple.filesystems.nfs

> `com.apple.filesystems.nfs`

```diff

 356.60.5.0.0
-  __TEXT.__cstring: 0x9cc6
+  __TEXT.__cstring: 0x9d1e
   __TEXT.__const: 0x39c
-  __TEXT_EXEC.__text: 0x9dd04
+  __TEXT_EXEC.__text: 0x9dd98
   __TEXT_EXEC.__auth_stubs: 0x1530
   __DATA.__data: 0xf00
   __DATA.__common: 0xee4

   __DATA_CONST.__auth_ptr: 0x8
   Functions: 1000
   Symbols:   1620
-  CStrings:  1159
+  CStrings:  1160
 
Functions:
~ _nfs_vnop_remove : 2172 -> 2320
CStrings:
+ "nfs_vnop_remove: server returned a directory for %.*s [name %s, np 0x%lx, inode %llu] \n"
```
