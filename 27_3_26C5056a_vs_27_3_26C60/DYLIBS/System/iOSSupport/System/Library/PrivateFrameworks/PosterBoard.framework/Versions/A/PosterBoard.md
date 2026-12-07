## PosterBoard

> `/System/iOSSupport/System/Library/PrivateFrameworks/PosterBoard.framework/Versions/A/PosterBoard`

```diff

 355.3.12.0.0
-  __TEXT.__text: 0x1ea4e8
-  __TEXT.__objc_methlist: 0xd084
+  __TEXT.__text: 0x1ea858
+  __TEXT.__objc_methlist: 0xd0ac
   __TEXT.__const: 0x67c4
   __TEXT.__gcc_except_tab: 0x4b44
-  __TEXT.__cstring: 0x11f7e
-  __TEXT.__oslogstring: 0x1ca02
+  __TEXT.__cstring: 0x11f5e
+  __TEXT.__oslogstring: 0x1ca32
   __TEXT.__dlopen_cstrs: 0x150
   __TEXT.__ustring: 0xe
   __TEXT.__swift5_typeref: 0x6a44

   __TEXT.__swift_as_entry: 0x2c
   __TEXT.__swift_as_ret: 0x1c
   __TEXT.__swift_as_cont: 0x48
-  __TEXT.__unwind_info: 0x7c98
+  __TEXT.__unwind_info: 0x7ca8
   __TEXT.__eh_frame: 0xd08
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __DATA_CONST.__objc_catlist: 0xe0
   __DATA_CONST.__objc_protolist: 0x530
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x8620
+  __DATA_CONST.__objc_selrefs: 0x8610
   __DATA_CONST.__objc_protorefs: 0x220
   __DATA_CONST.__objc_superrefs: 0x3b0
   __DATA_CONST.__objc_arraydata: 0x140
-  __DATA_CONST.__got: 0x1a10
+  __DATA_CONST.__got: 0x1a18
   __AUTH_CONST.__const: 0x7110
-  __AUTH_CONST.__cfstring: 0xb940
+  __AUTH_CONST.__cfstring: 0xb920
   __AUTH_CONST.__objc_const: 0x335d0
   __AUTH_CONST.__objc_arrayobj: 0xc0
   __AUTH_CONST.__objc_intobj: 0x78
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH_CONST.__auth_got: 0x2090
+  __AUTH_CONST.__auth_got: 0x20c0
   __AUTH.__objc_data: 0x2ee0
   __AUTH.__data: 0xcd0
   __DATA.__objc_ivar: 0xf20

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 9287
-  Symbols:   13506
-  CStrings:  3618
+  Functions: 9291
+  Symbols:   13512
+  CStrings:  3619
 
Symbols:
+ +[PBFPosterConfigurationStoreArchiver _unarchiveWithErrorReportingHandler:manifest:error:]
+ +[PBFPosterSnapshotManager _test_errorIsBenignNonCrash:]
+ +[PBFPosterSnapshotManager _test_errorIsSandboxExtensionRefusal:]
+ -[PBFPosterConfigurationStoreArchiveManifest initWithDataRepresentation:error:]
+ GCC_except_table103
+ GCC_except_table74
+ GCC_except_table91
+ GCC_except_table99
+ _PBFErrorIsSandboxExtensionRefusal
+ _PBFUnsupportedArchiveError
+ _PFFileURLContainsOnlyFilesAndDirectories
+ _PFPosterArchiveManifestDictionaryWithData
+ _PFPosterArchiveManifestInvalidReason
+ _PFPosterArchiverDefaultExtractionBudget
+ _PFPosterArchiverExtractAppleArchiveData
+ _PFPosterArchiverExtractAppleArchiveStream
+ _PFPosterArchiverManifestSizeError
+ _PFRemoveItemAtURLRestoringOwnerAccess
+ __OBJC_$_CLASS_METHODS_PBFPosterSnapshotManager
+ ___90+[PBFPosterConfigurationStoreArchiver _unarchiveWithErrorReportingHandler:manifest:error:]_block_invoke
+ ___block_descriptor_40_e8_32s_e19_B24?0"NSURL"8^16ls32l8
+ _kPFErrorDomain
+ _objc_msgSend$_unarchiveWithErrorReportingHandler:manifest:error:
+ _objc_msgSend$initWithDataRepresentation:error:
- +[PBFPosterConfigurationStoreArchiver _unarchiveWithHandler:manifest:error:]
- GCC_except_table71
- GCC_except_table73
- GCC_except_table90
- GCC_except_table98
- _AAFileStreamOpenWithFD
- _OBJC_CLASS_$_NSPipe
- _PBFAppleArchiveDecompressStream
- ___76+[PBFPosterConfigurationStoreArchiver _unarchiveWithHandler:manifest:error:]_block_invoke
- ___93+[PBFPosterConfigurationStoreArchiver unarchiveConfigurationStoreArchiveData:manifest:error:]_block_invoke_2
- ___block_descriptor_40_e8_32s_e15_B16?0"NSURL"8ls32l8
- _objc_msgSend$_unarchiveWithHandler:manifest:error:
- _objc_msgSend$closeFile
- _objc_msgSend$fileHandleForReading
- _objc_msgSend$fileHandleForWriting
- _objc_msgSend$initWithDataRepresentation:
- _objc_msgSend$pipe
- _objc_msgSend$writeData:error:
CStrings:
+ "B24@?0@\"NSURL\"8^@16"
+ "Unable to remove extraction directory %@: %{public}@"
- "com.apple.PosterBoard.UnarchiveConfigurationStore"
```
