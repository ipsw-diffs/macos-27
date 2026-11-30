## iCloudQuota

> `/System/Library/PrivateFrameworks/iCloudQuota.framework/Versions/A/iCloudQuota`

```diff

-301.24.2.8.0
-  __TEXT.__text: 0x77cb4
-  __TEXT.__objc_methlist: 0x5484
-  __TEXT.__const: 0x1380
-  __TEXT.__cstring: 0x4e11
-  __TEXT.__gcc_except_tab: 0x578
-  __TEXT.__oslogstring: 0x7b4e
-  __TEXT.__dlopen_cstrs: 0x35b
+301.24.2.9.0
+  __TEXT.__text: 0x7ab10
+  __TEXT.__objc_methlist: 0x550c
+  __TEXT.__const: 0x1544
+  __TEXT.__cstring: 0x5024
+  __TEXT.__gcc_except_tab: 0x598
+  __TEXT.__oslogstring: 0x7d2e
+  __TEXT.__dlopen_cstrs: 0x41d
   __TEXT.__ustring: 0xe
-  __TEXT.__swift5_typeref: 0x7f8
+  __TEXT.__swift5_typeref: 0x860
   __TEXT.__swift5_capture: 0x39c
-  __TEXT.__swift5_reflstr: 0x2f8
-  __TEXT.__swift5_assocty: 0x90
-  __TEXT.__constg_swiftt: 0x788
-  __TEXT.__swift5_fieldmd: 0x3c8
-  __TEXT.__swift5_proto: 0x94
-  __TEXT.__swift5_types: 0x5c
-  __TEXT.__swift_as_entry: 0x80
-  __TEXT.__swift_as_ret: 0x84
-  __TEXT.__swift_as_cont: 0xe0
-  __TEXT.__swift5_builtin: 0x28
-  __TEXT.__swift5_protos: 0x1c
-  __TEXT.__unwind_info: 0x2510
-  __TEXT.__eh_frame: 0x1500
+  __TEXT.__swift5_reflstr: 0x33f
+  __TEXT.__swift5_assocty: 0xa8
+  __TEXT.__constg_swiftt: 0x820
+  __TEXT.__swift5_fieldmd: 0x428
+  __TEXT.__swift5_proto: 0xa4
+  __TEXT.__swift5_types: 0x68
+  __TEXT.__swift_as_entry: 0x94
+  __TEXT.__swift_as_ret: 0x94
+  __TEXT.__swift_as_cont: 0x120
+  __TEXT.__swift5_builtin: 0x3c
+  __TEXT.__swift5_protos: 0x20
+  __TEXT.__unwind_info: 0x2660
+  __TEXT.__eh_frame: 0x1608
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0xa48
-  __DATA_CONST.__objc_classlist: 0x360
+  __DATA_CONST.__const: 0xb38
+  __DATA_CONST.__objc_classlist: 0x370
   __DATA_CONST.__objc_catlist: 0x20
   __DATA_CONST.__objc_protolist: 0x50
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2d10
+  __DATA_CONST.__objc_selrefs: 0x2d90
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x270
   __DATA_CONST.__objc_arraydata: 0x728
-  __DATA_CONST.__got: 0x728
-  __AUTH_CONST.__const: 0x26b0
-  __AUTH_CONST.__cfstring: 0x6260
-  __AUTH_CONST.__objc_const: 0xa8c0
+  __DATA_CONST.__got: 0x738
+  __AUTH_CONST.__const: 0x2910
+  __AUTH_CONST.__cfstring: 0x6400
+  __AUTH_CONST.__objc_const: 0xaa10
   __AUTH_CONST.__objc_dictobj: 0x1b8
   __AUTH_CONST.__objc_arrayobj: 0x90
   __AUTH_CONST.__objc_intobj: 0x948
-  __AUTH_CONST.__auth_got: 0xa90
-  __AUTH.__objc_data: 0x1498
-  __AUTH.__data: 0x5f0
+  __AUTH_CONST.__auth_got: 0xab0
+  __AUTH.__objc_data: 0x14f0
+  __AUTH.__data: 0x688
   __DATA.__objc_ivar: 0x644
-  __DATA.__data: 0x598
-  __DATA.__bss: 0x1150
+  __DATA.__data: 0x5b8
+  __DATA.__bss: 0x12e0
   __DATA.__common: 0x10
   __DATA_DIRTY.__objc_data: 0xf40
   __DATA_DIRTY.__data: 0x278
-  __DATA_DIRTY.__bss: 0x250
+  __DATA_DIRTY.__bss: 0x260
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/Combine.framework/Versions/A/Combine
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 2947
-  Symbols:   5126
-  CStrings:  1533
+  Functions: 3031
+  Symbols:   5197
+  CStrings:  1566
 
Symbols:
+ +[ICQSiriAICapabilityReader _capabilityFromReplyValue:errorCode:error:]
+ +[ICQSiriAICapabilityReader _capabilityRunningInIND:timeout:localRead:connectionProvider:completion:]
+ +[ICQSiriAICapabilityReader _capabilityWithAccountIsAdult:availabilityFound:capableIgnoringUserSetting:capableAndAccessRestricted:]
+ +[ICQSiriAICapabilityReader _capabilityWithAgeRange:altDSID:availabilityReader:error:]
+ +[ICQSiriAICapabilityReader _capabilityWithDaemonConnection:timeout:completion:]
+ +[ICQSiriAICapabilityReader _completionWithTimeout:onComplete:completion:]
+ +[ICQSiriAICapabilityReader capabilityWithCompletion:]
+ +[ICQSiriAICapabilityReader currentCapabilityWithError:]
+ +[ICQSiriAICapabilityReader nameForErrorCode:]
+ _AssistantServicesLibraryCore.frameworkLibrary
+ _ICQSiriAICapabilityDaemonTimeout
+ _ICQSiriAICapabilityErrorDomain
+ _ICQSiriAICapabilityFail
+ _ICQSiriAICapabilityMakeError
+ _NSUnderlyingErrorKey
+ _OBJC_CLASS_$_ICQSiriAICapabilityReader
+ _OBJC_METACLASS_$_ICQSiriAICapabilityReader
+ __DATA__TtC11iCloudQuota32RealEnhancedSiriCapabilityReader
+ __METACLASS_DATA__TtC11iCloudQuota32RealEnhancedSiriCapabilityReader
+ __OBJC_$_CLASS_METHODS_ICQSiriAICapabilityReader
+ __OBJC_CLASS_RO_$_ICQSiriAICapabilityReader
+ __OBJC_METACLASS_RO_$_ICQSiriAICapabilityReader
+ ___101+[ICQSiriAICapabilityReader _capabilityRunningInIND:timeout:localRead:connectionProvider:completion:]_block_invoke
+ ___54+[ICQSiriAICapabilityReader capabilityWithCompletion:]_block_invoke
+ ___54+[ICQSiriAICapabilityReader capabilityWithCompletion:]_block_invoke_2
+ ___56+[ICQSiriAICapabilityReader currentCapabilityWithError:]_block_invoke
+ ___74+[ICQSiriAICapabilityReader _completionWithTimeout:onComplete:completion:]_block_invoke
+ ___74+[ICQSiriAICapabilityReader _completionWithTimeout:onComplete:completion:]_block_invoke_2
+ ___80+[ICQSiriAICapabilityReader _capabilityWithDaemonConnection:timeout:completion:]_block_invoke
+ ___AssistantServicesLibraryCore_block_invoke
+ ___block_descriptor_32_e25_"INDaemonConnection"8?0l
+ ___block_descriptor_40_e13_B24?0^B8^B16lu32l8
+ ___block_descriptor_40_e9_q16?0^8l
+ ___block_descriptor_48_e8_32bs40bs_e5_v8?0l
+ ___block_descriptor_48_e8_32bs_e11_v24?0q8q16l
+ ___block_descriptor_48_e8_32s40bs_e20_v24?0q8"NSError"16l
+ ___block_descriptor_56_e8_32bs40r_e5_v8?0l
+ ___block_descriptor_56_e8_32r40r48r_e20_v24?0q8"NSError"16l
+ ___copy_helper_block_e8_32b40b
+ ___copy_helper_block_e8_32r40r48r
+ ___destroy_helper_block_e8_32r40r48r
+ ___getAFSiriAvailabilityClass_block_invoke
+ _associated conformance 11iCloudQuota25ICQEnhancedSiriCapabilityOSHAASQ
+ _audit_stringAssistantServices
+ _getAFSiriAvailabilityClass.softClass
+ _objc_msgSend$_capabilityFromReplyValue:errorCode:error:
+ _objc_msgSend$_capabilityRunningInIND:timeout:localRead:connectionProvider:completion:
+ _objc_msgSend$_capabilityWithAccountIsAdult:availabilityFound:capableIgnoringUserSetting:capableAndAccessRestricted:
+ _objc_msgSend$_capabilityWithAgeRange:altDSID:availabilityReader:error:
+ _objc_msgSend$_capabilityWithDaemonConnection:timeout:completion:
+ _objc_msgSend$_completionWithTimeout:onComplete:completion:
+ _objc_msgSend$capabilityWithCompletion:
+ _objc_msgSend$currentCapabilityWithError:
+ _objc_msgSend$dictionaryWithObject:forKey:
+ _objc_msgSend$fromPreferences
+ _objc_msgSend$isAdultForAltDSID:
+ _objc_msgSend$isLinwoodCapableAndAccessRestricted
+ _objc_msgSend$isLinwoodCapableIgnoringUserSetting
+ _objc_msgSend$nameForErrorCode:
+ _objc_msgSend$processName
+ _objc_msgSend$siriAICapabilityWithCompletion:
+ _swift_asyncLet_begin
+ _swift_asyncLet_finish
+ _swift_asyncLet_get
+ _swift_bridgeObjectRelease_n
+ _symbolic $s11iCloudQuota32ICQEnhancedSiriCapabilityReadingP
+ _symbolic Sccy___________pG So19ICQSiriAICapabilityV s5ErrorP
+ _symbolic _____ 11iCloudQuota25ICQEnhancedSiriCapabilityO
+ _symbolic _____ 11iCloudQuota32RealEnhancedSiriCapabilityReaderC
+ _symbolic _____ So19ICQSiriAICapabilityV
+ _symbolic ______p 11iCloudQuota32ICQEnhancedSiriCapabilityReadingP
CStrings:
+ "/System/Library/PrivateFrameworks/AssistantServices.framework/Contents/MacOS/AssistantServices"
+ "@\"INDaemonConnection\"8@?0"
+ "AFSiriAvailability"
+ "AccountNotAdult"
+ "AgeRangeUnknown"
+ "AssistantServicesMissing"
+ "AvailabilityNotPublished"
+ "B24@?0^B8^B16"
+ "DaemonConnectionFailed"
+ "DaemonTimedOut"
+ "DaemonUnsupported"
+ "No IdMS account (error: %@); age range snapshot is Unknown"
+ "No altDSID on account %@; no age range snapshot"
+ "NoPrimaryAccount"
+ "UnknownError%ld"
+ "UnrecognizedReply"
+ "X-Apple-iCloud-Device-Enhanced-Siri-Capable"
+ "[SiriAI] Age range %{private}lu"
+ "[SiriAI] AssistantServices or AFSiriAvailability is missing; sending unknown"
+ "[SiriAI] No Siri availability could be read"
+ "[SiriAI] No capability within %.1f s; sending unknown"
+ "[SiriAI] Read capability %{private}ld"
+ "[SiriAI] ind call failed: %@"
+ "[SiriAI] ind sent unrecognized capability %ld, error code %{private}ld; sending unknown"
+ "[UpsellSignals] Enhanced Siri capability unknown: %{private}s"
+ "[UpsellSignals] enhancedSiriCapable=%{private}s process=%{public}s"
+ "`"
+ "com.apple.iCloudQuota.SiriAICapability"
+ "com.apple.iCloudQuota.siriAICapability"
+ "iCloudNotificationAgent"
+ "ind"
+ "q16@?0^@8"
+ "softlink:o:path:/System/Library/PrivateFrameworks/AssistantServices.framework/AssistantServices"
+ "unknown"
+ "v24@?0q8q16"
- "No IdMS account for the age range (error: %@); sending Unknown"
- "No altDSID on account %@; the default-offer reply has no age range"
```
