## SPOwner

> `/System/Library/PrivateFrameworks/SPOwner.framework/Versions/A/SPOwner`

```diff

 449.22.9.13.12
-  __TEXT.__text: 0x7c888
-  __TEXT.__objc_methlist: 0xbf7c
+  __TEXT.__text: 0x7d594
+  __TEXT.__objc_methlist: 0xc204
   __TEXT.__const: 0x638
-  __TEXT.__gcc_except_tab: 0x1514
-  __TEXT.__cstring: 0x6c39
+  __TEXT.__gcc_except_tab: 0x1528
+  __TEXT.__cstring: 0x6cf9
   __TEXT.__oslogstring: 0x8598
   __TEXT.__constg_swiftt: 0x168
   __TEXT.__swift5_typeref: 0x139

   __TEXT.__swift_as_entry: 0x1c
   __TEXT.__swift_as_ret: 0x18
   __TEXT.__swift_as_cont: 0x8
-  __TEXT.__unwind_info: 0x2ff0
+  __TEXT.__unwind_info: 0x3030
   __TEXT.__eh_frame: 0x330
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
   __DATA_CONST.__const: 0x8a0
-  __DATA_CONST.__objc_classlist: 0x468
+  __DATA_CONST.__objc_classlist: 0x478
   __DATA_CONST.__objc_protolist: 0x1d0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3f28
+  __DATA_CONST.__objc_selrefs: 0x3ff0
   __DATA_CONST.__objc_protorefs: 0xc8
   __DATA_CONST.__objc_superrefs: 0x390
   __DATA_CONST.__objc_arraydata: 0x28
-  __DATA_CONST.__got: 0x618
-  __AUTH_CONST.__const: 0x2228
-  __AUTH_CONST.__cfstring: 0x61a0
-  __AUTH_CONST.__objc_const: 0x14ba8
+  __DATA_CONST.__got: 0x628
+  __AUTH_CONST.__const: 0x2258
+  __AUTH_CONST.__cfstring: 0x6320
+  __AUTH_CONST.__objc_const: 0x150f8
   __AUTH_CONST.__objc_intobj: 0xd8
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__auth_got: 0x5f8
-  __AUTH.__objc_data: 0x1d8
-  __DATA.__objc_ivar: 0xf8c
+  __AUTH.__objc_data: 0x278
+  __DATA.__objc_ivar: 0xfd8
   __DATA.__data: 0x1600
   __DATA.__bss: 0x6e0
   __DATA_DIRTY.__objc_data: 0x2a48

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 4468
-  Symbols:   8828
-  CStrings:  1620
+  Functions: 4518
+  Symbols:   8947
+  CStrings:  1632
 
Symbols:
+ +[SPAccessoryHardwareFault supportsSecureCoding]
+ +[SPAccessoryHardwareFaultTemplate supportsSecureCoding]
+ -[SPAccessoryHardwareFault .cxx_destruct]
+ -[SPAccessoryHardwareFault copyWithZone:]
+ -[SPAccessoryHardwareFault encodeWithCoder:]
+ -[SPAccessoryHardwareFault faultIdentifier]
+ -[SPAccessoryHardwareFault faultType]
+ -[SPAccessoryHardwareFault initWithCoder:]
+ -[SPAccessoryHardwareFault isFatal]
+ -[SPAccessoryHardwareFault partName]
+ -[SPAccessoryHardwareFault setFaultIdentifier:]
+ -[SPAccessoryHardwareFault setFaultType:]
+ -[SPAccessoryHardwareFault setIsFatal:]
+ -[SPAccessoryHardwareFault setPartName:]
+ -[SPAccessoryHardwareFaultTemplate .cxx_destruct]
+ -[SPAccessoryHardwareFaultTemplate copyWithZone:]
+ -[SPAccessoryHardwareFaultTemplate detailedSubtitle]
+ -[SPAccessoryHardwareFaultTemplate encodeWithCoder:]
+ -[SPAccessoryHardwareFaultTemplate faults]
+ -[SPAccessoryHardwareFaultTemplate initWithCoder:]
+ -[SPAccessoryHardwareFaultTemplate setDetailedSubtitle:]
+ -[SPAccessoryHardwareFaultTemplate setFaults:]
+ -[SPAccessoryHardwareFaultTemplate setSubtitle:]
+ -[SPAccessoryHardwareFaultTemplate setTitle:]
+ -[SPAccessoryHardwareFaultTemplate subtitle]
+ -[SPAccessoryHardwareFaultTemplate title]
+ -[SPApplicationBeacon hardwareFaultDetailedSubtitle]
+ -[SPApplicationBeacon hardwareFaultState2]
+ -[SPApplicationBeacon hardwareFaultStatus]
+ -[SPApplicationBeacon hardwareFaultSubtitle]
+ -[SPApplicationBeacon hardwareFaultTitle]
+ -[SPApplicationBeacon setHardwareFaultDetailedSubtitle:]
+ -[SPApplicationBeacon setHardwareFaultState2:]
+ -[SPApplicationBeacon setHardwareFaultStatus:]
+ -[SPApplicationBeacon setHardwareFaultSubtitle:]
+ -[SPApplicationBeacon setHardwareFaultTitle:]
+ -[SPDiscoveredAccessoryProductInformation hardwareFaultTemplate]
+ -[SPDiscoveredAccessoryProductInformation setHardwareFaultTemplate:]
+ -[SPInternalSimpleBeacon hardwareFaultDetailedSubtitle]
+ -[SPInternalSimpleBeacon hardwareFaultState2]
+ -[SPInternalSimpleBeacon hardwareFaultStatus]
+ -[SPInternalSimpleBeacon hardwareFaultSubtitle]
+ -[SPInternalSimpleBeacon hardwareFaultTitle]
+ -[SPInternalSimpleBeacon setHardwareFaultDetailedSubtitle:]
+ -[SPInternalSimpleBeacon setHardwareFaultState2:]
+ -[SPInternalSimpleBeacon setHardwareFaultStatus:]
+ -[SPInternalSimpleBeacon setHardwareFaultSubtitle:]
+ -[SPInternalSimpleBeacon setHardwareFaultTitle:]
+ -[SPOwnerSession simulateHardwareFault:onBeacon:state2:completion:]
+ GCC_except_table121
+ GCC_except_table124
+ GCC_except_table140
+ GCC_except_table171
+ GCC_except_table179
+ GCC_except_table183
+ GCC_except_table189
+ GCC_except_table190
+ GCC_except_table196
+ GCC_except_table199
+ GCC_except_table202
+ GCC_except_table205
+ GCC_except_table208
+ GCC_except_table213
+ GCC_except_table226
+ GCC_except_table231
+ GCC_except_table236
+ GCC_except_table241
+ _OBJC_CLASS_$_SPAccessoryHardwareFault
+ _OBJC_CLASS_$_SPAccessoryHardwareFaultTemplate
+ _OBJC_IVAR_$_SPAccessoryHardwareFault._faultIdentifier
+ _OBJC_IVAR_$_SPAccessoryHardwareFault._faultType
+ _OBJC_IVAR_$_SPAccessoryHardwareFault._isFatal
+ _OBJC_IVAR_$_SPAccessoryHardwareFault._partName
+ _OBJC_IVAR_$_SPAccessoryHardwareFaultTemplate._detailedSubtitle
+ _OBJC_IVAR_$_SPAccessoryHardwareFaultTemplate._faults
+ _OBJC_IVAR_$_SPAccessoryHardwareFaultTemplate._subtitle
+ _OBJC_IVAR_$_SPAccessoryHardwareFaultTemplate._title
+ _OBJC_IVAR_$_SPApplicationBeacon._hardwareFaultDetailedSubtitle
+ _OBJC_IVAR_$_SPApplicationBeacon._hardwareFaultState2
+ _OBJC_IVAR_$_SPApplicationBeacon._hardwareFaultStatus
+ _OBJC_IVAR_$_SPApplicationBeacon._hardwareFaultSubtitle
+ _OBJC_IVAR_$_SPApplicationBeacon._hardwareFaultTitle
+ _OBJC_IVAR_$_SPDiscoveredAccessoryProductInformation._hardwareFaultTemplate
+ _OBJC_IVAR_$_SPInternalSimpleBeacon._hardwareFaultDetailedSubtitle
+ _OBJC_IVAR_$_SPInternalSimpleBeacon._hardwareFaultState2
+ _OBJC_IVAR_$_SPInternalSimpleBeacon._hardwareFaultStatus
+ _OBJC_IVAR_$_SPInternalSimpleBeacon._hardwareFaultSubtitle
+ _OBJC_IVAR_$_SPInternalSimpleBeacon._hardwareFaultTitle
+ _OBJC_METACLASS_$_SPAccessoryHardwareFault
+ _OBJC_METACLASS_$_SPAccessoryHardwareFaultTemplate
+ __OBJC_$_CLASS_METHODS_SPAccessoryHardwareFault
+ __OBJC_$_CLASS_METHODS_SPAccessoryHardwareFaultTemplate
+ __OBJC_$_CLASS_PROP_LIST_SPAccessoryHardwareFault
+ __OBJC_$_CLASS_PROP_LIST_SPAccessoryHardwareFaultTemplate
+ __OBJC_$_INSTANCE_METHODS_SPAccessoryHardwareFault
+ __OBJC_$_INSTANCE_METHODS_SPAccessoryHardwareFaultTemplate
+ __OBJC_$_INSTANCE_VARIABLES_SPAccessoryHardwareFault
+ __OBJC_$_INSTANCE_VARIABLES_SPAccessoryHardwareFaultTemplate
+ __OBJC_$_PROP_LIST_SPAccessoryHardwareFault
+ __OBJC_$_PROP_LIST_SPAccessoryHardwareFaultTemplate
+ __OBJC_CLASS_PROTOCOLS_$_SPAccessoryHardwareFault
+ __OBJC_CLASS_PROTOCOLS_$_SPAccessoryHardwareFaultTemplate
+ __OBJC_CLASS_RO_$_SPAccessoryHardwareFault
+ __OBJC_CLASS_RO_$_SPAccessoryHardwareFaultTemplate
+ __OBJC_METACLASS_RO_$_SPAccessoryHardwareFault
+ __OBJC_METACLASS_RO_$_SPAccessoryHardwareFaultTemplate
+ ___67-[SPOwnerSession simulateHardwareFault:onBeacon:state2:completion:]_block_invoke
+ ___block_descriptor_61_e8_32s40bs48w_e5_v8?0l
+ _objc_msgSend$detailedSubtitle
+ _objc_msgSend$faultIdentifier
+ _objc_msgSend$faultType
+ _objc_msgSend$faults
+ _objc_msgSend$hardwareFaultDetailedSubtitle
+ _objc_msgSend$hardwareFaultState2
+ _objc_msgSend$hardwareFaultStatus
+ _objc_msgSend$hardwareFaultSubtitle
+ _objc_msgSend$hardwareFaultTemplate
+ _objc_msgSend$hardwareFaultTitle
+ _objc_msgSend$isFatal
+ _objc_msgSend$setDetailedSubtitle:
+ _objc_msgSend$setFaultIdentifier:
+ _objc_msgSend$setFaultType:
+ _objc_msgSend$setFaults:
+ _objc_msgSend$setHardwareFaultDetailedSubtitle:
+ _objc_msgSend$setHardwareFaultState2:
+ _objc_msgSend$setHardwareFaultStatus:
+ _objc_msgSend$setHardwareFaultSubtitle:
+ _objc_msgSend$setHardwareFaultTemplate:
+ _objc_msgSend$setHardwareFaultTitle:
+ _objc_msgSend$setIsFatal:
+ _objc_msgSend$setSubtitle:
+ _objc_msgSend$setTitle:
+ _objc_msgSend$simulateHardwareFault:onBeacon:state2:completion:
+ _objc_msgSend$subtitle
- GCC_except_table135
- GCC_except_table155
- GCC_except_table181
- GCC_except_table185
- GCC_except_table188
- GCC_except_table192
- GCC_except_table197
- GCC_except_table200
- GCC_except_table203
- GCC_except_table206
- GCC_except_table209
- GCC_except_table224
- GCC_except_table229
- GCC_except_table234
- GCC_except_table239
CStrings:
+ "+:"
+ "detailedSubtitle"
+ "faultIdentifier"
+ "faultType"
+ "faults"
+ "hardwareFaultDetailedSubtitle"
+ "hardwareFaultState2"
+ "hardwareFaultStatus"
+ "hardwareFaultSubtitle"
+ "hardwareFaultTemplate"
+ "hardwareFaultTitle"
+ "isFatal"
+ "subtitle"
- "+9"
```
