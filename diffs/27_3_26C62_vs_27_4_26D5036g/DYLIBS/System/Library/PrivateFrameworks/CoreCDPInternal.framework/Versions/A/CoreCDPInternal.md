## CoreCDPInternal

> `/System/Library/PrivateFrameworks/CoreCDPInternal.framework/Versions/A/CoreCDPInternal`

```diff

-448.250.5.0.0
-  __TEXT.__text: 0x9646c
-  __TEXT.__objc_methlist: 0x5774
+448.375.1.0.0
+  __TEXT.__text: 0x9782c
+  __TEXT.__objc_methlist: 0x57b4
   __TEXT.__const: 0x890
-  __TEXT.__oslogstring: 0x150aa
+  __TEXT.__oslogstring: 0x154ca
   __TEXT.__cstring: 0xeac6
   __TEXT.__gcc_except_tab: 0xb4c
   __TEXT.__dlopen_cstrs: 0xbc

   __TEXT.__swift_as_ret: 0x58
   __TEXT.__swift_as_cont: 0x68
   __TEXT.__swift5_protos: 0x4
-  __TEXT.__unwind_info: 0x2f98
+  __TEXT.__unwind_info: 0x2fe8
   __TEXT.__eh_frame: 0x930
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __DATA_CONST.__objc_catlist: 0x40
   __DATA_CONST.__objc_protolist: 0x180
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3a10
+  __DATA_CONST.__objc_selrefs: 0x3a58
   __DATA_CONST.__objc_protorefs: 0x50
   __DATA_CONST.__objc_superrefs: 0x158
   __DATA_CONST.__objc_arraydata: 0x150
-  __DATA_CONST.__got: 0x1170
-  __AUTH_CONST.__const: 0x2f60
+  __DATA_CONST.__got: 0x1180
+  __AUTH_CONST.__const: 0x2ff0
   __AUTH_CONST.__cfstring: 0x9a80
-  __AUTH_CONST.__objc_const: 0xfd08
+  __AUTH_CONST.__objc_const: 0xfd10
   __AUTH_CONST.__objc_intobj: 0x168
   __AUTH_CONST.__objc_arrayobj: 0xa8
   __AUTH_CONST.__objc_dictobj: 0x28

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 3260
-  Symbols:   5839
-  CStrings:  2868
+  Functions: 3280
+  Symbols:   5863
+  CStrings:  2882
 
Symbols:
+ -[CDPDClientHandler createDBRRecordForPasskeyWithContext:request:completion:]
+ -[CDPDPCSController _registerPasskeyWithCredentialID:prfOutput:force:allowRenewal:completion:]
+ -[CDPDPCSController _renewCredentialsAndRetryPasskeyWithCredentialID:prfOutput:force:originalError:completion:]
+ -[CDPDPCSController createDBRRecordForPasskeyWithCredentialID:prfOutput:force:completion:]
+ -[CDPDStateMachine _confirmPDPRepair:fallbackError:completion:]
+ GCC_except_table42
+ ___111-[CDPDPCSController _renewCredentialsAndRetryPasskeyWithCredentialID:prfOutput:force:originalError:completion:]_block_invoke
+ ___54-[CDPDStateMachine _attemptPDPFallbackWithCompletion:]_block_invoke_3
+ ___56-[CDPDStateMachine _attemptPDPFallbackForProximityFlow:]_block_invoke_2
+ ___63-[CDPDStateMachine _confirmPDPRepair:fallbackError:completion:]_block_invoke
+ ___77-[CDPDClientHandler createDBRRecordForPasskeyWithContext:request:completion:]_block_invoke
+ ___94-[CDPDPCSController _registerPasskeyWithCredentialID:prfOutput:force:allowRenewal:completion:]_block_invoke
+ ___block_descriptor_56_e8_32s40bs48bs_e37_v32?0Q8"NSDictionary"16"NSError"24l
+ ___block_descriptor_65_e8_32s40s48s56bs_e17_v16?0"NSError"8l
+ ___block_descriptor_66_e8_32s40s48s56bs_e28_v24?0"NSData"8"NSError"16l
+ _kCDPAnalyticsPasskeyRecordCreationEvent
+ _kCDPAnalyticsPasskeyRecordCreationStartEvent
+ _objc_msgSend$_confirmPDPRepair:fallbackError:completion:
+ _objc_msgSend$_registerPasskeyWithCredentialID:prfOutput:force:allowRenewal:completion:
+ _objc_msgSend$_renewCredentialsAndRetryPasskeyWithCredentialID:prfOutput:force:originalError:completion:
+ _objc_msgSend$createDBRRecordForPasskeyWithCredentialID:prfOutput:force:completion:
+ _objc_msgSend$credentialID
+ _objc_msgSend$isDBRServerRecreationTestSkipSetupEnabled
+ _objc_msgSend$pdpPCSRegisterPasskey:credentialID:prfOutput:force:completion:
+ _objc_msgSend$prfOutput
- GCC_except_table40
CStrings:
+ "%@: Missing DSID. Passkey recovery record creation is not possible."
+ "%@: Missing credential ID or PRF value. Passkey recovery record creation is not possible."
+ "CDPDStateMachine: DBR setup succeeded but the record still needs repair (state: %lu)"
+ "CDPDStateMachine: DBR setup succeeded but validate skipped the staleness check, the record is unconfirmed"
+ "CDPDStateMachine: DBRServerRecreationTestSkipSetup is set, skipping post-Octagon PDP setup"
+ "CDPDStateMachine: Post-repair validate could not run (%@), keeping the setup result"
+ "Creating passkey recovery record for PDP eligible user (state: %lu), force=%{BOOL}d..."
+ "Denying access to passkey recovery record creation, missing entitlements."
+ "Finished passkey recovery record creation with salt length=%lu error=%@"
+ "PCS returned no salt for the passkey record"
+ "Passkey record creation failed with authentication error: %@"
+ "Passkey record creation failed: %@"
+ "Passkey record creation refused with an authentication error, renewing: %@"
+ "Passkey recovery record creation requires PDP eligible state, current state: %lu"
```
