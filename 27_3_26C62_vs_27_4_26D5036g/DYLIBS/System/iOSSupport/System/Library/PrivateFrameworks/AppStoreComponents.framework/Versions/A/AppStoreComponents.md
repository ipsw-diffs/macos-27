## AppStoreComponents

> `/System/iOSSupport/System/Library/PrivateFrameworks/AppStoreComponents.framework/Versions/A/AppStoreComponents`

```diff

-27.2.10.0.0
-  __TEXT.__text: 0x67f64
-  __TEXT.__objc_methlist: 0x6904
-  __TEXT.__const: 0x1a04
-  __TEXT.__cstring: 0x31c6
+27.3.2.0.0
+  __TEXT.__text: 0x6ec50
+  __TEXT.__objc_methlist: 0x6b8c
+  __TEXT.__const: 0x25a4
+  __TEXT.__cstring: 0x3407
   __TEXT.__oslogstring: 0x305f
   __TEXT.__gcc_except_tab: 0x714
   __TEXT.__dlopen_cstrs: 0x108
-  __TEXT.__constg_swiftt: 0x698
-  __TEXT.__swift5_typeref: 0x3c8
-  __TEXT.__swift5_fieldmd: 0xa0c
-  __TEXT.__swift5_builtin: 0x3c
-  __TEXT.__swift5_reflstr: 0xb10
-  __TEXT.__swift5_assocty: 0x1e0
-  __TEXT.__swift5_proto: 0x100
-  __TEXT.__swift5_types: 0xa0
-  __TEXT.__swift5_protos: 0xc
-  __TEXT.__swift5_capture: 0x1b0
-  __TEXT.__unwind_info: 0x2708
+  __TEXT.__constg_swiftt: 0xa30
+  __TEXT.__swift5_typeref: 0x6b6
+  __TEXT.__swift5_fieldmd: 0xd50
+  __TEXT.__swift5_builtin: 0x78
+  __TEXT.__swift5_reflstr: 0xd4b
+  __TEXT.__swift5_assocty: 0x2c0
+  __TEXT.__swift5_proto: 0x1a4
+  __TEXT.__swift5_types: 0xe0
+  __TEXT.__swift5_capture: 0x208
+  __TEXT.__swift5_protos: 0x14
+  __TEXT.__unwind_info: 0x2a68
+  __TEXT.__eh_frame: 0x218
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x1698
-  __DATA_CONST.__objc_classlist: 0x3a8
+  __DATA_CONST.__const: 0x16e0
+  __DATA_CONST.__objc_classlist: 0x3e8
   __DATA_CONST.__objc_catlist: 0x50
-  __DATA_CONST.__objc_protolist: 0xd8
+  __DATA_CONST.__objc_protolist: 0xe0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2fb0
-  __DATA_CONST.__objc_protorefs: 0x30
-  __DATA_CONST.__objc_superrefs: 0x348
+  __DATA_CONST.__objc_selrefs: 0x3060
+  __DATA_CONST.__objc_protorefs: 0x38
+  __DATA_CONST.__objc_superrefs: 0x350
   __DATA_CONST.__objc_arraydata: 0x60
-  __DATA_CONST.__got: 0x730
-  __AUTH_CONST.__const: 0x1af0
+  __DATA_CONST.__got: 0x7c8
+  __AUTH_CONST.__const: 0x20e8
   __AUTH_CONST.__cfstring: 0x4760
-  __AUTH_CONST.__objc_const: 0xc600
+  __AUTH_CONST.__objc_const: 0xcc08
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_doubleobj: 0x30
-  __AUTH_CONST.__auth_got: 0xb10
-  __AUTH.__objc_data: 0x8c0
-  __AUTH.__data: 0x300
-  __DATA.__objc_ivar: 0x6b8
-  __DATA.__data: 0x1360
-  __DATA.__bss: 0x1f40
+  __AUTH_CONST.__auth_got: 0xd40
+  __AUTH.__objc_data: 0xe38
+  __AUTH.__data: 0x4d0
+  __DATA.__objc_ivar: 0x6bc
+  __DATA.__data: 0x1648
+  __DATA.__bss: 0x3260
   __DATA.__common: 0x28
   __DATA_DIRTY.__objc_data: 0x1b30
   __DATA_DIRTY.__data: 0x310
-  __DATA_DIRTY.__bss: 0x350
+  __DATA_DIRTY.__bss: 0x360
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics

   - /System/Library/PrivateFrameworks/FrontBoardServices.framework/Versions/A/FrontBoardServices
   - /System/Library/PrivateFrameworks/IconServices.framework/Versions/A/IconServices
   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
+  - /System/iOSSupport/System/Library/Frameworks/SwiftUI.framework/Versions/A/SwiftUI
   - /System/iOSSupport/System/Library/Frameworks/UIKit.framework/Versions/A/UIKit
   - /System/iOSSupport/System/Library/PrivateFrameworks/JetEngine.framework/Versions/A/JetEngine
   - /System/iOSSupport/System/Library/PrivateFrameworks/JetUI.framework/Versions/A/JetUI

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
-  Functions: 2994
-  Symbols:   6022
-  CStrings:  892
+  Functions: 3270
+  Symbols:   6211
+  CStrings:  905
 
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
+ _NSFontAttributeName
+ _NSForegroundColorAttributeName
+ _OBJC_CLASS_$_ASCSnippetFetcher
+ _OBJC_CLASS_$_NSData
+ _OBJC_CLASS_$_UIGraphicsImageRendererFormat
+ _OBJC_CLASS_$__TtC18AppStoreComponents14StarRatingView
+ _OBJC_CLASS_$__TtC18AppStoreComponents15MetadataRowView
+ _OBJC_CLASS_$__TtC18AppStoreComponents17StarRatingRowView
+ _OBJC_CLASS_$__TtC18AppStoreComponents22BaseSnippetContentView
+ _OBJC_IVAR_$_ASCSnippetFetcher._connection
+ _OBJC_METACLASS_$_ASCSnippetFetcher
+ _OBJC_METACLASS_$__TtC18AppStoreComponents14StarRatingView
+ _OBJC_METACLASS_$__TtC18AppStoreComponents15MetadataRowView
+ _OBJC_METACLASS_$__TtC18AppStoreComponents17StarRatingRowView
+ _OBJC_METACLASS_$__TtC18AppStoreComponents22BaseSnippetContentView
+ _OBJC_METACLASS_$__TtC18AppStoreComponentsP33_DC879D89C6B4D8F26B74FB9804DB7FDB18EditorsChoiceLabel
+ _OBJC_METACLASS_$__TtC18AppStoreComponentsP33_DC879D89C6B4D8F26B74FB9804DB7FDB21EditorsChoiceItemView
+ _UIContentSizeCategoryExtraExtraExtraLarge
+ _UIFontTextStyleCaption2
+ _UIFontWeightSemibold
+ __Block_copy
+ __Block_release
+ __DATA__TtC18AppStoreComponents14StarRatingView
+ __DATA__TtC18AppStoreComponents15MetadataRowView
+ __DATA__TtC18AppStoreComponents17AdsSessionContext
+ __DATA__TtC18AppStoreComponents17StarRatingRowView
+ __DATA__TtC18AppStoreComponents22BaseSnippetContentView
+ __DATA__TtC18AppStoreComponentsP33_DC879D89C6B4D8F26B74FB9804DB7FDB18EditorsChoiceLabel
+ __DATA__TtC18AppStoreComponentsP33_DC879D89C6B4D8F26B74FB9804DB7FDB21EditorsChoiceItemView
+ __INSTANCE_METHODS__TtC18AppStoreComponents14StarRatingView
+ __INSTANCE_METHODS__TtC18AppStoreComponents15MetadataRowView
+ __INSTANCE_METHODS__TtC18AppStoreComponents17StarRatingRowView
+ __INSTANCE_METHODS__TtC18AppStoreComponents22BaseSnippetContentView
+ __INSTANCE_METHODS__TtC18AppStoreComponentsP33_DC879D89C6B4D8F26B74FB9804DB7FDB18EditorsChoiceLabel
+ __INSTANCE_METHODS__TtC18AppStoreComponentsP33_DC879D89C6B4D8F26B74FB9804DB7FDB21EditorsChoiceItemView
+ __IVARS__TtC18AppStoreComponents14StarRatingView
+ __IVARS__TtC18AppStoreComponents15MetadataRowView
+ __IVARS__TtC18AppStoreComponents17AdsSessionContext
+ __IVARS__TtC18AppStoreComponents17StarRatingRowView
+ __IVARS__TtC18AppStoreComponentsP33_DC879D89C6B4D8F26B74FB9804DB7FDB21EditorsChoiceItemView
+ __METACLASS_DATA__TtC18AppStoreComponents14StarRatingView
+ __METACLASS_DATA__TtC18AppStoreComponents15MetadataRowView
+ __METACLASS_DATA__TtC18AppStoreComponents17AdsSessionContext
+ __METACLASS_DATA__TtC18AppStoreComponents17StarRatingRowView
+ __METACLASS_DATA__TtC18AppStoreComponents22BaseSnippetContentView
+ __METACLASS_DATA__TtC18AppStoreComponentsP33_DC879D89C6B4D8F26B74FB9804DB7FDB18EditorsChoiceLabel
+ __METACLASS_DATA__TtC18AppStoreComponentsP33_DC879D89C6B4D8F26B74FB9804DB7FDB21EditorsChoiceItemView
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
+ __PROPERTIES__TtC18AppStoreComponents14StarRatingView
+ __PROPERTIES__TtC18AppStoreComponents22BaseSnippetContentView
+ ___34+[ASCSnippetFetcher sharedFetcher]_block_invoke
+ ___46-[ASCServicesConnection snippetFetcherService]_block_invoke
+ ___54-[ASCSnippetFetcher snippetWithRequest:schemaVersion:]_block_invoke
+ ___ASCSnippetFetcherServiceGetInterface_block_invoke
+ ___block_descriptor_48_e8_32s40s_e55_"AMSMutablePromise"16?0"<ASCSnippetFetcherService>"8ls32l8s40l8
+ ___swift_instantiateGenericMetadata
+ ___swift_memcpy0_1
+ ___unnamed_5
+ __swiftEmptyDictionarySingleton
+ __swiftImmortalRefCount
+ _associated conformance 18AppStoreComponents17AdsSessionContextC10CodingKeys33_DDF3BE2A3AB13ABFDF3B765A07CF1BECLLOSHAASQ
+ _associated conformance 18AppStoreComponents17AdsSessionContextC10CodingKeys33_DDF3BE2A3AB13ABFDF3B765A07CF1BECLLOs0G3KeyAAs23CustomStringConvertible
+ _associated conformance 18AppStoreComponents17AdsSessionContextC10CodingKeys33_DDF3BE2A3AB13ABFDF3B765A07CF1BECLLOs0G3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 18AppStoreComponents32SnippetPlatformViewRepresentableVyxG7SwiftUI06UIViewG0AaE0F0
+ _associated conformance 18AppStoreComponents32SnippetPlatformViewRepresentableVyxG7SwiftUI0F0AA4BodyAeFP_AeF
+ _associated conformance 18AppStoreComponents7ArtworkV10CodingKeys33_3CA904BAB1B83E3F2DB977881D6CDCADLLOSHAASQ
+ _associated conformance 18AppStoreComponents7ArtworkV10CodingKeys33_3CA904BAB1B83E3F2DB977881D6CDCADLLOs0E3KeyAAs23CustomStringConvertible
+ _associated conformance 18AppStoreComponents7ArtworkV10CodingKeys33_3CA904BAB1B83E3F2DB977881D6CDCADLLOs0E3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 18AppStoreComponents7ArtworkV10DecorationOSHAASQ
+ _associated conformance So15UIFontTextStyleaSHSCSQ
+ _associated conformance So15UIFontTextStyleas20_SwiftNewtypeWrapperSCSY
+ _associated conformance So15UIFontTextStyleas20_SwiftNewtypeWrapperSCs35_HasCustomAnyHashableRepresentation
+ _associated conformance So21NSAttributedStringKeyaSHSCSQ
+ _associated conformance So21NSAttributedStringKeyas20_SwiftNewtypeWrapperSCSY
+ _associated conformance So21NSAttributedStringKeyas20_SwiftNewtypeWrapperSCs35_HasCustomAnyHashableRepresentation
+ _block_copy_helper
+ _block_descriptor
+ _block_destroy_helper
+ _objc_msgSend$_baselineOffsetFromBottom
+ _objc_msgSend$_preferredFontForTextStyle:design:variant:weight:maximumContentSizeCategory:compatibleWithTraitCollection:
+ _objc_msgSend$attributedStringWithAttachment:attributes:
+ _objc_msgSend$configurationWithFont:scale:
+ _objc_msgSend$configurationWithScale:
+ _objc_msgSend$drawInRect:
+ _objc_msgSend$getSnippetFetcherServiceWithReplyHandler:
+ _objc_msgSend$getSnippetWithRequest:schemaVersion:withReplyHandler:
+ _objc_msgSend$imageByApplyingSymbolConfiguration:
+ _objc_msgSend$initWithSize:format:
+ _objc_msgSend$initWithString:attributes:
+ _objc_msgSend$setAdjustsFontForContentSizeCategory:
+ _objc_msgSend$setOpaque:
+ _objc_msgSend$setSemanticContentAttribute:
+ _objc_msgSend$snippetFetcherService
+ _objc_msgSend$systemImageNamed:
+ _objc_msgSend$updatePropertiesIfNeeded
+ _swift_arrayDestroy
+ _swift_beginAccess
+ _swift_coroFrameAlloc
+ _swift_cvw_allocateGenericValueMetadataWithLayoutString
+ _swift_cvw_instantiateLayoutString
+ _swift_endAccess
+ _swift_getGenericMetadata
+ _swift_getKeyPath
+ _swift_getObjCClassFromMetadata
+ _swift_initStackObject
+ _swift_isEscapingClosureAtFileLocation
+ _swift_release_x19
+ _swift_release_x20
+ _swift_release_x23
+ _swift_release_x24
+ _swift_release_x25
+ _swift_release_x27
+ _swift_release_x28
+ _swift_retain_x2
+ _swift_retain_x20
+ _swift_retain_x21
+ _swift_retain_x27
+ _swift_retain_x8
+ _swift_setDeallocating
+ _swift_updateClassMetadata2
+ _symbolic $s18AppStoreComponents17BaselineAlignable33_DC879D89C6B4D8F26B74FB9804DB7FDBLLP
+ _symbolic $s18AppStoreComponents25PlatformViewRepresentableP
+ _symbolic $s7SwiftUI14EnvironmentKeyP
+ _symbolic $s7SwiftUI19UIViewRepresentableP
+ _symbolic $s7SwiftUI4ViewP
+ _symbolic 8ViewType_____Qz 18AppStoreComponents25PlatformViewRepresentableP
+ _symbolic SSSg
+ _symbolic Say______So6UIViewCXcG 18AppStoreComponents17BaselineAlignable33_DC879D89C6B4D8F26B74FB9804DB7FDBLLP
+ _symbolic Sd
+ _symbolic So11UIImageViewC
+ _symbolic So30UIGraphicsImageRendererContextCIgg_
+ _symbolic So6UIViewC
+ _symbolic So7UIColorC
+ _symbolic So7UIImageC
+ _symbolic So7UILabelC
+ _symbolic So9UIControlC
+ _symbolic _____ 11Observation0A9RegistrarV
+ _symbolic _____ 18AppStoreComponents14StarRatingViewC
+ _symbolic _____ 18AppStoreComponents15MetadataRowViewC
+ _symbolic _____ 18AppStoreComponents17AdsSessionContextC
+ _symbolic _____ 18AppStoreComponents17AdsSessionContextC10CodingKeys33_DDF3BE2A3AB13ABFDF3B765A07CF1BECLLO
+ _symbolic _____ 18AppStoreComponents17StarRatingRowViewC
+ _symbolic _____ 18AppStoreComponents18EditorsChoiceLabel33_DC879D89C6B4D8F26B74FB9804DB7FDBLLC
+ _symbolic _____ 18AppStoreComponents20AdsSessionContextKeyV
+ _symbolic _____ 18AppStoreComponents21EditorsChoiceItemView33_DC879D89C6B4D8F26B74FB9804DB7FDBLLC
+ _symbolic _____ 18AppStoreComponents22BaseSnippetContentViewC
+ _symbolic _____ 18AppStoreComponents32SnippetPlatformViewRepresentableV
+ _symbolic _____ 18AppStoreComponents7ArtworkV
+ _symbolic _____ 18AppStoreComponents7ArtworkV10CodingKeys33_3CA904BAB1B83E3F2DB977881D6CDCADLLO
+ _symbolic _____ 18AppStoreComponents7ArtworkV10DecorationO
+ _symbolic _____ So15UIFontTextStylea
+ _symbolic _____ So18UIImageSymbolScaleV
+ _symbolic _____ So21NSAttributedStringKeya
+ _symbolic _____ s5NeverO
+ _symbolic _____Sg 18AppStoreComponents17AdsSessionContextC
+ _symbolic ______ypt So21NSAttributedStringKeya
+ _symbolic _____y_____G s22KeyedDecodingContainerV 18AppStoreComponents17AdsSessionContextC10CodingKeys33_DDF3BE2A3AB13ABFDF3B765A07CF1BECLLO
+ _symbolic _____y_____G s22KeyedDecodingContainerV 18AppStoreComponents7ArtworkV10CodingKeys33_3CA904BAB1B83E3F2DB977881D6CDCADLLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 18AppStoreComponents17AdsSessionContextC10CodingKeys33_DDF3BE2A3AB13ABFDF3B765A07CF1BECLLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 18AppStoreComponents7ArtworkV10CodingKeys33_3CA904BAB1B83E3F2DB977881D6CDCADLLO
+ _symbolic _____y______pXpG s23_ContiguousArrayStorageC 5UIKit17UITraitDefinitionP
+ _symbolic _____y______yptG s23_ContiguousArrayStorageC So21NSAttributedStringKeya
+ _symbolic _____y_____ypG s18_DictionaryStorageC So21NSAttributedStringKeya
+ _symbolic xyc
+ _symbolic yt
+ _symbolic yxc
+ _type_layout_string 18AppStoreComponents7ArtworkV
+ _type_layout_string So15UIFontTextStylea
+ _type_layout_string So6UIViewCRbzl18AppStoreComponents32SnippetPlatformViewRepresentableVyxG
- _type_layout_string So17ASCLockupViewSizea
CStrings:
+ "@\"AMSMutablePromise\"16@?0@\"<ASCSnippetFetcherService>\"8"
+ "AppStoreComponents.EditorsChoiceItemView"
+ "AppStoreComponents.MetadataRowView"
+ "AppStoreComponents.StarRatingRowView"
+ "AppStoreComponents.StarRatingView"
+ "AppStoreComponents/BaseSnippetContentView.swift"
+ "AppStoreComponents/MetadataRowView.swift"
+ "AppStoreComponents/StarRatingRowView.swift"
+ "AppStoreComponents/StarRatingView.swift"
+ "EDITORS_CHOICE_TEXT"
+ "_$observationRegistrar"
+ "_clientRequestId"
+ "init(frame:)"
```
