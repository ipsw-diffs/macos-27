## FileProviderDaemon

> `/System/Library/PrivateFrameworks/FileProviderDaemon.framework/Versions/A/FileProviderDaemon`

```diff

-4838.60.56.0.0
-  __TEXT.__text: 0xab2cb0
-  __TEXT.__objc_methlist: 0xa04c
-  __TEXT.__const: 0x2e2c0
-  __TEXT.__cstring: 0x51085
-  __TEXT.__oslogstring: 0x21f02
-  __TEXT.__gcc_except_tab: 0xdba0
+4838.80.19.0.0
+  __TEXT.__text: 0xab6a60
+  __TEXT.__objc_methlist: 0xa0e4
+  __TEXT.__const: 0x2e2d0
+  __TEXT.__cstring: 0x51185
+  __TEXT.__oslogstring: 0x22122
+  __TEXT.__gcc_except_tab: 0xdca4
   __TEXT.__ustring: 0x17be
   __TEXT.__dlopen_cstrs: 0x114
-  __TEXT.__constg_swiftt: 0x14bb4
-  __TEXT.__swift5_typeref: 0x14dda
+  __TEXT.__constg_swiftt: 0x14bc4
+  __TEXT.__swift5_typeref: 0x14dca
   __TEXT.__swift5_builtin: 0x924
-  __TEXT.__swift5_reflstr: 0xfc5d
-  __TEXT.__swift5_fieldmd: 0xd31c
+  __TEXT.__swift5_reflstr: 0xfc6d
+  __TEXT.__swift5_fieldmd: 0xd328
   __TEXT.__swift5_mpenum: 0x154
   __TEXT.__swift5_assocty: 0x29c0
-  __TEXT.__swift5_capture: 0x1ad58
+  __TEXT.__swift5_capture: 0x1aea8
   __TEXT.__swift5_proto: 0x1c70
   __TEXT.__swift5_types: 0xc68
   __TEXT.__swift5_types2: 0x8

   __TEXT.__swift_as_ret: 0x190
   __TEXT.__swift_as_cont: 0x3d8
   __TEXT.__swift5_protos: 0xbc
-  __TEXT.__unwind_info: 0x1bfa8
-  __TEXT.__eh_frame: 0x2d7d0
+  __TEXT.__unwind_info: 0x1c020
+  __TEXT.__eh_frame: 0x2d808
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__const: 0xa08
   __DATA_CONST.__objc_classlist: 0x5d8
   __DATA_CONST.__objc_catlist: 0x58
-  __DATA_CONST.__objc_protolist: 0x310
+  __DATA_CONST.__objc_protolist: 0x320
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6538
-  __DATA_CONST.__objc_protorefs: 0x178
+  __DATA_CONST.__objc_selrefs: 0x6588
+  __DATA_CONST.__objc_protorefs: 0x180
   __DATA_CONST.__objc_superrefs: 0x2b8
   __DATA_CONST.__objc_arraydata: 0x180
   __DATA_CONST.__got: 0x19f0
-  __AUTH_CONST.__const: 0x50b28
-  __AUTH_CONST.__cfstring: 0x7c80
-  __AUTH_CONST.__objc_const: 0x28ab8
+  __AUTH_CONST.__const: 0x50db0
+  __AUTH_CONST.__cfstring: 0x7ca0
+  __AUTH_CONST.__objc_const: 0x28c48
   __AUTH_CONST.__objc_arrayobj: 0x138
   __AUTH_CONST.__objc_intobj: 0x1b0
   __AUTH_CONST.__objc_dictobj: 0x118

   __AUTH.__objc_data: 0x1e38
   __AUTH.__data: 0x26b8
   __DATA.__objc_ivar: 0xc14
-  __DATA.__data: 0x8110
+  __DATA.__data: 0x8170
   __DATA.__bss: 0x26750
   __DATA.__common: 0x20b
   __DATA_DIRTY.__objc_data: 0x3598
-  __DATA_DIRTY.__data: 0x110c0
+  __DATA_DIRTY.__data: 0x110d0
   __DATA_DIRTY.__bss: 0x101a0
   __DATA_DIRTY.__common: 0x958
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 32065
-  Symbols:   15653
-  CStrings:  8429
+  Functions: 32106
+  Symbols:   15682
+  CStrings:  8441
 
Symbols:
+ -[FPDDomain fetchThumbnailServiceForItemWithFileHandle:request:completionHandler:]
+ -[FPDDomainDeadEndBackend fetchThumbnailServiceForItemWithFileHandle:request:completionHandler:]
+ -[FPDDomainExtensionBackend fetchThumbnailServiceForItemWithFileHandle:request:completionHandler:]
+ -[FPDExtensionManager domainForFileHandle:reason:]
+ -[FPDProvider newDomainFromNSDomain:rootURLs:volume:]
+ -[FPDProvider prepareRootURLs:nsDomain:createIfMissing:error:]
+ -[FPDProvider rootURLsForNSDomain:]
+ -[FPDProvider rootsComeFromClientSubpath:]
+ -[FPDXPCServicer startAccessingThumbnailServiceForItemWithFileHandle:handler:]
+ GCC_except_table435
+ GCC_except_table460
+ GCC_except_table467
+ GCC_except_table476
+ GCC_except_table477
+ GCC_except_table478
+ GCC_except_table482
+ GCC_except_table483
+ GCC_except_table484
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_FPXThumbnailService
+ __OBJC_$_PROTOCOL_METHOD_TYPES_FPXThumbnailService
+ __OBJC_$_PROTOCOL_REFS_FPXOperationService
+ __OBJC_LABEL_PROTOCOL_$_FPXThumbnailService
+ __OBJC_PROTOCOL_$_FPXThumbnailService
+ ___78-[FPDXPCServicer startAccessingThumbnailServiceForItemWithFileHandle:handler:]_block_invoke
+ ___block_descriptor_56_e8_32s40s48bs_e43_v24?0"<FPXThumbnailService>"8"NSError"16l
+ ___swift_closure_destructor.109Tm
+ ___swift_closure_destructor.1638Tm
+ ___swift_closure_destructor.1783Tm
+ ___swift_closure_destructor.1806Tm
+ ___swift_closure_destructor.1813Tm
+ ___swift_closure_destructor.1829Tm
+ ___swift_closure_destructor.2011Tm
+ ___swift_closure_destructor.201Tm
+ ___swift_closure_destructor.2144Tm
+ ___swift_closure_destructor.232Tm
+ ___swift_closure_destructor.236Tm
+ ___swift_closure_destructor.256Tm
+ ___swift_closure_destructor.2597Tm
+ ___swift_closure_destructor.259Tm
+ ___swift_closure_destructor.2771Tm
+ ___swift_closure_destructor.2905Tm
+ ___swift_closure_destructor.3018Tm
+ ___swift_closure_destructor.3155Tm
+ ___swift_closure_destructor.3162Tm
+ ___swift_closure_destructor.3172Tm
+ ___swift_closure_destructor.3175Tm
+ ___swift_closure_destructor.3249Tm
+ ___swift_closure_destructor.3280Tm
+ ___swift_closure_destructor.3386Tm
+ ___swift_closure_destructor.345Tm
+ ___swift_closure_destructor.3524Tm
+ ___swift_closure_destructor.3554Tm
+ ___swift_closure_destructor.360Tm
+ ___swift_closure_destructor.3630Tm
+ ___swift_closure_destructor.3640Tm
+ ___swift_closure_destructor.3643Tm
+ ___swift_closure_destructor.3646Tm
+ ___swift_closure_destructor.3722Tm
+ ___swift_closure_destructor.3728Tm
+ ___swift_closure_destructor.3737Tm
+ ___swift_closure_destructor.390Tm
+ ___swift_closure_destructor.411Tm
+ ___swift_closure_destructor.414Tm
+ ___swift_closure_destructor.4268Tm
+ ___swift_closure_destructor.426Tm
+ ___swift_closure_destructor.4312Tm
+ ___swift_closure_destructor.4318Tm
+ ___swift_closure_destructor.4412Tm
+ ___swift_closure_destructor.4437Tm
+ ___swift_closure_destructor.453Tm
+ ___swift_closure_destructor.4650Tm
+ ___swift_closure_destructor.4653Tm
+ ___swift_closure_destructor.4657Tm
+ ___swift_closure_destructor.4660Tm
+ ___swift_closure_destructor.4775Tm
+ ___swift_closure_destructor.4801Tm
+ ___swift_closure_destructor.483Tm
+ ___swift_closure_destructor.4840Tm
+ ___swift_closure_destructor.488Tm
+ ___swift_closure_destructor.492Tm
+ ___swift_closure_destructor.4957Tm
+ ___swift_closure_destructor.4963Tm
+ ___swift_closure_destructor.499Tm
+ ___swift_closure_destructor.49Tm
+ ___swift_closure_destructor.511Tm
+ ___swift_closure_destructor.517Tm
+ ___swift_closure_destructor.526Tm
+ ___swift_closure_destructor.5366Tm
+ ___swift_closure_destructor.558Tm
+ ___swift_closure_destructor.55Tm
+ ___swift_closure_destructor.5639Tm
+ ___swift_closure_destructor.5671Tm
+ ___swift_closure_destructor.570Tm
+ ___swift_closure_destructor.582Tm
+ ___swift_closure_destructor.588Tm
+ ___swift_closure_destructor.5974Tm
+ ___swift_closure_destructor.600Tm
+ ___swift_closure_destructor.6185Tm
+ ___swift_closure_destructor.61Tm
+ ___swift_closure_destructor.636Tm
+ ___swift_closure_destructor.6476Tm
+ ___swift_closure_destructor.6490Tm
+ ___swift_closure_destructor.6696Tm
+ ___swift_closure_destructor.6703Tm
+ ___swift_closure_destructor.6728Tm
+ ___swift_closure_destructor.67Tm
+ ___swift_closure_destructor.709Tm
+ ___swift_closure_destructor.736Tm
+ ___swift_closure_destructor.751Tm
+ ___swift_closure_destructor.754Tm
+ ___swift_closure_destructor.764Tm
+ ___swift_closure_destructor.82Tm
+ ___swift_closure_destructor.847Tm
+ ___swift_closure_destructor.877Tm
+ ___swift_closure_destructor.89Tm
+ ___swift_closure_destructor.921Tm
+ _flat unique So19FPXThumbnailService_p
+ _objc_msgSend$domainForFileHandle:reason:
+ _objc_msgSend$fetchThumbnailServiceForItemWithFileHandle:request:completionHandler:
+ _objc_msgSend$fp_URLWithError:
+ _objc_msgSend$fp_isOpenForReading
+ _objc_msgSend$fp_pathResolvingDotComponents
+ _objc_msgSend$newDomainFromNSDomain:rootURLs:volume:
+ _objc_msgSend$prepareRootURLs:nsDomain:createIfMissing:error:
+ _objc_msgSend$removeObjectsForKeys:
+ _objc_msgSend$rootURLsForNSDomain:
+ _objc_msgSend$rootsComeFromClientSubpath:
+ _symbolic SDySo8FPItemIDCSaySo25NSFileProviderItemVersionCGG
+ _symbolic SDySo8FPItemIDCSaySo25NSFileProviderItemVersionCGGSgSDy_____AHGSg______pSgIegggg_ So28NSFileProviderItemIdentifiera s5ErrorP
+ _symbolic SDySo8FPItemIDCSaySo25NSFileProviderItemVersionCGGSgSDy_____AHGSg______pSgIegnng_ So28NSFileProviderItemIdentifiera s5ErrorP
+ _symbolic SDySo8FPItemIDCSaySo25NSFileProviderItemVersionCGGz_Xx
+ _symbolic SDy_____y__________GSaySo25NSFileProviderItemVersionCGG 18FileProviderDaemon6FPFSIDC AA9VFSItemIDO So06NSFileB14ItemIdentifiera
+ _symbolic Say_____y__________G_SaySo25NSFileProviderItemVersionCGtG 18FileProviderDaemon6FPFSIDC AA9VFSItemIDO So06NSFileB14ItemIdentifiera
+ _symbolic ______pSgSo7NSErrorCSgIeyByy_ So19FPXThumbnailServiceP
+ _symbolic ______pSg______pSgIeggg_ So19FPXThumbnailServiceP s5ErrorP
+ _symbolic _____y__________G_SaySo25NSFileProviderItemVersionCGt 18FileProviderDaemon6FPFSIDC AA9VFSItemIDO So06NSFileB14ItemIdentifiera
+ _symbolic _____y_____y__________GSaySo25NSFileProviderItemVersionCGG s18_DictionaryStorageC 18FileProviderDaemon6FPFSIDC AC9VFSItemIDO So06NSFileD14ItemIdentifiera
+ _symbolic _____y_____y__________G_SaySo25NSFileProviderItemVersionCGtG s23_ContiguousArrayStorageC 18FileProviderDaemon6FPFSIDC AC9VFSItemIDO So06NSFileE14ItemIdentifiera
- -[FPDXPCServicer startAccessingOperationServiceForItemAtURL:handler:]
- GCC_except_table102
- GCC_except_table438
- GCC_except_table466
- GCC_except_table470
- GCC_except_table479
- GCC_except_table480
- GCC_except_table481
- ___69-[FPDXPCServicer startAccessingOperationServiceForItemAtURL:handler:]_block_invoke
- ___swift_closure_destructor.113Tm
- ___swift_closure_destructor.1602Tm
- ___swift_closure_destructor.1747Tm
- ___swift_closure_destructor.175Tm
- ___swift_closure_destructor.1770Tm
- ___swift_closure_destructor.1777Tm
- ___swift_closure_destructor.1793Tm
- ___swift_closure_destructor.1975Tm
- ___swift_closure_destructor.2108Tm
- ___swift_closure_destructor.233Tm
- ___swift_closure_destructor.237Tm
- ___swift_closure_destructor.2561Tm
- ___swift_closure_destructor.257Tm
- ___swift_closure_destructor.260Tm
- ___swift_closure_destructor.2869Tm
- ___swift_closure_destructor.2982Tm
- ___swift_closure_destructor.3119Tm
- ___swift_closure_destructor.3126Tm
- ___swift_closure_destructor.3136Tm
- ___swift_closure_destructor.3139Tm
- ___swift_closure_destructor.3213Tm
- ___swift_closure_destructor.3244Tm
- ___swift_closure_destructor.324Tm
- ___swift_closure_destructor.3350Tm
- ___swift_closure_destructor.339Tm
- ___swift_closure_destructor.3488Tm
- ___swift_closure_destructor.3518Tm
- ___swift_closure_destructor.354Tm
- ___swift_closure_destructor.3594Tm
- ___swift_closure_destructor.3604Tm
- ___swift_closure_destructor.3607Tm
- ___swift_closure_destructor.3610Tm
- ___swift_closure_destructor.3686Tm
- ___swift_closure_destructor.3692Tm
- ___swift_closure_destructor.3701Tm
- ___swift_closure_destructor.384Tm
- ___swift_closure_destructor.399Tm
- ___swift_closure_destructor.408Tm
- ___swift_closure_destructor.4187Tm
- ___swift_closure_destructor.4231Tm
- ___swift_closure_destructor.4237Tm
- ___swift_closure_destructor.427Tm
- ___swift_closure_destructor.4331Tm
- ___swift_closure_destructor.4356Tm
- ___swift_closure_destructor.436Tm
- ___swift_closure_destructor.438Tm
- ___swift_closure_destructor.4569Tm
- ___swift_closure_destructor.4572Tm
- ___swift_closure_destructor.4576Tm
- ___swift_closure_destructor.4579Tm
- ___swift_closure_destructor.4694Tm
- ___swift_closure_destructor.471Tm
- ___swift_closure_destructor.4720Tm
- ___swift_closure_destructor.4759Tm
- ___swift_closure_destructor.486Tm
- ___swift_closure_destructor.4876Tm
- ___swift_closure_destructor.4882Tm
- ___swift_closure_destructor.489Tm
- ___swift_closure_destructor.493Tm
- ___swift_closure_destructor.512Tm
- ___swift_closure_destructor.518Tm
- ___swift_closure_destructor.527Tm
- ___swift_closure_destructor.5285Tm
- ___swift_closure_destructor.5558Tm
- ___swift_closure_destructor.5590Tm
- ___swift_closure_destructor.559Tm
- ___swift_closure_destructor.5893Tm
- ___swift_closure_destructor.589Tm
- ___swift_closure_destructor.6104Tm
- ___swift_closure_destructor.617Tm
- ___swift_closure_destructor.624Tm
- ___swift_closure_destructor.6395Tm
- ___swift_closure_destructor.6409Tm
- ___swift_closure_destructor.656Tm
- ___swift_closure_destructor.6615Tm
- ___swift_closure_destructor.6622Tm
- ___swift_closure_destructor.6647Tm
- ___swift_closure_destructor.68Tm
- ___swift_closure_destructor.703Tm
- ___swift_closure_destructor.730Tm
- ___swift_closure_destructor.739Tm
- ___swift_closure_destructor.742Tm
- ___swift_closure_destructor.783Tm
- ___swift_closure_destructor.835Tm
- ___swift_closure_destructor.852Tm
- ___swift_closure_destructor.896Tm
- ___swift_closure_destructor.90Tm
- ___swift_closure_destructor.936Tm
- _symbolic SDySo8FPItemIDCSaySo25NSFileProviderItemVersionCSgGG
- _symbolic SDySo8FPItemIDCSaySo25NSFileProviderItemVersionCSgGGSgSDy_____AIGSg______pSgIegggg_ So28NSFileProviderItemIdentifiera s5ErrorP
- _symbolic SDySo8FPItemIDCSaySo25NSFileProviderItemVersionCSgGGSgSDy_____AIGSg______pSgIegnng_ So28NSFileProviderItemIdentifiera s5ErrorP
- _symbolic SDySo8FPItemIDCSaySo25NSFileProviderItemVersionCSgGGz_Xx
- _symbolic SDy_____y__________GSaySo25NSFileProviderItemVersionCSgGG 18FileProviderDaemon6FPFSIDC AA9VFSItemIDO So06NSFileB14ItemIdentifiera
- _symbolic SaySo25NSFileProviderItemVersionCSgG
- _symbolic Say_____y__________G_SaySo25NSFileProviderItemVersionCSgGtG 18FileProviderDaemon6FPFSIDC AA9VFSItemIDO So06NSFileB14ItemIdentifiera
- _symbolic _____ySo8FPItemIDCSaySo25NSFileProviderItemVersionCSgGG s18_DictionaryStorageC
- _symbolic _____ySo8FPItemIDCSayypGG s18_DictionaryStorageC
- _symbolic _____y__________G_SaySo25NSFileProviderItemVersionCSgGt 18FileProviderDaemon6FPFSIDC AA9VFSItemIDO So06NSFileB14ItemIdentifiera
- _symbolic _____y_____y__________GSaySo25NSFileProviderItemVersionCSgGG s18_DictionaryStorageC 18FileProviderDaemon6FPFSIDC AC9VFSItemIDO So06NSFileD14ItemIdentifiera
- _symbolic _____y_____y__________G_SaySo25NSFileProviderItemVersionCSgGtG s23_ContiguousArrayStorageC 18FileProviderDaemon6FPFSIDC AC9VFSItemIDO So06NSFileE14ItemIdentifiera
CStrings:
+ "-[FPDXPCServicer startAccessingThumbnailServiceForItemWithFileHandle:handler:]"
+ "-[FPDXPCServicer startAccessingThumbnailServiceForItemWithFileHandle:handler:]_block_invoke"
+ "[ERROR] Rejecting domain %{public}@: can't create its root: %@"
+ "[ERROR] Rejecting domain %{public}@: can't use its root: %@"
+ "[ERROR] Rejecting domain %{public}@: its path isn't valid inside the provider storage"
+ "[ERROR] failed to get the path of file descriptor %d: %@"
+ "failed to look up the item opened by %{public}s: %@"
+ "fileHandle"
+ "item %s isn't reconciled yet for %{public}s"
+ "itemID(of:at:requireProviderItemID:waitForPropagation:userRequest:fpfs:completionHandler:)"
+ "providerItemID(for:userRequest:vfsID:waitForPropagation:fpfs:connection:completionHandler:)"
+ "providerItemID(forItemOpenedAt:waitForPropagation:request:completionHandler:)"
+ "refusing to fetch thumbnails for %s, servicer is scoped to %s for %{public}s"
+ "refusing to fetch thumbnails for a malformed dictionary for %{public}s"
+ "v24@?0@\"<FPXThumbnailService>\"8@\"NSError\"16"
- "-[FPDXPCServicer startAccessingOperationServiceForItemAtURL:handler:]"
- "-[FPDXPCServicer startAccessingOperationServiceForItemAtURL:handler:]_block_invoke"
- "providerItemID(for:userRequest:vfsID:fpfs:connection:completionHandler:)"
```
