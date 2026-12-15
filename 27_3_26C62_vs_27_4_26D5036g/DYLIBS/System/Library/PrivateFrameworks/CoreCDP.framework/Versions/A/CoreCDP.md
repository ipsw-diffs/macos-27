## CoreCDP

> `/System/Library/PrivateFrameworks/CoreCDP.framework/Versions/A/CoreCDP`

```diff

-448.250.5.0.0
-  __TEXT.__text: 0x52288
-  __TEXT.__objc_methlist: 0x3aec
-  __TEXT.__const: 0x14ec
-  __TEXT.__gcc_except_tab: 0x1114
-  __TEXT.__oslogstring: 0x91f1
-  __TEXT.__cstring: 0x67f2
+448.375.1.0.0
+  __TEXT.__text: 0x53608
+  __TEXT.__objc_methlist: 0x3bc4
+  __TEXT.__const: 0x14f4
+  __TEXT.__gcc_except_tab: 0x117c
+  __TEXT.__oslogstring: 0x94c8
+  __TEXT.__cstring: 0x68f0
   __TEXT.__dlopen_cstrs: 0x12e
   __TEXT.__ustring: 0x28
-  __TEXT.__unwind_info: 0x20c8
+  __TEXT.__unwind_info: 0x2130
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x1ef8
-  __DATA_CONST.__objc_classlist: 0x1a8
+  __DATA_CONST.__const: 0x1f08
+  __DATA_CONST.__objc_classlist: 0x1b0
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0xa8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2218
+  __DATA_CONST.__objc_selrefs: 0x2250
   __DATA_CONST.__objc_protorefs: 0x30
-  __DATA_CONST.__objc_superrefs: 0xe8
+  __DATA_CONST.__objc_superrefs: 0xf0
   __DATA_CONST.__objc_arraydata: 0x1d0
-  __DATA_CONST.__got: 0x500
-  __AUTH_CONST.__const: 0x1970
-  __AUTH_CONST.__cfstring: 0x41c0
-  __AUTH_CONST.__objc_const: 0x8878
+  __DATA_CONST.__got: 0x508
+  __AUTH_CONST.__const: 0x19a0
+  __AUTH_CONST.__cfstring: 0x4280
+  __AUTH_CONST.__objc_const: 0x8ac8
   __AUTH_CONST.__objc_intobj: 0x60
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_arrayobj: 0x108
   __AUTH_CONST.__auth_got: 0x778
-  __DATA.__objc_ivar: 0x300
+  __AUTH.__objc_data: 0x50
+  __DATA.__objc_ivar: 0x30c
   __DATA.__data: 0x11a8
-  __DATA.__bss: 0x141
+  __DATA.__bss: 0x149
   __DATA.__common: 0x20
   __DATA_DIRTY.__objc_data: 0x1090
   __DATA_DIRTY.__data: 0x8

   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 2446
-  Symbols:   4558
-  CStrings:  1660
+  Functions: 2472
+  Symbols:   4599
+  CStrings:  1679
 
Symbols:
+ +[CDPPasskeyRecordRequest supportsSecureCoding]
+ +[CDPUtilities isDBRServerRecreationTestSkipSetupEnabled]
+ -[CDPPasskeyRecordRequest .cxx_destruct]
+ -[CDPPasskeyRecordRequest copyWithZone:]
+ -[CDPPasskeyRecordRequest credentialID]
+ -[CDPPasskeyRecordRequest description]
+ -[CDPPasskeyRecordRequest encodeWithCoder:]
+ -[CDPPasskeyRecordRequest force]
+ -[CDPPasskeyRecordRequest initWithCoder:]
+ -[CDPPasskeyRecordRequest initWithCredentialID:prfOutput:force:]
+ -[CDPPasskeyRecordRequest prfOutput]
+ -[CDPProtectedCloudStorageProxyImpl pdpPCSRegisterPasskey:credentialID:prfOutput:force:completion:]
+ -[CDPStateController beginCreateDBRRecordForPasskeyWithCredentialID:prfOutput:force:completion:]
+ GCC_except_table100
+ GCC_except_table104
+ GCC_except_table108
+ GCC_except_table112
+ GCC_except_table116
+ GCC_except_table123
+ GCC_except_table126
+ GCC_except_table130
+ GCC_except_table133
+ GCC_except_table137
+ GCC_except_table140
+ GCC_except_table144
+ GCC_except_table157
+ GCC_except_table159
+ GCC_except_table162
+ GCC_except_table165
+ GCC_except_table168
+ GCC_except_table175
+ GCC_except_table177
+ GCC_except_table180
+ GCC_except_table183
+ GCC_except_table40
+ GCC_except_table48
+ GCC_except_table49
+ GCC_except_table57
+ GCC_except_table62
+ GCC_except_table66
+ GCC_except_table74
+ GCC_except_table78
+ GCC_except_table82
+ GCC_except_table92
+ GCC_except_table95
+ _OBJC_CLASS_$_CDPPasskeyRecordRequest
+ _OBJC_IVAR_$_CDPPasskeyRecordRequest._credentialID
+ _OBJC_IVAR_$_CDPPasskeyRecordRequest._force
+ _OBJC_IVAR_$_CDPPasskeyRecordRequest._prfOutput
+ _OBJC_METACLASS_$_CDPPasskeyRecordRequest
+ _ProtectedCloudStorageLibraryCore
+ __OBJC_$_CLASS_METHODS_CDPPasskeyRecordRequest
+ __OBJC_$_CLASS_PROP_LIST_CDPPasskeyRecordRequest
+ __OBJC_$_INSTANCE_METHODS_CDPPasskeyRecordRequest
+ __OBJC_$_INSTANCE_VARIABLES_CDPPasskeyRecordRequest
+ __OBJC_$_PROP_LIST_CDPPasskeyRecordRequest
+ __OBJC_CLASS_PROTOCOLS_$_CDPPasskeyRecordRequest
+ __OBJC_CLASS_RO_$_CDPPasskeyRecordRequest
+ __OBJC_METACLASS_RO_$_CDPPasskeyRecordRequest
+ ___96-[CDPStateController beginCreateDBRRecordForPasskeyWithCredentialID:prfOutput:force:completion:]_block_invoke
+ ___99-[CDPProtectedCloudStorageProxyImpl pdpPCSRegisterPasskey:credentialID:prfOutput:force:completion:]_block_invoke
+ ___block_descriptor_64_e8_32bs40r_e28_v24?0"NSData"8"NSError"16l
+ ___getPCSDBRRegisterPasskeySymbolLoc_block_invoke
+ _getPCSDBRRegisterPasskeySymbolLoc
+ _getPCSDBRRegisterPasskeySymbolLoc.ptr
+ _kCDPAnalyticsPasskeyRecordCreationEvent
+ _kCDPAnalyticsPasskeyRecordCreationStartEvent
+ _objc_msgSend$createDBRRecordForPasskeyWithContext:request:completion:
+ _objc_msgSend$initWithCredentialID:prfOutput:force:
+ _objc_msgSend$isDBRServerRecreationEnabled
- GCC_except_table102
- GCC_except_table106
- GCC_except_table110
- GCC_except_table114
- GCC_except_table117
- GCC_except_table124
- GCC_except_table127
- GCC_except_table131
- GCC_except_table134
- GCC_except_table138
- GCC_except_table143
- GCC_except_table155
- GCC_except_table158
- GCC_except_table161
- GCC_except_table164
- GCC_except_table167
- GCC_except_table173
- GCC_except_table176
- GCC_except_table179
- GCC_except_table47
- GCC_except_table56
- GCC_except_table60
- GCC_except_table68
- GCC_except_table72
- GCC_except_table76
- GCC_except_table83
- GCC_except_table86
- GCC_except_table94
- GCC_except_table98
CStrings:
+ "<CDPPasskeyRecordRequest: credentialID is %@ missing, prfOutput is %@ missing, force=%d>"
+ "BEGIN [%lld]: CreatePasskeyDBRRecord  enableTelemetry=YES "
+ "BEGIN [%lld]: CreatePasskeyDBRRecordPCS  enableTelemetry=YES "
+ "CreatePasskeyDBRRecord"
+ "CreatePasskeyDBRRecordPCS"
+ "DBRServerRecreationTestSkipSetup"
+ "END [%lld] %fs: CreatePasskeyDBRRecord  Error=%{public,signpost.telemetry:number1,name=Error}d "
+ "END [%lld] %fs: CreatePasskeyDBRRecordPCS  Error=%{public,signpost.telemetry:number1,name=Error}d "
+ "PCS does not export PCSDBRRegisterPasskey, cannot create the passkey record"
+ "PCSDBRRegisterPasskey"
+ "Passkey recovery record creation completed with salt length=%lu error=%{public}@/%{public}ld"
+ "Requesting passkey recovery record creation, force=%{BOOL}d..."
+ "XPC Error while creating passkey recovery record: %@"
+ "_credentialID"
+ "_prfOutput"
+ "cdp/passkey-record-creation"
+ "com.apple.corecdp.passkeyRecordCreation"
+ "com.apple.corecdp.passkeyRecordCreationStart"
+ "pdpPCSRegisterPasskey called with parameters: %@"
```
