## AVConference

> `/System/Library/PrivateFrameworks/AVConference.framework/Versions/A/AVConference`

```diff

-2265.5.2.0.0
-  __TEXT.__text: 0x7d67bc
+2275.1.1.0.0
+  __TEXT.__text: 0x7d69d0
   __TEXT.__realtime: 0xea4
   __TEXT.__objc_methlist: 0x3a1b0
   __TEXT.__const: 0x18998
-  __TEXT.__cstring: 0x9f9ca
-  __TEXT.__oslogstring: 0x14475c
+  __TEXT.__cstring: 0x9faf5
+  __TEXT.__oslogstring: 0x144764
   __TEXT.__gcc_except_tab: 0x3290
   __TEXT.__ustring: 0x2d4
   __TEXT.__dlopen_cstrs: 0x56

   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x3f20
+  __DATA_CONST.__const: 0x3f60
   __DATA_CONST.__objc_classlist: 0x14a0
   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0x508

   __DATA_CONST.__objc_arraydata: 0x2790
   __DATA_CONST.__got: 0x1b08
   __AUTH_CONST.__const: 0x8a68
-  __AUTH_CONST.__cfstring: 0x29440
+  __AUTH_CONST.__cfstring: 0x29540
   __AUTH_CONST.__objc_const: 0x6c9f0
   __AUTH_CONST.__weak_auth_got: 0x28
   __AUTH_CONST.__objc_intobj: 0x4e00

   - /usr/lib/libtailspin.dylib
   - /usr/lib/libz.1.dylib
   Functions: 35665
-  Symbols:   52940
-  CStrings:  33746
+  Symbols:   52950
+  CStrings:  33754
 
Symbols:
+ _VCBundlerEnqueueErrorPropagationThreshold
+ _VCRTXSerializationFixThreshold
+ _VCRampUpStuckFixThreshold
+ _VCUplinkOvershootFixThreshold
+ _kVCExperimentEnableBundlerEnqueueErrorPropagation
+ _kVCExperimentEnableRTXSerializationFix
+ _kVCExperimentEnableRampUpStuckFix
+ _kVCExperimentEnableUplinkOvershootFix
+ _objc_msgSend$setupLocalABTestSwitches
+ _objc_msgSend$setupLocalOnOffSwitches
Functions:
~ __AVCRateController_ConfigureInternal : 15696 -> 15764
~ __VideoTransmitter_UpdateParametersForABTesting : 1676 -> 1736
~ -[VCSession createMediaQueue] : 1264 -> 1284
~ ___58-[VCSessionParticipantLocal handleActiveConnectionChange:]_block_invoke : 1696 -> 1732
~ -[VCSwitchManager initializeLocalSwitches] : 668 -> 704
~ -[VCControlChannelMultiWay addNewKeyMaterial:] : 196 -> 220
~ _VCExperimentDefinitions_ExperimentConfigurations : 2296 -> 2520
~ +[VCServerBag pullStoreBagKeys] : 6548 -> 6612
CStrings:
+ " [%s] %s:%d SwitchManager: A/B testing turned off - using master local switch: %08X"
+ "2275.1.1"
+ "enableBundlerEnqueueErrorPropagation"
+ "enableRTXSerializationFix"
+ "enableRampUpStuckFix"
+ "enableUplinkOvershootFix"
+ "vc-experiment-bundler-enqueue-error-propagation-threshold"
+ "vc-experiment-rampup-stuck-fix-threshold"
+ "vc-experiment-rtx-serialization-fix-threshold"
+ "vc-experiment-uplink-overshoot-fix-threshold"
- " [%s] %s:%d SwitchManager: Non-seed build - using master local switch: %08X"
- "2265.5.2"
```
