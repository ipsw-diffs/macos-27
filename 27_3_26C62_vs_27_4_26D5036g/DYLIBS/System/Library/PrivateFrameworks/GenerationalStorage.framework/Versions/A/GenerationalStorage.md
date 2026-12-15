## GenerationalStorage

> `/System/Library/PrivateFrameworks/GenerationalStorage.framework/Versions/A/GenerationalStorage`

```diff

-413.60.8.0.0
-  __TEXT.__text: 0x1a998
-  __TEXT.__objc_methlist: 0xe1c
-  __TEXT.__const: 0x148
-  __TEXT.__cstring: 0x15c5
-  __TEXT.__gcc_except_tab: 0x55c
-  __TEXT.__oslogstring: 0x864
-  __TEXT.__unwind_info: 0x898
+413.80.9.0.0
+  __TEXT.__text: 0x201a0
+  __TEXT.__objc_methlist: 0xe5c
+  __TEXT.__const: 0x160
+  __TEXT.__cstring: 0x1aef
+  __TEXT.__gcc_except_tab: 0x540
+  __TEXT.__oslogstring: 0x891
+  __TEXT.__unwind_info: 0x938
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x948
+  __DATA_CONST.__objc_selrefs: 0x960
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_classrefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x58
-  __DATA_CONST.__objc_arraydata: 0x90
-  __DATA_CONST.__got: 0x188
-  __AUTH_CONST.__const: 0x7f0
-  __AUTH_CONST.__cfstring: 0x1460
-  __AUTH_CONST.__objc_const: 0x18f8
+  __DATA_CONST.__objc_arraydata: 0x78
+  __DATA_CONST.__got: 0x190
+  __AUTH_CONST.__const: 0x820
+  __AUTH_CONST.__cfstring: 0x19a0
+  __AUTH_CONST.__objc_const: 0x1910
   __AUTH_CONST.__objc_intobj: 0x120
-  __AUTH_CONST.__objc_arrayobj: 0x90
-  __AUTH_CONST.__auth_got: 0x4d0
+  __AUTH_CONST.__objc_arrayobj: 0x78
+  __AUTH_CONST.__auth_got: 0x560
   __AUTH.__objc_data: 0x50
-  __DATA.__objc_ivar: 0xec
+  __DATA.__objc_ivar: 0xf0
   __DATA.__common: 0x8
-  __DATA.__bss: 0x9
+  __DATA.__bss: 0x39
   __DATA_DIRTY.__objc_data: 0x370
   __DATA_DIRTY.__data: 0x3c8
-  __DATA_DIRTY.__bss: 0xb0
+  __DATA_DIRTY.__bss: 0x90
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 509
-  Symbols:   1200
-  CStrings:  262
+  Functions: 547
+  Symbols:   1261
+  CStrings:  308
 
Symbols:
+ +[GSPermanentStorage invalidationQueue]
+ +[GSStagingPrefix invalidationQueue]
+ -[GSDaemonProxySync initWithTarget:]
+ -[GSStagingPrefix _currentPathWithComponents:]
+ -[GSStagingPrefix _currentPath]
+ -[GSStagingPrefix _currentSandboxHandle]
+ GCC_except_table16
+ GCC_except_table20
+ GCC_except_table37
+ GCC_except_table43
+ GCC_except_table46
+ _GSArchiveTreeAt
+ _GSCheckEntryName
+ _GSForsakeEntryAt
+ _GSLibraryOpenDatabaseDirectory
+ _GSLockDownDirectoryFD
+ _GSOpenOrMakeDirectoryAt
+ _GSRealPathForFD
+ _GSRelocateTreeAt
+ _GSRemoveContentsAt
+ _GSRemoveTreeAt
+ _GSRemoveTreeAtWithChunkStore
+ _GSRenameAt
+ _OBJC_IVAR_$_GSStagingPrefix._stateLock
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ __ArchiveItemAt
+ __GSCopyTreeAt
+ __GSFreeNames
+ __GSFullPathURL
+ __GSOpenEntryAt
+ __GSOpenParentDirectory
+ __GSOpenVerifiedDirectoryAt
+ __GSOpenWalkedEntryAt
+ __GSOriginalPermsDecode
+ __GSOriginalPermsEncode
+ __GSPrepareDirectoryForRemoval
+ __GSPushDirFrame
+ __GSReadDirectoryNames
+ __GSRemoveLeafAt
+ __GSReopenFrameAt
+ __GSVolumeSupportsClone
+ __GSWalkTreeAt
+ __OBJC_$_CLASS_METHODS_GSStagingPrefix
+ ___26+[GSDaemonProxySync proxy]_block_invoke
+ ___36+[GSStagingPrefix invalidationQueue]_block_invoke
+ ___39+[GSPermanentStorage invalidationQueue]_block_invoke
+ ___GSArchiveTreeAt_block_invoke
+ ____GSCopyTreeAt_block_invoke
+ ___block_descriptor_45_e8_32r_e99_B40?0i8r*12i20r^{stat=iSSQIIi{timespec=qq}{timespec=qq}{timespec=qq}{timespec=qq}qqiIIi[2q]}24^32l
+ ___block_descriptor_68_e8_32r40r48r_e99_B40?0i8r*12i20r^{stat=iSSQIIi{timespec=qq}{timespec=qq}{timespec=qq}{timespec=qq}qqiIIi[2q]}24^32l
+ ___block_descriptor_76_e8_32r40r48r56r_e99_B40?0i8r*12i20r^{stat=iSSQIIi{timespec=qq}{timespec=qq}{timespec=qq}{timespec=qq}qqiIIi[2q]}24^32l
+ ___copy_helper_block_e8_32r40r48r
+ ___copy_helper_block_e8_32r40r48r56r
+ ___destroy_helper_block_e8_32r40r48r
+ ___destroy_helper_block_e8_32r40r48r56r
+ _acl_init
+ _fchown
+ _fchownat
+ _fclonefileat
+ _fcntl
+ _fcopyfile
+ _fstatat
+ _getattrlistbulk
+ _invalidationQueue.onceToken
+ _invalidationQueue.queue
+ _malloc_type_realloc
+ _mkdirat
+ _objc_msgSend$_currentPath
+ _objc_msgSend$_currentPathWithComponents:
+ _objc_msgSend$_currentSandboxHandle
+ _objc_msgSend$initWithTarget:
+ _objc_msgSend$invalidationQueue
+ _objc_msgSend$invokeWithTarget:
+ _openat
+ _readlinkat
+ _renameatx_np
+ _sLiveNameBytes
+ _sLiveNames
+ _strdup
+ _strndup
+ _strnlen
+ _strsep
+ _symlinkat
+ _unlinkat
- -[GSStorageManager _pathsOfAdditionsInNamespace:underPath:error:]
- -[GSStorageManager deleteImportCookieDataForVolumeAtURL:]
- GCC_except_table15
- GCC_except_table28
- GCC_except_table36
- GCC_except_table42
- GCC_except_table48
- GCC_except_table56
- _GSCloneTree
- ___31-[GSStagingPrefix _invalidate:]_block_invoke_2
- ___33-[GSPermanentStorage _invalidate]_block_invoke_2
- ___57-[GSStorageManager deleteImportCookieDataForVolumeAtURL:]_block_invoke
- ___65-[GSStorageManager _pathsOfAdditionsInNamespace:underPath:error:]_block_invoke
- ___block_descriptor_40_e8_32r_e8_v12?0B8l
- ___block_descriptor_56_e8_32s40s48r_e32_v32?0"NSArray"816"NSError"24l
- ___copy_helper_block_e8_32s40s48r
- ___destroy_helper_block_e8_32s40s48r
- __invalidate.invalidationQueue
- __invalidate.onceToken
- __invalidate:.invalidationQueue
- __invalidate:.onceToken
- _chflags
- _objc_msgSend$deleteImportCookieDataForVolumeAtURL:reply:
- _objc_msgSend$forwardInvocation:
CStrings:
+ "\"%s\" changed while being relocated"
+ "\"%s\" changed while being renamed"
+ "\"%s\" changed while being walked"
+ "\"%s\" is nested too deeply"
+ "\"%s\" is not relative"
+ "\"%s\" is not the directory that was just created"
+ "\"%s\" is on a different device"
+ ".."
+ "?"
+ "B40@?0i8r*12i20r^{stat=iSSQIIi{timespec=qq}{timespec=qq}{timespec=qq}{timespec=qq}qqiIIi[2q]}24^@32"
+ "[ERROR] %s: too many retries\n; error %d (%s)"
+ "acl_init failed"
+ "cannot archive \"%s\": unsupported file type"
+ "cannot relocate \"%s\": unsupported file type"
+ "clonefile(\"%s\", \"%s\") failed"
+ "could not fully remove \"%s\": \"%s\" failed: %s"
+ "destination of \"%s\" changed while being copied"
+ "directory permissions did not stick"
+ "directory still carries an ACL"
+ "failed to clear the ACL"
+ "failed to copy \"%s\""
+ "failed to create \"%s\""
+ "failed to open \"%s\""
+ "failed to open directory \"%s\""
+ "failed to open parent of \"%s\""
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
+ "fstat failed on the library directory"
+ "fstat(\"%s\") failed"
+ "fstatat(\"%s\") failed"
+ "generation item \"%s\" changed while being archived"
+ "ino.%llu"
+ "ino.%llu.%d"
+ "invalid entry name \"%s\""
+ "mkdir(\"%s\") failed"
+ "mkdirat(\"%s\") failed"
+ "readlinkat(\"%s\") failed"
+ "rename(\"%s\", \"%s\") failed"
+ "strdup failed"
+ "symlinkat(\"%s\") failed"
- "3"
- "v12@?0B8"
```
