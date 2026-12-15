## ContactsPersistence

> `/System/Library/PrivateFrameworks/ContactsPersistence.framework/Versions/A/ContactsPersistence`

```diff

-3846.300.54.0.0
-  __TEXT.__text: 0x4dec4
-  __TEXT.__objc_methlist: 0x534c
+3846.400.11.0.0
+  __TEXT.__text: 0x4e32c
+  __TEXT.__objc_methlist: 0x535c
   __TEXT.__const: 0xcd8
-  __TEXT.__cstring: 0x30ef
-  __TEXT.__oslogstring: 0x335a
+  __TEXT.__cstring: 0x30cf
+  __TEXT.__oslogstring: 0x344a
   __TEXT.__gcc_except_tab: 0x6e4
   __TEXT.__constg_swiftt: 0x86c
   __TEXT.__swift5_typeref: 0x537

   __TEXT.__swift5_types: 0x54
   __TEXT.__swift5_protos: 0xc
   __TEXT.__swift5_capture: 0x60
-  __TEXT.__unwind_info: 0x1ea0
+  __TEXT.__unwind_info: 0x1ea8
   __TEXT.__eh_frame: 0xc8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x108
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x32b0
+  __DATA_CONST.__objc_selrefs: 0x32c0
   __DATA_CONST.__objc_protorefs: 0x50
   __DATA_CONST.__objc_superrefs: 0x210
   __DATA_CONST.__objc_arraydata: 0x88
   __DATA_CONST.__got: 0x878
-  __AUTH_CONST.__const: 0x2050
-  __AUTH_CONST.__cfstring: 0x4060
+  __AUTH_CONST.__const: 0x2020
+  __AUTH_CONST.__cfstring: 0x4040
   __AUTH_CONST.__objc_const: 0xb620
   __AUTH_CONST.__objc_arrayobj: 0x60
   __AUTH_CONST.__objc_intobj: 0xa8

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 2327
-  Symbols:   5465
-  CStrings:  849
+  Functions: 2329
+  Symbols:   5466
+  CStrings:  851
 
Symbols:
+ -[CNCDDatabasePreparationTask cleanUpDuplicateInfoObjectsIfNeeded]
+ -[CNCDDuplicateInfoCleanupMigrator objectIDsToRemove]
+ -[CNCDDuplicateInfoCleanupMigrator setObjectIDsToRemove:]
+ _OBJC_IVAR_$_CNCDDuplicateInfoCleanupMigrator._objectIDsToRemove
+ _objc_msgSend$cleanUpDuplicateInfoObjectsIfNeeded
+ _objc_msgSend$isDeleted
+ _objc_msgSend$objectIDsToRemove
+ _objc_msgSend$setObjectIDsToRemove:
+ _objc_msgSend$subarrayWithRange:
- -[CNCDDuplicateInfoCleanupMigrator recordsToRemove]
- -[CNCDDuplicateInfoCleanupMigrator setRecordsToRemove:]
- _OBJC_IVAR_$_CNCDDuplicateInfoCleanupMigrator._recordsToRemove
- ___56-[CNCDDuplicateInfoCleanupMigrator removeInvalidRecords]_block_invoke
- ___block_descriptor_40_e8_32s_e18_v16?0"ABCDInfo"8l
- _objc_msgSend$fetchedContainerInManagedObjectContext:store:
- _objc_msgSend$mutableArrayValueForKey:
- _objc_msgSend$recordsToRemove
CStrings:
+ "Found %lu ABCDInfo objects without a container. Will remove them."
+ "Found 1 ABCDInfo object without a container. Will remove it."
+ "Not removing ABCDInfo objects without a container: no store to clean up"
+ "Reusing the existing ABCDInfo of store %{public}@"
+ "Will not create an ABCDInfo: its store is not in the coordinator"
+ "Will not create an ABCDInfo: no container for store %{public}@"
- "Duplicate ABCDInfo objects found. Will remove %lu duplicate instances."
- "Duplicate ABCDInfo objects found. Will remove 1 duplicate instance."
- "recordsToRemove"
- "v16@?0@\"ABCDInfo\"8"
```
