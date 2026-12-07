## HealthDaemon

> `/System/Library/PrivateFrameworks/HealthDaemon.framework/Versions/A/HealthDaemon`

```diff

 7027.2.19.0.0
-  __TEXT.__text: 0xd38384
+  __TEXT.__text: 0xd394dc
   __TEXT.__objc_methlist: 0x49c14
   __TEXT.__const: 0x72720
-  __TEXT.__cstring: 0x8df72
+  __TEXT.__cstring: 0x8df8f
   __TEXT.__swift5_typeref: 0x454d
-  __TEXT.__swift5_capture: 0x1d14
-  __TEXT.__constg_swiftt: 0x41bc
+  __TEXT.__swift5_capture: 0x1d18
+  __TEXT.__constg_swiftt: 0x41c4
   __TEXT.__swift5_builtin: 0x154
   __TEXT.__swift5_reflstr: 0x2d18
   __TEXT.__swift5_fieldmd: 0x3038
   __TEXT.__swift5_assocty: 0xa48
   __TEXT.__swift5_proto: 0x574
   __TEXT.__swift5_types: 0x370
-  __TEXT.__oslogstring: 0x46daf
+  __TEXT.__oslogstring: 0x46def
   __TEXT.__swift5_mpenum: 0x30
   __TEXT.__swift5_protos: 0xcc
   __TEXT.__swift5_types2: 0x4

   __TEXT.__swift_as_cont: 0x1c
   __TEXT.__gcc_except_tab: 0x7b1c8
   __TEXT.__ustring: 0xb6
-  __TEXT.__unwind_info: 0x35ae0
-  __TEXT.__eh_frame: 0x6e38
+  __TEXT.__unwind_info: 0x35b18
+  __TEXT.__eh_frame: 0x6e78
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_protolist: 0xb48
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x18
-  __DATA_CONST.__objc_selrefs: 0x1bfc8
+  __DATA_CONST.__objc_selrefs: 0x1bfd0
   __DATA_CONST.__objc_protorefs: 0x300
   __DATA_CONST.__objc_superrefs: 0x1ef8
   __DATA_CONST.__objc_arraydata: 0x88c8
   __DATA_CONST.__got: 0x5dc8
-  __AUTH_CONST.__const: 0x3c4e0
+  __AUTH_CONST.__const: 0x3c540
   __AUTH_CONST.__cfstring: 0x41d60
   __AUTH_CONST.__objc_const: 0x880c0
   __AUTH_CONST.__weak_auth_got: 0x30

   __AUTH_CONST.__objc_arrayobj: 0x2190
   __AUTH_CONST.__objc_doubleobj: 0x3c0
   __AUTH_CONST.__auth_got: 0x3b68
-  __AUTH.__objc_data: 0x9830
+  __AUTH.__objc_data: 0x9838
   __AUTH.__data: 0x1bf0
   __DATA.__objc_ivar: 0x48c8
   __DATA.__data: 0x98d8

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 51816
-  Symbols:   90496
-  CStrings:  14405
+  Functions: 51831
+  Symbols:   90512
+  CStrings:  14407
 
Symbols:
+ -[HDDefaultAuthorizationSchemaProvider _isAuthorizedToReadDataTypeForObject:anchor:authorizationStatus:clientEntitlements:]
+ ___130-[HDDefaultAuthorizationSchemaProvider _objectsByFilteringCorrelatedObjects:anchor:authorizationStatusRecords:clientEntitlements:]_block_invoke
+ ___130-[HDDefaultAuthorizationSchemaProvider _objectsByFilteringCorrelatedObjects:anchor:authorizationStatusRecords:clientEntitlements:]_block_invoke_2
+ ___88-[HDHealthStoreServer remote_cyclingPowerWorkoutZoneConfigurationWrapperWithCompletion:]_block_invoke
+ ___88-[HDHealthStoreServer remote_cyclingPowerWorkoutZoneConfigurationWrapperWithCompletion:]_block_invoke_2
+ ___88-[HDHealthStoreServer remote_setPreferredManualHeartRateZonesForWrapper:withCompletion:]_block_invoke_2
+ ___88-[HDHealthStoreServer remote_setPreferredManualHeartRateZonesForWrapper:withCompletion:]_block_invoke_3
+ ___92-[HDHealthStoreServer remote_setCyclingPowerWorkoutZoneConfigurationWrapper:withCompletion:]_block_invoke
+ ___92-[HDHealthStoreServer remote_setCyclingPowerWorkoutZoneConfigurationWrapper:withCompletion:]_block_invoke_2
+ ___93-[HDHealthStoreServer remote_heartRateWorkoutZoneConfigurationSettingsWrapperWithCompletion:]_block_invoke
+ ___93-[HDHealthStoreServer remote_heartRateWorkoutZoneConfigurationSettingsWrapperWithCompletion:]_block_invoke_2
+ ___96-[HDHealthStoreServer remote_setPreferredHeartRateZoneConfigurationSourceString:withCompletion:]_block_invoke_2
+ ___96-[HDHealthStoreServer remote_setPreferredHeartRateZoneConfigurationSourceString:withCompletion:]_block_invoke_3
+ ___block_descriptor_64_e8_32s40s48s56s_e18_B16?0"HKSample"8l
+ ___block_descriptor_64_e8_32s40s48s56s_e28_"HKObject"16?0"HKObject"8l
+ _objc_msgSend$_removeAllCorrelatedObjects
+ _objc_msgSend$preferredWorkoutZoneConfigurationWrapperFor:quantityType:authorizationOracle:completionHandler:
- _objc_msgSend$preferredWorkoutZoneConfigurationWrapperFor:quantityType:completionHandler:
CStrings:
+ "@\"HKObject\"16@?0@\"HKObject\"8"
+ "[Configuration] Failed to look up read authorization for %@: %@"
```
