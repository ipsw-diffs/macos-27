## revisiond

> `/System/Library/PrivateFrameworks/GenerationalStorage.framework/Versions/A/Support/revisiond`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-413.60.8.0.0
-  __TEXT.__text: 0x334ac
-  __TEXT.__auth_stubs: 0xfe0
-  __TEXT.__objc_stubs: 0x3b80
-  __TEXT.__objc_methlist: 0x15cc
-  __TEXT.__const: 0x278
-  __TEXT.__gcc_except_tab: 0x66c
-  __TEXT.__cstring: 0x6580
-  __TEXT.__objc_methname: 0x41a1
-  __TEXT.__oslogstring: 0x380e
+413.80.9.0.0
+  __TEXT.__text: 0x3b344
+  __TEXT.__auth_stubs: 0x10d0
+  __TEXT.__objc_stubs: 0x3d80
+  __TEXT.__objc_methlist: 0x17e4
+  __TEXT.__const: 0x290
+  __TEXT.__gcc_except_tab: 0x780
+  __TEXT.__cstring: 0x6e12
+  __TEXT.__objc_methname: 0x46a2
+  __TEXT.__oslogstring: 0x39ff
   __TEXT.__objc_classname: 0x1b7
-  __TEXT.__objc_methtype: 0x15c6
-  __TEXT.__unwind_info: 0x1028
-  __DATA_CONST.__const: 0x1360
-  __DATA_CONST.__cfstring: 0x3160
+  __TEXT.__objc_methtype: 0x1604
+  __TEXT.__unwind_info: 0x1188
+  __DATA_CONST.__const: 0x1460
+  __DATA_CONST.__cfstring: 0x39c0
   __DATA_CONST.__objc_classlist: 0x88
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x50

   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_classrefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x80
-  __DATA_CONST.__objc_intobj: 0x1b0
+  __DATA_CONST.__objc_intobj: 0x150
   __DATA_CONST.__objc_arraydata: 0x18
   __DATA_CONST.__objc_arrayobj: 0x18
   __DATA_CONST.__objc_dictobj: 0x28
-  __DATA_CONST.__auth_got: 0x800
-  __DATA_CONST.__got: 0x2c0
-  __DATA.__objc_const: 0x32d0
-  __DATA.__objc_selrefs: 0x11f0
-  __DATA.__objc_ivar: 0x1f8
+  __DATA_CONST.__auth_got: 0x878
+  __DATA_CONST.__got: 0x2d0
+  __DATA.__objc_const: 0x33a8
+  __DATA.__objc_selrefs: 0x1368
+  __DATA.__objc_ivar: 0x200
   __DATA.__objc_data: 0x550
   __DATA.__data: 0x498
-  __DATA.__bss: 0xf8
+  __DATA.__bss: 0x110
   __DATA.__common: 0x8
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libprequelite.dylib
   - /usr/lib/libsqlite3.dylib
-  Functions: 1033
-  Symbols:   353
-  CStrings:  1840
+  Functions: 1132
+  Symbols:   369
+  CStrings:  1985
 
