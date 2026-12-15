## KeychainMigration

> `/System/Library/Frameworks/Security.framework/Versions/Current/Resources/KeychainMigration.bundle/Contents/MacOS/KeychainMigration`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__DATA_CONST.__auth_got`
- `__DATA_CONST.__got`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`

```diff

-62460.61.3.0.0
-  __TEXT.__text: 0x6d4
+62460.80.43.0.0
+  __TEXT.__text: 0x72c
   __TEXT.__auth_stubs: 0x60
   __TEXT.__objc_stubs: 0x2c0
   __TEXT.__objc_methlist: 0x20
   __TEXT.__const: 0x48
-  __TEXT.__cstring: 0x289
+  __TEXT.__cstring: 0x257
   __TEXT.__objc_classname: 0x14
   __TEXT.__objc_methname: 0x244
   __TEXT.__objc_methtype: 0x10
-  __TEXT.__unwind_info: 0x60
-  __DATA_CONST.__cfstring: 0x140
+  __TEXT.__unwind_info: 0x70
+  __DATA_CONST.__const: 0x48
+  __DATA_CONST.__cfstring: 0x160
   __DATA_CONST.__objc_classlist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__auth_got: 0x38

   - /System/Library/PrivateFrameworks/SystemMigrationUtils.framework/Versions/A/SystemMigrationUtils
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 2
-  Symbols:   24
-  CStrings:  38
+  Functions: 4
+  Symbols:   27
+  CStrings:  41
 
Symbols:
+ _KeychainMigrateProtectedEntropy
+ _KeychainProtectedEntropyDirectory
+ __NSConcreteGlobalBlock
CStrings:
+ "-[KeychainMigratorMac run]_block_invoke"
+ "/private/var/db/SystemKeys/"
+ "KeychainMigratorMac %@"
+ "copied file: %@"
+ "could not get target directory on file system."
+ "failed to copy file %@: %@"
+ "failed to create target directory: %@"
+ "failed to enumerate source directory: %@"
+ "migrated %lu files. systemKeyDir=%@, source=%@, target=%@"
+ "nothing to move from source file system."
+ "v16@?0@\"NSString\"8"
- "/var/db/SystemKeys/"
- "KeychainMigratorMac copied file: %@"
- "KeychainMigratorMac could not get target directory on file system."
- "KeychainMigratorMac failed to copy file %@: %@"
- "KeychainMigratorMac failed to create target directory: %@"
- "KeychainMigratorMac failed to enumerate source directory: %@"
- "KeychainMigratorMac migrated %lu files. systemKeyDir=%@, source=%@, target=%@"
- "KeychainMigratorMac nothing to move from source file system."
```
