## AuthKit

> `/System/Library/PrivateFrameworks/AuthKit.framework/Versions/A/AuthKit`

```diff

-560.250.6.0.0
-  __TEXT.__text: 0x2cbb00
-  __TEXT.__objc_methlist: 0x10a74
+560.375.1.1.0
+  __TEXT.__text: 0x2cc990
+  __TEXT.__objc_methlist: 0x10b64
   __TEXT.__const: 0x3ac50
-  __TEXT.__cstring: 0x131be
+  __TEXT.__cstring: 0x1325a
   __TEXT.__oslogstring: 0x162ea
+  __TEXT.__ustring: 0x3be
   __TEXT.__gcc_except_tab: 0x6760
   __TEXT.__dlopen_cstrs: 0x250
-  __TEXT.__ustring: 0x3be
-  __TEXT.__unwind_info: 0x72f8
+  __TEXT.__unwind_info: 0x7320
   __TEXT.__eh_frame: 0xc0
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x5f60
-  __DATA_CONST.__objc_classlist: 0x7f0
+  __DATA_CONST.__const: 0x5f70
+  __DATA_CONST.__objc_classlist: 0x7f8
   __DATA_CONST.__objc_catlist: 0x88
   __DATA_CONST.__objc_protolist: 0x268
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x8208
+  __DATA_CONST.__objc_selrefs: 0x8258
   __DATA_CONST.__objc_protorefs: 0xf8
-  __DATA_CONST.__objc_superrefs: 0x508
+  __DATA_CONST.__objc_superrefs: 0x510
   __DATA_CONST.__objc_arraydata: 0x368
-  __DATA_CONST.__got: 0xa78
+  __DATA_CONST.__got: 0xa80
   __AUTH_CONST.__const: 0xb740
-  __AUTH_CONST.__cfstring: 0x14580
-  __AUTH_CONST.__objc_const: 0x2fac8
-  __AUTH_CONST.__objc_intobj: 0x288
-  __AUTH_CONST.__objc_dictobj: 0x438
+  __AUTH_CONST.__cfstring: 0x14660
+  __AUTH_CONST.__objc_const: 0x30198
   __AUTH_CONST.__objc_arrayobj: 0x90
+  __AUTH_CONST.__objc_dictobj: 0x438
+  __AUTH_CONST.__objc_intobj: 0x288
   __AUTH_CONST.__auth_got: 0x568
-  __AUTH.__objc_data: 0x35c0
-  __DATA.__objc_ivar: 0x12a4
+  __AUTH.__objc_data: 0x3610
+  __DATA.__objc_ivar: 0x12cc
   __DATA.__data: 0x2278
   __DATA.__bss: 0x668
   __DATA.__common: 0xa20

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 6347
-  Symbols:   14772
-  CStrings:  4694
+  Functions: 6365
+  Symbols:   14814
+  CStrings:  4701
 
Symbols:
+ +[AKPasskeyAuthorizationCredential supportsSecureCoding]
+ -[AKAppleIDAuthenticationContext(Accounts) shouldMatchAccountByUsername]
+ -[AKPasskeyAuthorizationCredential .cxx_destruct]
+ -[AKPasskeyAuthorizationCredential authenticatorData]
+ -[AKPasskeyAuthorizationCredential clientDataJSON]
+ -[AKPasskeyAuthorizationCredential credentialID]
+ -[AKPasskeyAuthorizationCredential description]
+ -[AKPasskeyAuthorizationCredential encodeWithCoder:]
+ -[AKPasskeyAuthorizationCredential extensionData]
+ -[AKPasskeyAuthorizationCredential initWithCoder:]
+ -[AKPasskeyAuthorizationCredential initWithUserIdentifier:requestID:credentialID:authenticatorData:clientDataJSON:signature:userHandle:prfOutput:extensionData:]
+ -[AKPasskeyAuthorizationCredential prfOutput]
+ -[AKPasskeyAuthorizationCredential requestID]
+ -[AKPasskeyAuthorizationCredential signature]
+ -[AKPasskeyAuthorizationCredential userHandle]
+ -[AKPasskeyAuthorizationCredential userIdentifier]
+ -[AKUserInformation passkeyDBRCredentialIDsWithRecord]
+ -[AKUserInformation setPasskeyDBRCredentialIDsWithRecord:]
+ _AKURLBagKeyStartPasskeyAuthentication
+ _OBJC_CLASS_$_AKPasskeyAuthorizationCredential
+ _OBJC_IVAR_$_AKPasskeyAuthorizationCredential._authenticatorData
+ _OBJC_IVAR_$_AKPasskeyAuthorizationCredential._clientDataJSON
+ _OBJC_IVAR_$_AKPasskeyAuthorizationCredential._credentialID
+ _OBJC_IVAR_$_AKPasskeyAuthorizationCredential._extensionData
+ _OBJC_IVAR_$_AKPasskeyAuthorizationCredential._prfOutput
+ _OBJC_IVAR_$_AKPasskeyAuthorizationCredential._requestID
+ _OBJC_IVAR_$_AKPasskeyAuthorizationCredential._signature
+ _OBJC_IVAR_$_AKPasskeyAuthorizationCredential._userHandle
+ _OBJC_IVAR_$_AKPasskeyAuthorizationCredential._userIdentifier
+ _OBJC_IVAR_$_AKUserInformation._passkeyDBRCredentialIDsWithRecord
+ _OBJC_METACLASS_$_AKPasskeyAuthorizationCredential
+ __OBJC_$_CLASS_METHODS_AKPasskeyAuthorizationCredential
+ __OBJC_$_CLASS_PROP_LIST_AKPasskeyAuthorizationCredential
+ __OBJC_$_INSTANCE_METHODS_AKPasskeyAuthorizationCredential
+ __OBJC_$_INSTANCE_VARIABLES_AKPasskeyAuthorizationCredential
+ __OBJC_$_PROP_LIST_AKPasskeyAuthorizationCredential
+ __OBJC_CLASS_PROTOCOLS_$_AKPasskeyAuthorizationCredential
+ __OBJC_CLASS_RO_$_AKPasskeyAuthorizationCredential
+ __OBJC_METACLASS_RO_$_AKPasskeyAuthorizationCredential
+ _objc_msgSend$decodeDictionaryWithKeysOfClass:objectsOfClass:forKey:
+ _objc_msgSend$initWithUserIdentifier:requestID:credentialID:authenticatorData:clientDataJSON:signature:userHandle:prfOutput:extensionData:
+ _objc_msgSend$setPasskeyDBRCredentialIDsWithRecord:
CStrings:
+ "EphemeralAuthSkipMatchAccountByUsername"
+ "_clientDataJSON"
+ "_extensionData"
+ "_passkeyDBRCredentialIDsWithRecord"
+ "_requestID"
+ "_userHandle"
+ "startPasskeyAuthentication"
```
