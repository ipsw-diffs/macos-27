## AppStoreComponents

> `/System/Library/PrivateFrameworks/AppStoreComponents.framework/Versions/A/AppStoreComponents`

```diff

-27.2.10.0.0
-  __TEXT.__text: 0x6dc50
-  __TEXT.__objc_methlist: 0x6d8c
-  __TEXT.__const: 0x1964
-  __TEXT.__cstring: 0x3476
+27.3.2.0.0
+  __TEXT.__text: 0x70d8c
+  __TEXT.__objc_methlist: 0x6e14
+  __TEXT.__const: 0x1f04
+  __TEXT.__cstring: 0x3506
   __TEXT.__oslogstring: 0x2e5f
   __TEXT.__gcc_except_tab: 0x6c4
-  __TEXT.__swift5_typeref: 0x43c
+  __TEXT.__swift5_typeref: 0x504
   __TEXT.__swift5_capture: 0x1c8
-  __TEXT.__constg_swiftt: 0x6fc
-  __TEXT.__swift5_reflstr: 0xab0
-  __TEXT.__swift5_fieldmd: 0x9ac
+  __TEXT.__constg_swiftt: 0x7e8
+  __TEXT.__swift5_reflstr: 0xbb7
+  __TEXT.__swift5_fieldmd: 0xb38
   __TEXT.__swift5_builtin: 0x3c
-  __TEXT.__swift5_assocty: 0x1b0
-  __TEXT.__swift5_proto: 0xfc
-  __TEXT.__swift5_types: 0xa0
+  __TEXT.__swift5_assocty: 0x1e0
+  __TEXT.__swift5_proto: 0x158
+  __TEXT.__swift5_types: 0xb8
   __TEXT.__swift5_protos: 0xc
-  __TEXT.__unwind_info: 0x2810
+  __TEXT.__unwind_info: 0x29c8
+  __TEXT.__eh_frame: 0x218
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x798
-  __DATA_CONST.__objc_classlist: 0x3c8
+  __DATA_CONST.__const: 0x7b8
+  __DATA_CONST.__objc_classlist: 0x3d8
   __DATA_CONST.__objc_catlist: 0x50
-  __DATA_CONST.__objc_protolist: 0xd0
+  __DATA_CONST.__objc_protolist: 0xd8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x31e0
-  __DATA_CONST.__objc_protorefs: 0x30
-  __DATA_CONST.__objc_superrefs: 0x358
+  __DATA_CONST.__objc_selrefs: 0x3200
+  __DATA_CONST.__objc_protorefs: 0x38
+  __DATA_CONST.__objc_superrefs: 0x360
   __DATA_CONST.__objc_arraydata: 0x60
-  __DATA_CONST.__got: 0x740
-  __AUTH_CONST.__const: 0x2ad0
+  __DATA_CONST.__got: 0x768
+  __AUTH_CONST.__const: 0x2f10
   __AUTH_CONST.__cfstring: 0x48c0
-  __AUTH_CONST.__objc_const: 0xcbf0
+  __AUTH_CONST.__objc_const: 0xcd98
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_doubleobj: 0x30
-  __AUTH_CONST.__auth_got: 0xaf8
-  __AUTH.__objc_data: 0xac8
-  __AUTH.__data: 0x340
-  __DATA.__objc_ivar: 0x6e4
-  __DATA.__data: 0x1380
+  __AUTH_CONST.__auth_got: 0xbe0
+  __AUTH.__objc_data: 0xb68
+  __AUTH.__data: 0x3f0
+  __DATA.__objc_ivar: 0x6e8
+  __DATA.__data: 0x14a8
   __DATA.__objc_stublist: 0x8
-  __DATA.__bss: 0x1ea0
+  __DATA.__bss: 0x2a40
   __DATA.__common: 0x28
   __DATA_DIRTY.__objc_data: 0x1b30
   __DATA_DIRTY.__data: 0x2f8
-  __DATA_DIRTY.__bss: 0x340
+  __DATA_DIRTY.__bss: 0x350
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics

   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/QuartzCore.framework/Versions/A/QuartzCore
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
+  - /System/Library/Frameworks/SwiftUI.framework/Versions/A/SwiftUI
   - /System/Library/PrivateFrameworks/AppState.framework/Versions/A/AppState
   - /System/Library/PrivateFrameworks/AppleMediaServices.framework/Versions/A/AppleMediaServices
   - /System/Library/PrivateFrameworks/AppleMediaServicesUIPaymentSheets.framework/Versions/A/AppleMediaServicesUIPaymentSheets

   - /usr/lib/swift/libswiftMetal.dylib
   - /usr/lib/swift/libswiftOSLog.dylib
   - /usr/lib/swift/libswiftObjectiveC.dylib
+  - /usr/lib/swift/libswiftObservation.dylib
   - /usr/lib/swift/libswiftQuartzCore.dylib
   - /usr/lib/swift/libswiftSpatial.dylib
   - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 3121
-  Symbols:   6182
-  CStrings:  894
+  Functions: 3247
+  Symbols:   6249
+  CStrings:  897
 
Symbols:
+ +[ASCSnippetFetcher sharedFetcher]
+ -[ASCServicesConnection snippetFetcherService]
+ -[ASCSnippetFetcher .cxx_destruct]
+ -[ASCSnippetFetcher connection]
+ -[ASCSnippetFetcher initWithConnection:]
+ -[ASCSnippetFetcher snippetWithRequest:schemaVersion:]
+ _ASCSnippetFetcherServiceGetInterface
+ _ASCSnippetFetcherServiceGetInterface.interface
+ _ASCSnippetFetcherServiceGetInterface.onceToken
+ _OBJC_CLASS_$_ASCSnippetFetcher
+ _OBJC_CLASS_$_NSData
+ _OBJC_IVAR_$_ASCSnippetFetcher._connection
+ _OBJC_METACLASS_$_ASCSnippetFetcher
+ __DATA__TtC18AppStoreComponents17AdsSessionContext
+ __IVARS__TtC18AppStoreComponents17AdsSessionContext
+ __METACLASS_DATA__TtC18AppStoreComponents17AdsSessionContext
+ __OBJC_$_CLASS_METHODS_ASCSnippetFetcher
+ __OBJC_$_CLASS_PROP_LIST_ASCSnippetFetcher
+ __OBJC_$_INSTANCE_METHODS_ASCSnippetFetcher
+ __OBJC_$_INSTANCE_VARIABLES_ASCSnippetFetcher
+ __OBJC_$_PROP_LIST_ASCSnippetFetcher
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_ASCSnippetFetcherService
+ __OBJC_$_PROTOCOL_METHOD_TYPES_ASCSnippetFetcherService
+ __OBJC_$_PROTOCOL_REFS_ASCSnippetFetcherService
+ __OBJC_CLASS_RO_$_ASCSnippetFetcher
+ __OBJC_LABEL_PROTOCOL_$_ASCSnippetFetcherService
+ __OBJC_METACLASS_RO_$_ASCSnippetFetcher
+ __OBJC_PROTOCOL_$_ASCSnippetFetcherService
+ __OBJC_PROTOCOL_REFERENCE_$_ASCSnippetFetcherService
+ ___34+[ASCSnippetFetcher sharedFetcher]_block_invoke
+ ___46-[ASCServicesConnection snippetFetcherService]_block_invoke
+ ___54-[ASCSnippetFetcher snippetWithRequest:schemaVersion:]_block_invoke
+ ___ASCSnippetFetcherServiceGetInterface_block_invoke
+ ___block_descriptor_48_e8_32s40s_e55_"AMSMutablePromise"16?0"<ASCSnippetFetcherService>"8l
+ ___swift_memcpy0_1
+ __swiftImmortalRefCount
+ _associated conformance 18AppStoreComponents17AdsSessionContextC10CodingKeys33_DDF3BE2A3AB13ABFDF3B765A07CF1BECLLOSHAASQ
+ _associated conformance 18AppStoreComponents17AdsSessionContextC10CodingKeys33_DDF3BE2A3AB13ABFDF3B765A07CF1BECLLOs0G3KeyAAs23CustomStringConvertible
+ _associated conformance 18AppStoreComponents17AdsSessionContextC10CodingKeys33_DDF3BE2A3AB13ABFDF3B765A07CF1BECLLOs0G3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 18AppStoreComponents7ArtworkV10CodingKeys33_3CA904BAB1B83E3F2DB977881D6CDCADLLOSHAASQ
+ _associated conformance 18AppStoreComponents7ArtworkV10CodingKeys33_3CA904BAB1B83E3F2DB977881D6CDCADLLOs0E3KeyAAs23CustomStringConvertible
+ _associated conformance 18AppStoreComponents7ArtworkV10CodingKeys33_3CA904BAB1B83E3F2DB977881D6CDCADLLOs0E3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 18AppStoreComponents7ArtworkV10DecorationOSHAASQ
+ _free
+ _objc_msgSend$getSnippetFetcherServiceWithReplyHandler:
+ _objc_msgSend$getSnippetWithRequest:schemaVersion:withReplyHandler:
+ _objc_msgSend$snippetFetcherService
+ _swift_coroFrameAlloc
+ _swift_endAccess
+ _swift_getKeyPath
+ _swift_updateClassMetadata2
+ _symbolic $s7SwiftUI14EnvironmentKeyP
+ _symbolic SSSg
+ _symbolic Sd
+ _symbolic _____ 11Observation0A9RegistrarV
+ _symbolic _____ 18AppStoreComponents17AdsSessionContextC
+ _symbolic _____ 18AppStoreComponents17AdsSessionContextC10CodingKeys33_DDF3BE2A3AB13ABFDF3B765A07CF1BECLLO
+ _symbolic _____ 18AppStoreComponents20AdsSessionContextKeyV
+ _symbolic _____ 18AppStoreComponents7ArtworkV
+ _symbolic _____ 18AppStoreComponents7ArtworkV10CodingKeys33_3CA904BAB1B83E3F2DB977881D6CDCADLLO
+ _symbolic _____ 18AppStoreComponents7ArtworkV10DecorationO
+ _symbolic _____Sg 18AppStoreComponents17AdsSessionContextC
+ _symbolic _____y_____G s22KeyedDecodingContainerV 18AppStoreComponents17AdsSessionContextC10CodingKeys33_DDF3BE2A3AB13ABFDF3B765A07CF1BECLLO
+ _symbolic _____y_____G s22KeyedDecodingContainerV 18AppStoreComponents7ArtworkV10CodingKeys33_3CA904BAB1B83E3F2DB977881D6CDCADLLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 18AppStoreComponents17AdsSessionContextC10CodingKeys33_DDF3BE2A3AB13ABFDF3B765A07CF1BECLLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 18AppStoreComponents7ArtworkV10CodingKeys33_3CA904BAB1B83E3F2DB977881D6CDCADLLO
+ _type_layout_string 18AppStoreComponents7ArtworkV
CStrings:
+ "@\"AMSMutablePromise\"16@?0@\"<ASCSnippetFetcherService>\"8"
+ "_$observationRegistrar"
+ "_clientRequestId"
```
