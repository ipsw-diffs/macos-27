## Anvil

> `/System/Library/PrivateFrameworks/Anvil.framework/Versions/A/Anvil`

```diff

-112.0.0.0.0
-  __TEXT.__text: 0x126360
-  __TEXT.__objc_methlist: 0x33c
-  __TEXT.__const: 0x10398
-  __TEXT.__swift5_typeref: 0x3007
+112.0.1.0.0
+  __TEXT.__text: 0x126d00
+  __TEXT.__objc_methlist: 0x35c
+  __TEXT.__const: 0x103d8
+  __TEXT.__swift5_typeref: 0x300d
   __TEXT.__cstring: 0x37cc
   __TEXT.__swift5_reflstr: 0x21a1
   __TEXT.__swift5_assocty: 0x660
-  __TEXT.__constg_swiftt: 0x2954
-  __TEXT.__swift5_fieldmd: 0x4030
+  __TEXT.__constg_swiftt: 0x29b0
+  __TEXT.__swift5_fieldmd: 0x4040
   __TEXT.__swift5_builtin: 0xb4
   __TEXT.__swift5_proto: 0xec4
-  __TEXT.__swift5_types: 0x458
+  __TEXT.__swift5_types: 0x460
   __TEXT.__swift5_capture: 0xe68
-  __TEXT.__oslogstring: 0x3ad5
+  __TEXT.__oslogstring: 0x3b55
   __TEXT.__swift_as_entry: 0x2d0
   __TEXT.__swift_as_ret: 0x32c
   __TEXT.__swift_as_cont: 0x8ac
   __TEXT.__swift5_protos: 0x18
   __TEXT.__swift5_mpenum: 0x68
-  __TEXT.__unwind_info: 0x5518
+  __TEXT.__unwind_info: 0x5528
   __TEXT.__eh_frame: 0xa490
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
   __DATA_CONST.__const: 0xb0
-  __DATA_CONST.__objc_classlist: 0x70
+  __DATA_CONST.__objc_classlist: 0x78
   __DATA_CONST.__objc_protolist: 0x50
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x348
+  __DATA_CONST.__objc_selrefs: 0x370
   __DATA_CONST.__objc_protorefs: 0x28
   __DATA_CONST.__got: 0x0
-  __AUTH_CONST.__const: 0xb8a9
-  __AUTH_CONST.__objc_const: 0x1278
-  __AUTH_CONST.__auth_got: 0x1840
-  __AUTH.__objc_data: 0x90
-  __AUTH.__data: 0x1110
-  __DATA.__data: 0x2858
+  __AUTH_CONST.__const: 0xb8d9
+  __AUTH_CONST.__objc_const: 0x12e0
+  __AUTH_CONST.__auth_got: 0x1868
+  __AUTH.__objc_data: 0x140
+  __AUTH.__data: 0x1140
+  __DATA.__data: 0x2868
   __DATA.__bss: 0x1d170
   __DATA.__common: 0x108
   __DATA_DIRTY.__objc_data: 0x270

   - /usr/lib/swift/libswift_DarwinFoundation1.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 5569
-  Symbols:   1694
-  CStrings:  714
+  Functions: 5575
+  Symbols:   1714
+  CStrings:  716
 
Symbols:
+ _NSURLAuthenticationMethodServerTrust
+ _OBJC_CLASS_$_NSArray
+ _OBJC_CLASS_$_NSURLCredential
+ _OBJC_CLASS_$__TtC5Anvil33SystemTrustedRootsSessionDelegate
+ _OBJC_METACLASS_$__TtC5Anvil33SystemTrustedRootsSessionDelegate
+ _SecTrustCopyCertificateChain
+ _SecTrustEvaluateWithError
+ _SecTrustStoreContains
+ _SecTrustStoreForDomain
+ __DATA__TtC5Anvil33SystemTrustedRootsSessionDelegate
+ __INSTANCE_METHODS__TtC5Anvil33SystemTrustedRootsSessionDelegate
+ __METACLASS_DATA__TtC5Anvil33SystemTrustedRootsSessionDelegate
+ __PROTOCOLS__TtC5Anvil33SystemTrustedRootsSessionDelegate
+ _objc_msgSend$authenticationMethod
+ _objc_msgSend$host
+ _objc_msgSend$init
+ _objc_msgSend$initWithTrust:
+ _objc_msgSend$protectionSpace
+ _objc_msgSend$serverTrust
+ _objc_msgSend$sessionWithConfiguration:delegate:delegateQueue:
+ _symbolic _____ 5Anvil33SystemTrustedRootsSessionDelegateC
- _objc_msgSend$sessionWithConfiguration:
CStrings:
+ "Rejecting TLS chain not anchored to a system root for host: %{public}s"
+ "Server trust evaluation failed: %@"
```
