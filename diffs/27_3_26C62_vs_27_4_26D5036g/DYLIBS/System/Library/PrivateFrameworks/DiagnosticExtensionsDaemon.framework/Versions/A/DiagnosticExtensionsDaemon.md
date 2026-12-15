## DiagnosticExtensionsDaemon

> `/System/Library/PrivateFrameworks/DiagnosticExtensionsDaemon.framework/Versions/A/DiagnosticExtensionsDaemon`

```diff

-225.0.0.0.0
-  __TEXT.__text: 0x7b3b4
-  __TEXT.__objc_methlist: 0x6ff4
-  __TEXT.__const: 0x392
-  __TEXT.__cstring: 0x54d0
-  __TEXT.__gcc_except_tab: 0x1ad0
-  __TEXT.__oslogstring: 0x95f8
+225.0.1.0.0
+  __TEXT.__text: 0x7b848
+  __TEXT.__objc_methlist: 0x703c
+  __TEXT.__const: 0x3a2
+  __TEXT.__cstring: 0x5500
+  __TEXT.__gcc_except_tab: 0x1af4
+  __TEXT.__oslogstring: 0x96d8
   __TEXT.__ustring: 0xc
   __TEXT.__constg_swiftt: 0x8c
   __TEXT.__swift5_typeref: 0x48

   __TEXT.__swift5_reflstr: 0x80
   __TEXT.__swift5_proto: 0x4
   __TEXT.__swift5_types: 0xc
-  __TEXT.__unwind_info: 0x26b8
+  __TEXT.__unwind_info: 0x26d0
   __TEXT.__eh_frame: 0x48
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0xb00
+  __DATA_CONST.__const: 0xb18
   __DATA_CONST.__objc_classlist: 0x270
   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0xe0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3ba0
+  __DATA_CONST.__objc_selrefs: 0x3bd8
   __DATA_CONST.__objc_protorefs: 0x28
   __DATA_CONST.__objc_superrefs: 0x1b0
   __DATA_CONST.__objc_arraydata: 0x48
-  __DATA_CONST.__got: 0x6b8
+  __DATA_CONST.__got: 0x6c0
   __AUTH_CONST.__const: 0x2220
-  __AUTH_CONST.__cfstring: 0x4dc0
-  __AUTH_CONST.__objc_const: 0x13a68
+  __AUTH_CONST.__cfstring: 0x4e20
+  __AUTH_CONST.__objc_const: 0x13ac8
   __AUTH_CONST.__objc_arrayobj: 0x78
   __AUTH_CONST.__objc_intobj: 0x360
   __AUTH_CONST.__objc_dictobj: 0x50
-  __AUTH_CONST.__auth_got: 0x548
+  __AUTH_CONST.__auth_got: 0x558
   __AUTH.__objc_data: 0x90
   __AUTH.__data: 0x90
-  __DATA.__objc_ivar: 0x5f0
+  __DATA.__objc_ivar: 0x5f8
   __DATA.__data: 0xad0
   __DATA.__bss: 0x1d0
   __DATA_DIRTY.__objc_data: 0x1890

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 2976
-  Symbols:   5869
-  CStrings:  1752
+  Functions: 2985
+  Symbols:   5891
+  CStrings:  1758
 
Symbols:
+ -[DEDBugSessionConfiguration attributesDataUsageToFeedbackAssistant]
+ -[DEDBugSessionConfiguration setAttributesDataUsageToFeedbackAssistant:]
+ -[DEDController _applyDataUsageAttributionToConfiguration:fromInbound:]
+ -[DEDXPCConnector _signingIdentifierForConnection:]
+ -[DEDXPCInbound isFeedbackAssistantCaller]
+ -[DEDXPCInbound setIsFeedbackAssistantCaller:]
+ GCC_except_table119
+ GCC_except_table144
+ GCC_except_table147
+ GCC_except_table159
+ GCC_except_table161
+ GCC_except_table35
+ _DEDDeviceNameForProductType
+ _DEDDevicePlatformHomeView
+ _DEDFBABundleIdentifier
+ _DEDKeyAttributesDataUsageToFeedbackAssistant
+ _OBJC_IVAR_$_DEDBugSessionConfiguration._attributesDataUsageToFeedbackAssistant
+ _OBJC_IVAR_$_DEDXPCInbound._isFeedbackAssistantCaller
+ _SecTaskCopySigningIdentifier
+ _SecTaskCreateWithAuditToken
+ _kCFAllocatorDefault
+ _objc_msgSend$_applyDataUsageAttributionToConfiguration:fromInbound:
+ _objc_msgSend$_signingIdentifierForConnection:
+ _objc_msgSend$attributesDataUsageToFeedbackAssistant
+ _objc_msgSend$auditToken
+ _objc_msgSend$isFeedbackAssistantCaller
+ _objc_msgSend$setAttributesDataUsageToFeedbackAssistant:
+ _objc_msgSend$setIsFeedbackAssistantCaller:
- GCC_except_table118
- GCC_except_table143
- GCC_except_table146
- GCC_except_table158
- GCC_except_table160
- GCC_except_table29
CStrings:
+ "1"
+ "Could not copy signing identifier for pid [%{public}d]: [%{public}@]"
+ "Could not create task for pid [%{public}d]"
+ "Data usage attribution: finishing move [%{public}s] -> [%{public}@]"
+ "HomeView"
+ "Session [%{public}@] attributes data usage to Feedback Assistant: [%{public}d]"
+ "attributesDataUsageToFeedbackAssistant"
- "Bundle identifier responsible data usage: [%@]"
```
