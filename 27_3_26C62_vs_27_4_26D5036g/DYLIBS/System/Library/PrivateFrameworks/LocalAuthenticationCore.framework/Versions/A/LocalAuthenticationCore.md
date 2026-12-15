## LocalAuthenticationCore

> `/System/Library/PrivateFrameworks/LocalAuthenticationCore.framework/Versions/A/LocalAuthenticationCore`

```diff

-2319.60.22.0.0
-  __TEXT.__text: 0x14b548
+2319.80.15.0.0
+  __TEXT.__text: 0x14b620
   __TEXT.__objc_methlist: 0xa438
   __TEXT.__const: 0x8211
   __TEXT.__gcc_except_tab: 0xb50
   __TEXT.__oslogstring: 0x7fbb
-  __TEXT.__cstring: 0xb1f9
+  __TEXT.__cstring: 0xb279
   __TEXT.__dlopen_cstrs: 0x2a3
   __TEXT.__swift5_typeref: 0x2c60
   __TEXT.__swift5_capture: 0x1664

   __TEXT.__swift_as_cont: 0xe8
   __TEXT.__swift_as_ret: 0x98
   __TEXT.__swift5_mpenum: 0x3c
-  __TEXT.__unwind_info: 0x6eb0
+  __TEXT.__unwind_info: 0x6eb8
   __TEXT.__eh_frame: 0x46b0
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x1490
+  __DATA_CONST.__const: 0x14a0
   __DATA_CONST.__objc_classlist: 0x928
   __DATA_CONST.__objc_protolist: 0x708
   __DATA_CONST.__objc_imageinfo: 0x8

   __DATA_CONST.__objc_superrefs: 0x358
   __DATA_CONST.__got: 0xbc0
   __AUTH_CONST.__const: 0x8bd3
-  __AUTH_CONST.__cfstring: 0x61e0
+  __AUTH_CONST.__cfstring: 0x6220
   __AUTH_CONST.__objc_const: 0x3d048
   __AUTH_CONST.__objc_intobj: 0xc0
   __AUTH_CONST.__auth_got: 0x1380

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   Functions: 8455
-  Symbols:   18264
-  CStrings:  2178
+  Symbols:   18266
+  CStrings:  2180
 
Symbols:
+ _LACDarwinNotificationRestrictedUIDismissed
+ _LACDarwinNotificationRestrictedUIPresented
Functions:
~ -[LACAuthenticationUINotificationCenter postNotificationUIDidAppear] : 16 -> 68
~ -[LACAuthenticationUINotificationCenter postNotificationUIDidDisappear] : 16 -> 68
~ -[LACAuthenticationUINotificationCenter _checkIsRedundantNotification:] : 44 -> 156
CStrings:
+ "com.apple.private.restrict-post.LocalAuthentication.ui.dismissed"
+ "com.apple.private.restrict-post.LocalAuthentication.ui.presented"
```
