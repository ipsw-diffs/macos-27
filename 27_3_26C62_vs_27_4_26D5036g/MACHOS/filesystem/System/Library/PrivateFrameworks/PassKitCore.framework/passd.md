## passd

> `/System/Library/PrivateFrameworks/PassKitCore.framework/passd`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1696.3.8.2.0
-  __TEXT.__text: 0x59bc2c
+1696.4.1.2.0
+  __TEXT.__text: 0x59bdf0
   __TEXT.__auth_stubs: 0x6150
   __TEXT.__objc_stubs: 0x72840
-  __TEXT.__objc_methlist: 0x36104
+  __TEXT.__objc_methlist: 0x360fc
   __TEXT.__const: 0x4488
-  __TEXT.__cstring: 0x67a04
+  __TEXT.__cstring: 0x67ba4
   __TEXT.__objc_classname: 0x7d88
   __TEXT.__objc_methtype: 0x13ec2
   __TEXT.__gcc_except_tab: 0x8274
-  __TEXT.__objc_methname: 0xa2acc
-  __TEXT.__oslogstring: 0x52acb
+  __TEXT.__objc_methname: 0xa2a8c
+  __TEXT.__oslogstring: 0x52a8b
   __TEXT.__ustring: 0x10
   __TEXT.__swift5_typeref: 0x2454
   __TEXT.__constg_swiftt: 0x1bc8

   __TEXT.__swift_as_cont: 0x7c
   __TEXT.__swift5_protos: 0x10
   __TEXT.__swift5_mpenum: 0x38
-  __TEXT.__unwind_info: 0x188e8
+  __TEXT.__unwind_info: 0x188d8
   __TEXT.__eh_frame: 0x1510
   __DATA_CONST.__const: 0x2f4e0
   __DATA_CONST.__cfstring: 0x33860

   __DATA_CONST.__auth_got: 0x30b8
   __DATA_CONST.__got: 0x3c18
   __DATA_CONST.__auth_ptr: 0x778
-  __DATA.__objc_const: 0x42ad8
+  __DATA.__objc_const: 0x42a98
   __DATA.__objc_selrefs: 0x1fb80
-  __DATA.__objc_ivar: 0x2908
+  __DATA.__objc_ivar: 0x2900
   __DATA.__objc_data: 0x11b20
   __DATA.__data: 0x62c0
   __DATA.__bss: 0x3cb0

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 27627
+  Functions: 27624
   Symbols:   3520
-  CStrings:  34632
+  CStrings:  34636
 
CStrings:
+ "-[PDInAppPaymentService cachedPaymentSheetAttributionForBundleID:type:completion:]"
+ "-[PDPassLibrary _entitlementFilteredPassForProvisioningCredentialHash:]"
+ "-[PDPassLibrary forceImmediateRevocationCheck]"
+ "-[PDPassLibrary getMetadataForFieldWithProperties:handler:]"
+ "-[PDPassLibrary removeAllScheduledActivities]"
+ "-[PDPassLibrary shuffleGroups:]"
+ "-[PDPassLibrary submitVerificationCode:verificationData:forPassWithUniqueID:handler:]"
+ "Not removing pass %@ as stale while provisioning is in progress."
+ "Notice: %@ ignoring application identifier supplied by a client without private entitlement"
+ "PDPaymentWebServiceCoordinator.stale_pass_refetch"
+ "_entitlementFilteredPassForProvisioningCredentialHash:"
+ "_isEntitledToCountPasses"
+ "\xf0\xd3"
- "Not creating pass %@ from download while provisioning is in progress."
- "Not recreating pass %@ from download because provisioning removed it."
- "PDPaymentWebServiceCoordinator.deferred_pass_fetch_resume"
- "Provisioning finished, resuming deferred pass fetch for push topic %@."
- "_noteRemovedDuringProvisioning:"
- "_removedDuringProvisioningLock"
- "_uniqueIDsRemovedDuringProvisioning"
- "_wasRemovedDuringProvisioning:"
- "\xf0\xf3"
```
