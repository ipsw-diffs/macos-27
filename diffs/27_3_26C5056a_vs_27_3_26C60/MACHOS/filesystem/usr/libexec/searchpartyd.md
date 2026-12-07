## searchpartyd

> `/usr/libexec/searchpartyd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_classname`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift5_acfuncs`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__swift5_entry`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__auth_got`
- `__DATA.__objc_data`

```diff

 449.22.9.13.12
-  __TEXT.__text: 0x1912b64
+  __TEXT.__text: 0x191c768
   __TEXT.__auth_stubs: 0xb040
-  __TEXT.__objc_stubs: 0x8160
-  __TEXT.__objc_methlist: 0x4c7c
-  __TEXT.__objc_methname: 0x19948
-  __TEXT.__cstring: 0x30793
+  __TEXT.__objc_stubs: 0x8400
+  __TEXT.__objc_methlist: 0x4c9c
+  __TEXT.__objc_methname: 0x19b78
+  __TEXT.__cstring: 0x30993
   __TEXT.__objc_classname: 0x4e10
-  __TEXT.__objc_methtype: 0x59df
-  __TEXT.__oslogstring: 0x52eb3
-  __TEXT.__const: 0x9d4cc
-  __TEXT.__swift5_typeref: 0x25746
-  __TEXT.__constg_swiftt: 0x24ad0
+  __TEXT.__objc_methtype: 0x5b1f
+  __TEXT.__oslogstring: 0x53063
+  __TEXT.__const: 0x9dfcc
+  __TEXT.__swift5_typeref: 0x2583a
+  __TEXT.__constg_swiftt: 0x24bb0
   __TEXT.__swift5_builtin: 0x99c
-  __TEXT.__swift5_reflstr: 0x28ad1
-  __TEXT.__swift5_fieldmd: 0x2967c
-  __TEXT.__swift5_assocty: 0x31e0
-  __TEXT.__swift5_proto: 0x5fac
-  __TEXT.__swift5_types: 0x2218
+  __TEXT.__swift5_reflstr: 0x28d71
+  __TEXT.__swift5_fieldmd: 0x298bc
+  __TEXT.__swift5_assocty: 0x3240
+  __TEXT.__swift5_proto: 0x602c
+  __TEXT.__swift5_types: 0x2230
   __TEXT.__swift5_protos: 0x340
-  __TEXT.__swift_as_entry: 0x41e0
-  __TEXT.__swift_as_ret: 0x8a10
-  __TEXT.__swift_as_cont: 0xed28
+  __TEXT.__swift_as_entry: 0x41f4
+  __TEXT.__swift_as_ret: 0x8a54
+  __TEXT.__swift_as_cont: 0xeda4
   __TEXT.__swift5_acfuncs: 0x49c
-  __TEXT.__swift5_capture: 0x18e5c
+  __TEXT.__swift5_capture: 0x18eb8
   __TEXT.__swift5_mpenum: 0x9e0
   __TEXT.__swift5_entry: 0x8
-  __TEXT.__unwind_info: 0x5cc68
-  __TEXT.__eh_frame: 0x106084
-  __DATA_CONST.__const: 0x71460
+  __TEXT.__unwind_info: 0x5d408
+  __TEXT.__eh_frame: 0x106878
+  __DATA_CONST.__const: 0x718f0
   __DATA_CONST.__cfstring: 0xa0
   __DATA_CONST.__objc_classlist: 0xa10
   __DATA_CONST.__objc_catlist: 0x10

   __DATA_CONST.__objc_superrefs: 0x38
   __DATA_CONST.__linkguard: 0x15
   __DATA_CONST.__auth_got: 0x5828
-  __DATA_CONST.__got: 0x4260
-  __DATA_CONST.__auth_ptr: 0x53f0
-  __DATA.__objc_const: 0x1fdf8
-  __DATA.__objc_selrefs: 0x36e0
+  __DATA_CONST.__got: 0x4280
+  __DATA_CONST.__auth_ptr: 0x5410
+  __DATA.__objc_const: 0x1fe08
+  __DATA.__objc_selrefs: 0x3798
   __DATA.__objc_ivar: 0x174
   __DATA.__objc_data: 0x4c38
-  __DATA.__data: 0x47ce8
-  __DATA.__bss: 0xb7158
+  __DATA.__data: 0x47ec8
+  __DATA.__bss: 0xb8158
   __DATA.__common: 0x3d98
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/AppIntents.framework/Versions/A/AppIntents

   - /usr/lib/swift/libswift_DarwinFoundation1.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 70271
-  Symbols:   5623
-  CStrings:  14141
+  Functions: 70452
+  Symbols:   5627
+  CStrings:  14187
 
Symbols:
+ _$s8SPShared19LocalizationUtilityO5TableO13hardwareFaultyA2EmFWC
+ _OBJC_CLASS_$_NSListFormatter
+ _OBJC_CLASS_$_SPAccessoryHardwareFault
+ _OBJC_CLASS_$_SPAccessoryHardwareFaultTemplate
CStrings:
+ " hardwareFaultStatus: "
+ "%{public}s Invalid hardwareFaultStatusResponse"
+ "%{public}s hardwareFaultStatus unsupported: %{public}@"
+ "%{public}s hardwareFaultStatus: %{public}s"
+ ".hardwareFaultBit"
+ ".hardwareState2 ("
+ "<HardwareFaultStatus bits: "
+ "<HardwareFaultTemplate title: "
+ "Accessory reports hardware fault: %{public}s"
+ "BeaconManagerService.simulateHardwareFault"
+ "Simulating hardwareFaultStatus: %ld after %lds"
+ "WARNING_ITEM_HARDWARE_FAULT_SUBTITLE"
+ "WARNING_ITEM_HARDWARE_FAULT_TITLE"
+ "com.apple.findmy.hardwarefault"
+ "detailedSubtitle"
+ "faultIdentifier"
+ "faultType"
+ "faults"
+ "findMyAccessoryManager:didTransitionDeviceToState2:withReasons:faults:"
+ "hardwareFault beacon: %{private,mask.hash}s state2: %{bool}d status: %u title: %{public}s"
+ "hardwareFaultStatus"
+ "hardwareFaultTemplate"
+ "hardwareFaultTitle"
+ "isFatal"
+ "localizedStringByJoiningStrings:"
+ "setDetailedSubtitle:"
+ "setFaultIdentifier:"
+ "setFaultType:"
+ "setFaults:"
+ "setHardwareFaultDetailedSubtitle:"
+ "setHardwareFaultState2:"
+ "setHardwareFaultStatus:"
+ "setHardwareFaultSubtitle:"
+ "setHardwareFaultTemplate:"
+ "setHardwareFaultTitle:"
+ "setIsFatal:"
+ "setSubtitle:"
+ "simulateHardwareFault faults: %u state2: %{bool}d beacon: %{private,mask.hash}s"
+ "simulateHardwareFault:onBeacon:state2:completion:"
+ "simulatePairingHardwareFault"
+ "simulatePairingHardwareFaultDelay"
+ "subtitle"
+ "v40@0:8I16@\"NSUUID\"20B28@?<v@?@\"NSError\">32"
+ "v40@0:8I16@20B28@?32"
+ "v44@0:8@\"CLFindMyAccessoryManager\"16@\"NSUUID\"24Q32I40"
+ "v44@0:8@16@24Q32I40"
```
