## FileProvider

> `/System/Library/Frameworks/FileProvider.framework/Versions/A/FileProvider`

```diff

-4838.60.56.0.0
-  __TEXT.__text: 0x13bd2c
-  __TEXT.__objc_methlist: 0xe9f4
+4838.80.19.0.0
+  __TEXT.__text: 0x13c41c
+  __TEXT.__objc_methlist: 0xea44
   __TEXT.__const: 0x8aa
-  __TEXT.__cstring: 0x1535a
+  __TEXT.__cstring: 0x153ae
   __TEXT.__gcc_except_tab: 0x8998
-  __TEXT.__oslogstring: 0xe0ea
+  __TEXT.__oslogstring: 0xe150
   __TEXT.__dlopen_cstrs: 0x6ba
   __TEXT.__ustring: 0x2be
   __TEXT.__swift5_typeref: 0xb4

   __TEXT.__swift_as_entry: 0x4
   __TEXT.__swift_as_ret: 0x4
   __TEXT.__swift_as_cont: 0xc
-  __TEXT.__unwind_info: 0x6f08
+  __TEXT.__unwind_info: 0x6f28
   __TEXT.__eh_frame: 0xa0
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __TEXT.__objc_methtype: 0x0
   __DATA_CONST.__const: 0x16a8
   __DATA_CONST.__objc_classlist: 0x690
-  __DATA_CONST.__objc_catlist: 0x90
-  __DATA_CONST.__objc_protolist: 0x2a8
+  __DATA_CONST.__objc_catlist: 0x98
+  __DATA_CONST.__objc_protolist: 0x2b0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x70b0
-  __DATA_CONST.__objc_protorefs: 0x158
+  __DATA_CONST.__objc_selrefs: 0x70e0
+  __DATA_CONST.__objc_protorefs: 0x160
   __DATA_CONST.__objc_superrefs: 0x548
   __DATA_CONST.__objc_arraydata: 0xab0
   __DATA_CONST.__got: 0xb58
-  __AUTH_CONST.__const: 0x7028
+  __AUTH_CONST.__const: 0x7048
   __AUTH_CONST.__cfstring: 0x11ba0
-  __AUTH_CONST.__objc_const: 0x25120
+  __AUTH_CONST.__objc_const: 0x251e0
   __AUTH_CONST.__objc_intobj: 0x120
   __AUTH_CONST.__objc_arrayobj: 0x198
   __AUTH_CONST.__auth_got: 0xf18
   __AUTH.__objc_data: 0x1a40
   __AUTH.__data: 0x10
-  __DATA.__objc_ivar: 0x10d0
-  __DATA.__data: 0x23f0
-  __DATA.__bss: 0xbe0
+  __DATA.__objc_ivar: 0x10d4
+  __DATA.__data: 0x2450
+  __DATA.__bss: 0xc00
   __DATA.__common: 0x2b
   __DATA_DIRTY.__objc_data: 0x2760
   __DATA_DIRTY.__data: 0x1

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
-  Functions: 7562
-  Symbols:   13865
-  CStrings:  4111
+  Functions: 7574
+  Symbols:   13890
+  CStrings:  4114
 
Symbols:
+ -[FPFetchRegularItemThumbnailsOperation initWithDictionary:desiredSizeToScale:itemManager:thumbnailServicer:]
+ -[FPFetchThumbnailsOperation initWithItem:versions:desiredSize:screenScale:itemManager:thumbnailServicer:]
+ -[FPItemManager thumbnailsFetchOperationForItem:withVersions:withSize:scale:thumbnailServicer:]
+ -[NSFileHandle(FPAdditions) fp_URLWithError:]
+ -[NSFileHandle(FPAdditions) fp_isOpenForReading]
+ -[NSFileProviderDomain volumeURLAtInitialization]
+ -[NSString(FPAdditions) fp_pathResolvingDotComponents]
+ GCC_except_table105
+ GCC_except_table130
+ _FPCacheSandboxApprovalForURL
+ _FPPrecheckTCCWriteAccess
+ _FPXSetThumbnailServiceOnXPCInterface
+ _FPXThumbnailServiceXPCInterface
+ _FPXThumbnailServiceXPCInterface.interface
+ _FPXThumbnailServiceXPCInterface.once
+ _OBJC_IVAR_$_NSFileProviderDomain._volumeURLAtInitialization
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_NSFileHandle_$_FPAdditions
+ __OBJC_$_CATEGORY_NSFileHandle_$_FPAdditions
+ __OBJC_$_PROP_LIST_NSFileHandle_$_FPAdditions
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_FPXThumbnailService
+ __OBJC_$_PROTOCOL_METHOD_TYPES_FPXThumbnailService
+ __OBJC_$_PROTOCOL_REFS_FPXOperationService
+ __OBJC_LABEL_PROTOCOL_$_FPXThumbnailService
+ __OBJC_PROTOCOL_$_FPXThumbnailService
+ __OBJC_PROTOCOL_REFERENCE_$_FPXThumbnailService
+ ___FPXThumbnailServiceXPCInterface_block_invoke
+ ___block_descriptor_40_e8_32s_e40_v16?0"FPService<FPXThumbnailService>"8l
+ ___block_descriptor_72_e8_32s40s48s56s64s_e83_v40?0"<FPXThumbnailService>"8"<FPDLifetimeServicing>"16"NSString"24"NSError"32l
+ _fpfs_fast_fgetpath
+ _fpfs_is_seed_build.is_seed_build
+ _objc_msgSend$characterSetWithRange:
+ _objc_msgSend$initWithDictionary:desiredSizeToScale:itemManager:thumbnailServicer:
+ _objc_msgSend$initWithFileDescriptor:closeOnDealloc:
+ _objc_msgSend$initWithItem:versions:desiredSize:screenScale:itemManager:thumbnailServicer:
+ _objc_msgSend$startAccessingThumbnailServiceForItemWithFileHandle:handler:
+ _objc_msgSend$thumbnailsFetchOperationForItem:withVersions:withSize:scale:thumbnailServicer:
+ _objc_msgSend$volumeURLAtInitialization
- -[FPFetchRegularItemThumbnailsOperation initWithDictionary:desiredSizeToScale:itemManager:operationServicer:]
- -[FPFetchThumbnailsOperation initWithItem:versions:desiredSize:screenScale:itemManager:operationServicer:]
- -[FPItemManager thumbnailsFetchOperationForItem:withVersions:withSize:scale:operationServicer:]
- GCC_except_table103
- GCC_except_table111
- ___37-[FPListRemoteVersionsOperation main]_block_invoke_3
- ___block_descriptor_40_e8_32s_e40_v16?0"FPService<FPXOperationService>"8l
- ___block_descriptor_72_e8_32s40s48s56s64s_e109_v48?0"<FPXOperationService>"8"NSXPCListenerEndpoint"16"<FPDLifetimeServicing>"24"NSString"32"NSError"40l
- _objc_msgSend$initWithDictionary:desiredSizeToScale:itemManager:operationServicer:
- _objc_msgSend$initWithItem:versions:desiredSize:screenScale:itemManager:operationServicer:
- _objc_msgSend$startAccessingOperationServiceForItemAtURL:handler:
- _objc_msgSend$thumbnailsFetchOperationForItem:withVersions:withSize:scale:operationServicer:
CStrings:
+ "4838.80.19"
+ "[ERROR] can't get a thumbnail service for %@: %@"
+ "[ERROR] can't open %@ to fetch thumbnails: %{errno}d"
+ "v16@?0@\"FPService<FPXThumbnailService>\"8"
+ "v40@?0@\"<FPXThumbnailService>\"8@\"<FPDLifetimeServicing>\"16@\"NSString\"24@\"NSError\"32"
- "4838.60.56"
- "v16@?0@\"FPService<FPXOperationService>\"8"
```
