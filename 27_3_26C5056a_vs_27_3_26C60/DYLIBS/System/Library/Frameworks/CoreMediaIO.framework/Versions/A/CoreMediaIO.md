## CoreMediaIO

> `/System/Library/Frameworks/CoreMediaIO.framework/Versions/A/CoreMediaIO`

```diff

 5634.60.5.0.0
-  __TEXT.__text: 0xbe0f8
+  __TEXT.__text: 0xbe304
   __TEXT.__objc_methlist: 0x224c
   __TEXT.__const: 0x95f
-  __TEXT.__cstring: 0x10393
-  __TEXT.__oslogstring: 0xfc1b
+  __TEXT.__cstring: 0x103e7
+  __TEXT.__oslogstring: 0xfc35
   __TEXT.__gcc_except_tab: 0x6380
   __TEXT.__dlopen_cstrs: 0x10e
   __TEXT.__unwind_info: 0x3fe0

   __DATA_CONST.__objc_arraydata: 0x1c8
   __DATA_CONST.__got: 0x3d0
   __AUTH_CONST.__const: 0x2628
-  __AUTH_CONST.__cfstring: 0x4aa0
+  __AUTH_CONST.__cfstring: 0x4ac0
   __AUTH_CONST.__objc_const: 0x40d0
   __AUTH_CONST.__weak_auth_got: 0x28
   __AUTH_CONST.__objc_intobj: 0x18
   __AUTH_CONST.__objc_arrayobj: 0x78
-  __AUTH_CONST.__auth_got: 0xd98
+  __AUTH_CONST.__auth_got: 0xda0
   __DATA.__objc_ivar: 0x3d8
   __DATA.__data: 0x241
   __DATA.__bss: 0x448

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   Functions: 3693
-  Symbols:   4251
-  CStrings:  2609
+  Symbols:   4252
+  CStrings:  2612
 
Symbols:
+ _os_variant_has_internal_content
Functions:
~ -[CMIOExtensionProviderHostContext setStreamPropertyValuesWithStreamID:propertyValues:reply:] : 704 -> 1164
~ _cmio_clientIsRunningInXCTestWithSecTask : 76 -> 140
~ ___cmio_getCurrentProcessAuditToken_block_invoke -> _cmio_captureClientHasEntitlementWithSecTask : 68 -> 340
~ _cmio_captureClientHasEntitlementWithSecTask -> ___cmio_getCurrentProcessAuditToken_block_invoke : 340 -> 68
CStrings:
+ "%s:%d:%s SetProperty - %@"
+ "com.apple.coremedia"
+ "com.apple.private.avfoundation.capture.nonstandard-client.allow"
```
