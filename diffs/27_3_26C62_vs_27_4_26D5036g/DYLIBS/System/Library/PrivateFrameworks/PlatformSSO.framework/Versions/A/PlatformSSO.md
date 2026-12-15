## PlatformSSO

> `/System/Library/PrivateFrameworks/PlatformSSO.framework/Versions/A/PlatformSSO`

```diff

-643.60.14.0.0
-  __TEXT.__text: 0x120674
+643.80.6.0.0
+  __TEXT.__text: 0x1210a4
   __TEXT.__objc_methlist: 0x4ae4
   __TEXT.__const: 0x2260
   __TEXT.__gcc_except_tab: 0x2210
   __TEXT.__cstring: 0xf564
-  __TEXT.__oslogstring: 0xbf76
+  __TEXT.__oslogstring: 0xc106
   __TEXT.__dlopen_cstrs: 0x47b
   __TEXT.__swift5_typeref: 0x76e
   __TEXT.__swift5_fieldmd: 0x934

   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x90
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x35a8
+  __DATA_CONST.__objc_selrefs: 0x35b0
   __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0xf0
   __DATA_CONST.__objc_arraydata: 0xa0
-  __DATA_CONST.__got: 0x9f0
+  __DATA_CONST.__got: 0x9f8
   __AUTH_CONST.__const: 0x2ea8
   __AUTH_CONST.__cfstring: 0x6820
   __AUTH_CONST.__objc_const: 0xad80

   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
   Functions: 4405
-  Symbols:   5370
-  CStrings:  2322
+  Symbols:   5372
+  CStrings:  2326
 
Symbols:
+ _kPOUserLoginStateContextLoginType
+ _objc_msgSend$unsignedIntegerValue
Functions:
~ -[POAgentProcess completeTemporaryUserAccountLogin:passwordContext:completion:] : 1496 -> 1616
~ ___81-[POAgentAuthenticationProcess doUnlockForPasswordWithCredentialContext:atLogin:]_block_invoke_2 : 624 -> 780
~ sub_208e3a884 -> sub_209d7f998 : 536 -> 716
~ sub_208e3aa9c -> sub_209d7fc64 : 5684 -> 7836
~ -[POAgentAuthenticationProcess doUnlockForTokenUnlockWithCredentialContext:atLogin:].cold.1 -> ___81-[POAgentAuthenticationProcess doUnlockForPasswordWithCredentialContext:atLogin:]_block_invoke_2.cold.1 : 72 -> 52
~ ___79-[POAgentAuthenticationProcess _doUnlockForTokenWithCredentialContext:atLogin:]_block_invoke_2.cold.1 -> -[POAgentAuthenticationProcess _doUnlockForTokenWithCredentialContext:atLogin:].cold.1 : 52 -> 72
CStrings:
+ "handleUserSEPKeyUserAuthentication: keybag failed to unlock with password, uid=%{public}u"
+ "handleUserSEPKeyUserAuthentication: keybag unlocked, type=password, uid=%{public}u"
+ "handleUserSEPKeyUserAuthentication: keychain failed to unlock with password, continuing, uid=%{public}u"
+ "handleUserSEPKeyUserAuthentication: keychain unlocked, type=password, uid=%{public}u"
```
