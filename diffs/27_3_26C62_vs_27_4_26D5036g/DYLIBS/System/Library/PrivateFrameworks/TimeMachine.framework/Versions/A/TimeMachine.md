## TimeMachine

> `/System/Library/PrivateFrameworks/TimeMachine.framework/Versions/A/TimeMachine`

```diff

-2616.3.1.0.0
-  __TEXT.__text: 0xb6b40
-  __TEXT.__objc_methlist: 0x5b10
+2616.3.3.0.0
+  __TEXT.__text: 0xb8490
+  __TEXT.__objc_methlist: 0x5c38
   __TEXT.__const: 0x3cc6
   __TEXT.__gcc_except_tab: 0x1f88
-  __TEXT.__cstring: 0xcd9d
+  __TEXT.__cstring: 0xcead
   __TEXT.__ustring: 0xa4
   __TEXT.__oslogstring: 0xb
   __TEXT.__dlopen_cstrs: 0xb0

   __TEXT.__swift_as_ret: 0x168
   __TEXT.__swift_as_cont: 0x20c
   __TEXT.__swift5_protos: 0x10
-  __TEXT.__unwind_info: 0x3860
+  __TEXT.__unwind_info: 0x38b0
   __TEXT.__eh_frame: 0x3594
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
   __DATA_CONST.__const: 0xa90
-  __DATA_CONST.__objc_classlist: 0x2a0
+  __DATA_CONST.__objc_classlist: 0x2a8
   __DATA_CONST.__objc_catlist: 0x70
   __DATA_CONST.__objc_protolist: 0xe0
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3450
+  __DATA_CONST.__objc_selrefs: 0x34f0
   __DATA_CONST.__objc_protorefs: 0x20
-  __DATA_CONST.__objc_superrefs: 0x230
-  __DATA_CONST.__objc_arraydata: 0xf0
-  __DATA_CONST.__got: 0xb10
-  __AUTH_CONST.__const: 0x5c58
-  __AUTH_CONST.__cfstring: 0x8960
-  __AUTH_CONST.__objc_const: 0x8f28
+  __DATA_CONST.__objc_superrefs: 0x238
+  __DATA_CONST.__objc_arraydata: 0xf8
+  __DATA_CONST.__got: 0xb20
+  __AUTH_CONST.__const: 0x5c68
+  __AUTH_CONST.__cfstring: 0x8ac0
+  __AUTH_CONST.__objc_const: 0x9098
   __AUTH_CONST.__weak_auth_got: 0x10
   __AUTH_CONST.__objc_intobj: 0x258
-  __AUTH_CONST.__objc_arrayobj: 0x60
+  __AUTH_CONST.__objc_arrayobj: 0x78
   __AUTH_CONST.__objc_dictobj: 0x28
-  __AUTH_CONST.__auth_got: 0x1450
-  __AUTH.__objc_data: 0x1098
+  __AUTH_CONST.__auth_got: 0x1488
+  __AUTH.__objc_data: 0x10e8
   __AUTH.__data: 0x1f8
-  __DATA.__objc_ivar: 0x4c0
+  __DATA.__objc_ivar: 0x4d0
   __DATA.__data: 0x9250
   __DATA.__bss: 0x3f00
   __DATA.__common: 0x18

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswift_DarwinFoundation1.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 3792
-  Symbols:   6007
-  CStrings:  1407
+  Functions: 3815
+  Symbols:   6065
+  CStrings:  1417
 
Symbols:
+ +[TMDisk disksForVolumeUUID:]
+ +[TMLocalSnapshotMessenger _changeLocalSnapshotMounts:disk:date:completionHandler:]
+ +[TMSystemInformation tm_pathSafeNameForComputerName:]
+ -[NSString(TMAdditions) tm_volumeStoreDirectoryName]
+ -[TMContainedDirectory .cxx_destruct]
+ -[TMContainedDirectory _closeParent:]
+ -[TMContainedDirectory _initWithFileDescriptor:url:symlinkPolicy:error:]
+ -[TMContainedDirectory _openParentOfRelativePath:leaf:error:]
+ -[TMContainedDirectory _validateRelativePath:error:]
+ -[TMContainedDirectory createDirectoryAtRelativePath:mode:error:]
+ -[TMContainedDirectory dealloc]
+ -[TMContainedDirectory description]
+ -[TMContainedDirectory device]
+ -[TMContainedDirectory directoryAtRelativePath:error:]
+ -[TMContainedDirectory fileDescriptor]
+ -[TMContainedDirectory fileHandleForItemAtRelativePath:flags:mode:error:]
+ -[TMContainedDirectory getStat:ofItemAtRelativePath:error:]
+ -[TMContainedDirectory initWithURL:symlinkPolicy:error:]
+ -[TMContainedDirectory initWithVolumeContainingURL:symlinkPolicy:relativePath:error:]
+ -[TMContainedDirectory removeItemAtRelativePath:error:]
+ -[TMContainedDirectory symlinkPolicy]
+ -[TMContainedDirectory url]
+ _OBJC_CLASS_$_TMContainedDirectory
+ _OBJC_IVAR_$_TMContainedDirectory._device
+ _OBJC_IVAR_$_TMContainedDirectory._fd
+ _OBJC_IVAR_$_TMContainedDirectory._symlinkPolicy
+ _OBJC_IVAR_$_TMContainedDirectory._url
+ _OBJC_METACLASS_$_TMContainedDirectory
+ _TMContainedError
+ _TMRemoveEntryAt
+ __OBJC_$_INSTANCE_METHODS_TMContainedDirectory
+ __OBJC_$_INSTANCE_VARIABLES_TMContainedDirectory
+ __OBJC_$_PROP_LIST_TMContainedDirectory
+ __OBJC_CLASS_RO_$_TMContainedDirectory
+ __OBJC_METACLASS_RO_$_TMContainedDirectory
+ ___83+[TMLocalSnapshotMessenger _changeLocalSnapshotMounts:disk:date:completionHandler:]_block_invoke
+ ___block_descriptor_40_e8_32bs_e17_v16?0"NSError"8l
+ ___block_descriptor_49_e8_32s40bs_e29_v24?0"NSArray"8"NSError"16l
+ _closedir
+ _dirfd
+ _dup
+ _fchmod
+ _fdopendir
+ _getmntinfo_r_np
+ _kCFURLFileIdentifierKey
+ _mkdirat
+ _objc_msgSend$_changeLocalSnapshotMounts:disk:date:completionHandler:
+ _objc_msgSend$_closeParent:
+ _objc_msgSend$_initWithFileDescriptor:url:symlinkPolicy:error:
+ _objc_msgSend$_openParentOfRelativePath:leaf:error:
+ _objc_msgSend$_validateRelativePath:error:
+ _objc_msgSend$backedByDiskImage
+ _objc_msgSend$characterSetWithRange:
+ _objc_msgSend$componentsSeparatedByCharactersInSet:
+ _objc_msgSend$directoryAtRelativePath:error:
+ _objc_msgSend$initWithURL:symlinkPolicy:error:
+ _objc_msgSend$initWithVolumeContainingURL:symlinkPolicy:relativePath:error:
+ _objc_msgSend$isEqualToArray:
+ _objc_msgSend$mountLocalSnapshotMountPointsForDate:onVolume:reply:
+ _objc_msgSend$remoteObjectProxyWithErrorHandler:
+ _objc_msgSend$tm_errorWithErrno:debugDescription:
+ _objc_msgSend$tm_isSymbolicLink
+ _objc_msgSend$tm_pathSafeNameForComputerName:
+ _objc_msgSend$tm_volumeStoreDirectoryName
+ _objc_msgSend$unmountLocalSnapshotMountPointsForDate:onVolume:reply:
+ _readdir
- +[TMLocalSnapshotMessenger _sendMessageWithId:disk:date:completionHandler:]
- GCC_except_table84
- ___75+[TMLocalSnapshotMessenger _sendMessageWithId:disk:date:completionHandler:]_block_invoke
- ___75+[TMLocalSnapshotMessenger _sendMessageWithId:disk:date:completionHandler:]_block_invoke_2
- ___block_descriptor_48_e8_32s40bs_e33_v16?0"NSObject<OS_xpc_object>"8l
- _objc_msgSend$_sendMessageWithId:disk:date:completionHandler:
- _objc_msgSend$setAttributes:ofItemAtPath:error:
- _xpc_dictionary_set_date
CStrings:
+ ".."
+ "/System/Volumes/"
+ "<%@ %p %@>"
+ "Failed to %@ local snapshots, error: %@"
+ "Ignoring symbolic link %@ while looking for %@ to reuse"
+ "Ignoring symbolic link '%@' where a %@ was expected"
+ "Refusing pre-existing non-directory or symlink at %@"
+ "Refusing to unlink '%s' - it changed since it was enumerated"
+ "Refusing to use '%@' - its path goes through a symbolic link or leaves its volume"
+ "__"
+ "fchmod failed for %@"
+ "mount"
+ "unmount"
- "Failed to create connection kCSBackupXPCConnectionName"
- "XPC_ERROR_CONNECTION_INTERRUPTED for connection kCSBackupXPCConnectionName"
- "mountpoints"
```
