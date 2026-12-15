## PassKitMacHelper

> `/System/Library/PrivateFrameworks/PassKitMacHelper.framework/Versions/A/PassKitMacHelper`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`

```diff

-1696.3.8.2.0
-  __TEXT.__text: 0x4f683c
-  __TEXT.__objc_methlist: 0x36b8
+1696.4.1.2.0
+  __TEXT.__text: 0x4f7d38
+  __TEXT.__objc_methlist: 0x3730
   __TEXT.__cstring: 0xd91d
-  __TEXT.__const: 0x35ef4
+  __TEXT.__const: 0x35f24
   __TEXT.__gcc_except_tab: 0x2a4
-  __TEXT.__oslogstring: 0x4477
-  __TEXT.__constg_swiftt: 0xe838
-  __TEXT.__swift5_typeref: 0x6fcca
+  __TEXT.__oslogstring: 0x44f7
+  __TEXT.__constg_swiftt: 0xe890
+  __TEXT.__swift5_typeref: 0x6fcda
   __TEXT.__swift5_builtin: 0x744
-  __TEXT.__swift5_reflstr: 0xf86a
-  __TEXT.__swift5_fieldmd: 0xcf84
+  __TEXT.__swift5_reflstr: 0xf8aa
+  __TEXT.__swift5_fieldmd: 0xcf9c
   __TEXT.__swift5_assocty: 0x3350
-  __TEXT.__swift5_capture: 0x6c70
+  __TEXT.__swift5_capture: 0x6cb0
   __TEXT.__swift5_proto: 0x1058
   __TEXT.__swift5_types: 0xc80
   __TEXT.__swift_as_entry: 0x128

   __TEXT.__swift_as_cont: 0x24c
   __TEXT.__swift5_protos: 0x74
   __TEXT.__swift5_mpenum: 0xfc
-  __TEXT.__unwind_info: 0xf5b0
+  __TEXT.__unwind_info: 0xf620
   __TEXT.__eh_frame: 0x42e4
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0xa80
+  __DATA_CONST.__const: 0xa90
   __DATA_CONST.__objc_classlist: 0x3e8
   __DATA_CONST.__objc_catlist: 0x20
   __DATA_CONST.__objc_protolist: 0x290
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x43c0
+  __DATA_CONST.__objc_selrefs: 0x4418
   __DATA_CONST.__objc_protorefs: 0x138
   __DATA_CONST.__objc_superrefs: 0x60
   __DATA_CONST.__got: 0x2e58
-  __AUTH_CONST.__const: 0x1fec8
+  __AUTH_CONST.__const: 0x1ff90
   __AUTH_CONST.__cfstring: 0x1a40
-  __AUTH_CONST.__objc_const: 0xbe90
+  __AUTH_CONST.__objc_const: 0xbf50
   __AUTH_CONST.__objc_intobj: 0x30
-  __AUTH_CONST.__auth_got: 0x3d58
-  __AUTH.__objc_data: 0x51f0
-  __AUTH.__data: 0xb220
-  __DATA.__objc_ivar: 0x154
-  __DATA.__data: 0x14ba8
+  __AUTH_CONST.__auth_got: 0x3d68
+  __AUTH.__objc_data: 0x5228
+  __AUTH.__data: 0xb240
+  __DATA.__objc_ivar: 0x15c
+  __DATA.__data: 0x14b48
   __DATA.__objc_stublist: 0x8
   __DATA.__bss: 0x21368
   __DATA.__common: 0x3d8

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 20024
-  Symbols:   11836
-  CStrings:  1740
+  Functions: 20065
+  Symbols:   11855
+  CStrings:  1742
 
Symbols:
+ -[PKPaymentRequestViewInterface occludedAtStartHandler]
+ -[PKPaymentRequestViewInterface prepareForReplacement]
+ -[PKPaymentRequestViewInterface setOccludedAtStartHandler:]
+ -[PKPaymentRequestViewInterfaceConfiguration merchantSessionRequestInFlight]
+ -[PKPaymentRequestViewInterfaceConfiguration prefersContinuityAuthorization]
+ -[PKPaymentRequestViewInterfaceConfiguration setMerchantSessionRequestInFlight:]
+ -[PKPaymentRequestViewInterfaceConfiguration setPrefersContinuityAuthorization:]
+ _OBJC_IVAR_$_PKPaymentRequestViewInterfaceConfiguration._merchantSessionRequestInFlight
+ _OBJC_IVAR_$_PKPaymentRequestViewInterfaceConfiguration._prefersContinuityAuthorization
+ _objc_msgSend$isAwaitingMerchantSessionReply
+ _objc_msgSend$merchantSessionRequestInFlight
+ _objc_msgSend$occludedAtStartHandler
+ _objc_msgSend$prefersContinuityAuthorization
+ _objc_msgSend$prepareForReplacement
+ _objc_msgSend$setIgnoresHostOcclusion:
+ _objc_msgSend$setIsBeingReplaced:
+ _objc_msgSend$setMerchantSessionRequestOutstanding:
+ _objc_msgSend$setOccludedAtStartHandler:
+ _symbolic _____SgXw 16PassKitMacHelper27PaymentRequestViewInterfaceC
CStrings:
+ "Sheet occluded at start but no Handoff device is available: keeping the sheet"
+ "Sheet occluded at start: switching to Handoff"
+ "q"
- "a"
```