Symbols:
+ _OBJC_CLASS_$_NSAssertionHandler
+ _dispatch_get_specific
+ _dispatch_queue_set_specific
+ _dup
+ _fclonefileat
+ _fcopyfile
+ _getattrlistbulk
+ _malloc_type_realloc
+ _mkdtempat_np
+ _os_variant_has_internal_content
+ _readlinkat
+ _renameatx_np
+ _strchr
+ _strndup
+ _strnlen
+ _strsep
+ _symlinkat
+ _unlinkat
- _chflags
- _renameat
CStrings:
+ "\"%s\" changed while being relocated"
+ "\"%s\" changed while being renamed"
+ "\"%s\" changed while being walked"
+ "\"%s\" is nested too deeply"
+ "\"%s\" is not relative"
+ "\"%s\" is not the directory that was just created"
+ "\"%s\" is on a different device"
+ "%llx"
+ "%s/%@/%llx"
+ "%s/%llx"
+ "."
+ ".."
+ "19:46:09"
+ "?"
+ "@\"NSObject\""
+ "B40@?0i8r*12i20r^{stat=iSSQIIi{timespec=qq}{timespec=qq}{timespec=qq}{timespec=qq}qqiIIi[2q]}24^@32"
+ "Dec  4 2026"
+ "PRAGMA cache_size = %d"
+ "PRAGMA cache_spill = %d"
+ "PRAGMA wal_autocheckpoint = %d"
+ "T@\"GSLibraryState\",&,N,V_state"
+ "T@\"NSMutableDictionary\",&,N"
+ "T@\"NSMutableDictionary\",&,N,V_metainfo"
+ "T@\"NSObject<OS_dispatch_group>\",&,N,V_operationsGroup"
+ "T@\"NSObject<OS_dispatch_queue>\",R,N,V_backgroundQueue"
+ "T@\"NSObject<OS_dispatch_queue>\",R,N,V_queue"
+ "T@\"NSString\",&,N,V_dbPath"
+ "T@\"NSString\",&,N,V_libraryRoot"
+ "T@\"NSString\",&,N,V_purgatoryPath"
+ "T@\"NSString\",&,N,V_stagingPath"
+ "T@\"NSUUID\",&,N,V_volumeUUID"
+ "T@\"PQLConnection\",&,N,V_db"
+ "TB,N,V_isEnabled"
+ "TB,N,V_isReadOnly"
+ "TB,N,V_isRootFS"
+ "TB,R,N,V_runsAsRoot"
+ "T^{__CSChunkStore=},N"
+ "Ti,N"
+ "Ti,N,V_device"
+ "[ERROR] %s: too many retries\n; error %d (%s)"
+ "[ERROR] Failed to empty purgatory: %@"
+ "[ERROR] Failed to empty the staging directory: %@"
+ "[ERROR] Failed to forsake %@: %@"
+ "[ERROR] Failed to make storage directory component \"%@\""
+ "[ERROR] Failed to open the purgatory directory: %d (%s)"
+ "[ERROR] Failed to remove the submitted item %@: %@"
+ "[ERROR] Failed to roll back the namespace move of %@: %@"
+ "[ERROR] Generation already exists at the path \"%@/%@\". Failing.\n"
+ "[ERROR] Unable to open staging directory for cleanup: %@"
+ "[WARNING] Couldn't open staging directory for %@"
+ "[WARNING] Failed to remove staging prefix %@: %@"
+ "[WARNING] Staging prefix %@ is not in the staging directory, leaving it alone"
+ "_createQueuesTargetingDatabase:libraryQueueLabel:backgroundQueueLabel:"
+ "_currentPath"
+ "_currentPathWithComponents:"
+ "_currentSandboxHandle"
+ "_deregisterFromVolumeManager"
+ "_forsakeRelativePath:"
+ "_initForSubclasses"
+ "_installCorruptionHandlerForDatabase:"
+ "_libraryOverride"
+ "_openPurgatoryDirectory"
+ "_openStagingDirectoryFromAnyContext:"
+ "_openStagingDirectoryWithError:"
+ "_openStorageDirectoryForGenerationNamed:storageID:clientID:forUID:makePublic:relativePath:error:"
+ "_removePurgatoryContents"
+ "_removeStagingContentsByDescriptor:"
+ "_runsAsRoot"
+ "_setInitialPowerIsOK:"
+ "_stateLock"
+ "acl_init failed"
+ "arrayWithObject:"
+ "backgroundQueue"
+ "cannot archive \"%s\": unsupported file type"
+ "cannot relocate \"%s\": unsupported file type"
+ "cannot set wal_autocheckpoint to %d"
+ "chunkStore"
+ "chunkStore must only be set once, during initialization"
+ "clonefile(\"%s\", \"%s\") failed"
+ "com.apple.GenerationalStorage"
+ "componentsJoinedByString:"
+ "could not fully remove \"%s\": \"%s\" failed: %s"
+ "currentHandler"
+ "db"
+ "db.cachesize"
+ "db.walautocheckpoint"
+ "dbPath"
+ "destination of \"%s\" changed while being copied"
+ "directory permissions did not stick"
+ "directory still carries an ACL"
+ "failed to clear the ACL"
+ "failed to copy \"%s\""
+ "failed to create \"%s\""
+ "failed to create scratch directory"
+ "failed to create staging prefix"
+ "failed to open \"%s\""
+ "failed to open %@"
+ "failed to open chunk store directory in %@"
+ "failed to open directory \"%s\""
+ "failed to open parent of \"%s\""
+ "failed to open scratch directory"
+ "failed to open staging directory"
+ "failed to open staging prefix"
+ "failed to open the staged item's container"
+ "failed to read directory \"%s\""
+ "failed to read the directory"
+ "failed to unlink the shared entry \"%s\" from purgatory"
+ "fchmod failed"
+ "fchown failed"
+ "fchownat(\"%s\") failed"
+ "fcopyfile(\"%s\") failed"
+ "fstat failed"
+ "fstat failed on destination directory"
+ "fstat failed on directory"
+ "fstat failed on scratch directory"
+ "fstat failed on staging directory"
+ "fstat failed on staging prefix"
+ "fstat failed on the library directory"
+ "fstat failed on the staged item's container"
+ "fstat(\"%s\") failed"
+ "fstatat(\"%s\") failed"
+ "generation item \"%s\" changed while being archived"
+ "getFileSystemRepresentation:maxLength:"
+ "handleFailureInMethod:object:file:lineNumber:description:"
+ "i24@0:8^@16"
+ "i64@0:8@16q24@32I40B44^@48^@56"
+ "initWithTarget:"
+ "ino.%llu"
+ "ino.%llu.%d"
+ "invalid entry name \"%s\""
+ "invalidationQueue"
+ "invokeWithTarget:"
+ "libDirfd"
+ "libDirfd must only be set once, during initialization"
+ "library is invalidated"
+ "library is not open"
+ "library unavailable"
+ "metainfo"
+ "mkdir(\"%s\") failed"
+ "mkdirat(\"%s\") failed"
+ "operationsGroup"
+ "pendingDeleteDocuments"
+ "powerIsOK"
+ "purgatoryPath"
+ "queue"
+ "queue/backgroundQueue must only be created once, during initialization"
+ "readlinkat(\"%s\") failed"
+ "rename(\"%s\", \"%s\") failed"
+ "rename(%@, %@) failed"
+ "runsAsRoot"
+ "scratch directory is on a different device"
+ "setChunkStore:"
+ "setDb:"
+ "setDbPath:"
+ "setDevice:"
+ "setIsEnabled:"
+ "setIsReadOnly:"
+ "setIsRootFS:"
+ "setLibDirfd:"
+ "setLibraryRoot:"
+ "setMetainfo:"
+ "setOperationsGroup:"
+ "setPendingDeleteDocuments:"
+ "setPurgatoryPath:"
+ "setStagingPath:"
+ "setState:"
+ "setVolDirFd:"
+ "setVolumeUUID:"
+ "staged item is on a different device"
+ "staging directory is on a different device"
+ "staging prefix is not the directory that was just created"
+ "staging prefix is on a different device"
+ "staging prefix name too long"
+ "staging requires root"
+ "strdup failed"
+ "symlinkat(\"%s\") failed"
+ "unable to create staging directory"
+ "v20@0:8i16"
+ "v24@0:8^{__CSChunkStore=}16"
+ "v40@0:8@16r*24r*32"
+ "volDirFd must only be set once, during initialization"
- "%@/%s/%llx"
- "-[GSClient deleteImportCookieDataForVolumeAtURL:reply:]"
- "/%@/%llx"
- "/%llx/%@"
- "/System/Volumes/Data/.DocumentRevisions-V100/fpfs_import_cookie"
- "/ino.%lld"
- "17:59:56"
- "3"
- "@48@0:8@16q24@32I40B44"
- "Nov 14 2026"
- "PRAGMA cache_size = 512"
- "PRAGMA cache_spill = 2048"
- "PRAGMA wal_autocheckpoint = 4000"
- "T@\"GSLibraryState\",R,N,V_state"
- "T@\"NSString\",R,N,V_libraryRoot"
- "T@\"NSString\",R,N,V_stagingPath"
- "T@\"NSUUID\",R,N,V_volumeUUID"
- "TB,R,N,V_isEnabled"
- "TB,R,N,V_isReadOnly"
- "TB,R,N,V_isRootFS"
- "Ti,R,N,V_volDirFd"
- "Unable to create new storage path for generation"
- "Unable to make storage path"
- "[DEBUG] %s reply(%i)"
- "[ERROR] Failed to create destination path \"%@\": %@"
- "[ERROR] Failed to make storage directory at \"%@\": %@"
- "[ERROR] Generation already exists at the path \"%@\". Failing.\n"
- "_forsakePath:"
- "cannot set wal_autocheckpoint to 4000"
- "deleteImportCookieDataForVolumeAtURL:reply:"
- "fileSystemFileNumber"
- "makeStoragePathForGenerationNamed:storageID:clientID:forUID:makePublic:"
- "openAtURL:sharedCache:error:"
- "rename(%@, %@s) failed"
- "stringByAppendingFormat:"
- "v32@0:8@\"NSURL\"16@?<v@?B>24"
```
