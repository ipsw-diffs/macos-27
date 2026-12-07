## mds

> `/System/Library/Frameworks/CoreServices.framework/Versions/Current/Frameworks/Metadata.framework/Versions/Current/Support/mds`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__objc_methlist`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__dof_mds`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 2465.2.13.400.0
-  __TEXT.__text: 0x16a72c
-  __TEXT.__auth_stubs: 0x3d40
+  __TEXT.__text: 0x16ade0
+  __TEXT.__auth_stubs: 0x3d30
   __TEXT.__objc_stubs: 0xd2c0
   __TEXT.__init_offsets: 0x4
   __TEXT.__objc_methlist: 0x8154
   __TEXT.__const: 0x5f30
-  __TEXT.__cstring: 0x19760
-  __TEXT.__objc_methname: 0x11725
+  __TEXT.__cstring: 0x197b6
+  __TEXT.__objc_methname: 0x1175b
   __TEXT.__objc_classname: 0xcdf
-  __TEXT.__objc_methtype: 0x5c56
+  __TEXT.__objc_methtype: 0x5c6f
   __TEXT.__gcc_except_tab: 0x1bbc
-  __TEXT.__oslogstring: 0x13d26
+  __TEXT.__oslogstring: 0x13d78
   __TEXT.__ustring: 0x1f0
   __TEXT.__dof_mds: 0x58d5
-  __TEXT.__unwind_info: 0x79e0
-  __DATA_CONST.__const: 0x19cf8
-  __DATA_CONST.__cfstring: 0xf400
+  __TEXT.__unwind_info: 0x79f8
+  __DATA_CONST.__const: 0x19d38
+  __DATA_CONST.__cfstring: 0xf420
   __DATA_CONST.__objc_classlist: 0x460
   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0xd8

   __DATA_CONST.__objc_arrayobj: 0x1e0
   __DATA_CONST.__objc_dictobj: 0x550
   __DATA_CONST.__objc_intobj: 0x150
-  __DATA_CONST.__auth_got: 0x1eb0
+  __DATA_CONST.__auth_got: 0x1ea8
   __DATA_CONST.__got: 0xac0
   __DATA_CONST.__auth_ptr: 0x190
-  __DATA.__objc_const: 0x19580
+  __DATA.__objc_const: 0x19600
   __DATA.__objc_selrefs: 0x3aa8
-  __DATA.__objc_ivar: 0x18fc
+  __DATA.__objc_ivar: 0x190c
   __DATA.__objc_data: 0x2bc0
   __DATA.__data: 0x3ba0
   __DATA.__crash_info: 0x148
-  __DATA.__bss: 0xb9a8
+  __DATA.__bss: 0xb9b0
   __DATA.__common: 0x8c54
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices

   - /usr/lib/libfakelink.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 9901
-  Symbols:   1319
-  CStrings:  9374
+  Functions: 9907
+  Symbols:   1318
+  CStrings:  9385
 
Symbols:
- _listxattr
CStrings:
+ "/IdentityChanged"
+ "INODE_DEV"
+ "INODE_INO"
+ "INODE_VALID"
+ "IdentityChanged"
+ "IdentityChangedCount"
+ "_identityChanged"
+ "_identityChangedCount"
+ "_inodeIdentity"
+ "doCopyImportInfo pid:%d %d path:%s %p plist:%p found:%d sb:%@ dict:%@"
+ "identity-changed import #%d for %@ vetted(dev:%d ino:%llu); made an isDummy no-op"
+ "{?=\"ino\"Q\"dev\"i\"valid\"B}"
- "doCopyImportInfo pid:%d %d path:%@ %p plist:%p found:%d sb:%@ dict:%@"
```
