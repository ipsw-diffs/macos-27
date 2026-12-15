## AuthenticationServices

> `/System/Library/Frameworks/AuthenticationServices.framework/Versions/A/AuthenticationServices`

```diff

-626.1.17.11.6
-  __TEXT.__text: 0x118604
+626.2.3.11.1
+  __TEXT.__text: 0x11879c
   __TEXT.__objc_methlist: 0x80e8
   __TEXT.__const: 0x12c84
   __TEXT.__cstring: 0xb218
   __TEXT.__ustring: 0x65ac
-  __TEXT.__oslogstring: 0x3998
+  __TEXT.__oslogstring: 0x3a08
   __TEXT.__gcc_except_tab: 0x11f0
   __TEXT.__dlopen_cstrs: 0x25e
   __TEXT.__swift5_typeref: 0x2e4a

   __TEXT.__swift5_protos: 0x24
   __TEXT.__swift5_capture: 0xc4c
   __TEXT.__swift5_mpenum: 0x90
-  __TEXT.__unwind_info: 0x66e0
+  __TEXT.__unwind_info: 0x66e8
   __TEXT.__eh_frame: 0x5cb0
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __DATA_CONST.__objc_catlist: 0x60
   __DATA_CONST.__objc_protolist: 0x2d8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4d18
+  __DATA_CONST.__objc_selrefs: 0x4d20
   __DATA_CONST.__objc_protorefs: 0x118
   __DATA_CONST.__objc_superrefs: 0x348
   __DATA_CONST.__objc_arraydata: 0x1a0
   __DATA_CONST.__got: 0xf10
-  __AUTH_CONST.__const: 0xa2f0
+  __AUTH_CONST.__const: 0xa320
   __AUTH_CONST.__cfstring: 0x4980
   __AUTH_CONST.__objc_const: 0xfdb8
   __AUTH_CONST.__objc_arrayobj: 0xc0

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 7667
-  Symbols:   8393
-  CStrings:  1378
+  Functions: 7669
+  Symbols:   8396
+  CStrings:  1379
 
Symbols:
+ -[_ASWebAuthenticationSessionRequestServer didFulfillRequest:withCallbackURL:error:sendingAppIdentifier:]
+ ___105-[_ASWebAuthenticationSessionRequestServer didFulfillRequest:withCallbackURL:error:sendingAppIdentifier:]_block_invoke
+ ___block_descriptor_72_e8_32s40s48s56s64s_e5_v8?0l
+ ___copy_helper_block_e8_32s40s48s56s64s
+ _objc_msgSend$member:
- -[_ASWebAuthenticationSessionRequestServer didFulfillRequest:withCallbackURL:error:]
- ___84-[_ASWebAuthenticationSessionRequestServer didFulfillRequest:withCallbackURL:error:]_block_invoke
CStrings:
+ "Received response for request %{public}@ from %{public}@, which is not the browser handling it (%{public}@); ignoring"
```
