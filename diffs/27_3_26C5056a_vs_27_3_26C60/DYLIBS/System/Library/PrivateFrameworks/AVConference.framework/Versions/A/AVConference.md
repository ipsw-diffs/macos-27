## AVConference

> `/System/Library/PrivateFrameworks/AVConference.framework/Versions/A/AVConference`

```diff

 2265.5.2.0.0
-  __TEXT.__text: 0x7d61c0
+  __TEXT.__text: 0x7d67bc
   __TEXT.__realtime: 0xea4
-  __TEXT.__objc_methlist: 0x3a188
+  __TEXT.__objc_methlist: 0x3a1b0
   __TEXT.__const: 0x18998
-  __TEXT.__cstring: 0x9f968
-  __TEXT.__oslogstring: 0x1446c5
-  __TEXT.__gcc_except_tab: 0x326c
+  __TEXT.__cstring: 0x9f9ca
+  __TEXT.__oslogstring: 0x14475c
+  __TEXT.__gcc_except_tab: 0x3290
   __TEXT.__ustring: 0x2d4
   __TEXT.__dlopen_cstrs: 0x56
-  __TEXT.__unwind_info: 0x1b9e8
+  __TEXT.__unwind_info: 0x1ba00
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0x508
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x186d8
+  __DATA_CONST.__objc_selrefs: 0x186f0
   __DATA_CONST.__objc_protorefs: 0x48
   __DATA_CONST.__objc_superrefs: 0x1240
   __DATA_CONST.__objc_arraydata: 0x2790
   __DATA_CONST.__got: 0x1b08
-  __AUTH_CONST.__const: 0x8a38
+  __AUTH_CONST.__const: 0x8a68
   __AUTH_CONST.__cfstring: 0x29440
   __AUTH_CONST.__objc_const: 0x6c9f0
   __AUTH_CONST.__weak_auth_got: 0x28

   - /usr/lib/libspindump.dylib
   - /usr/lib/libtailspin.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 35659
-  Symbols:   52932
-  CStrings:  33743
+  Functions: 35665
+  Symbols:   52940
+  CStrings:  33746
 
Symbols:
+ -[VCMediaStreamManager isStreamToken:ownedByClientPID:]
+ -[VCRemoteVideoManager isClientAuthorizedToInitializeWithArguments:auditToken:entitlementStatus:]
+ -[VCVideoCaptureServer sendMessageToCameraPreviewClients:arguments:]
+ GCC_except_table126
+ GCC_except_table189
+ GCC_except_table237
+ GCC_except_table239
+ GCC_except_table255
+ GCC_except_table280
+ GCC_except_table289
+ GCC_except_table292
+ GCC_except_table295
+ GCC_except_table338
+ ___55-[VCMediaStreamManager isStreamToken:ownedByClientPID:]_block_invoke
+ ___68-[VCVideoCaptureServer sendMessageToCameraPreviewClients:arguments:]_block_invoke
+ ___block_descriptor_40_e8_32o_e39_B64?0"NSDictionary"8{?=[8I]}16q48^56l
+ _objc_msgSend$isClientAuthorizedToInitializeWithArguments:auditToken:entitlementStatus:
+ _objc_msgSend$isStreamToken:ownedByClientPID:
+ _objc_msgSend$sendMessageToCameraPreviewClients:arguments:
- GCC_except_table185
- GCC_except_table231
- GCC_except_table233
- GCC_except_table253
- GCC_except_table278
- GCC_except_table287
- GCC_except_table290
- GCC_except_table293
- GCC_except_table336
- _objc_msgSend$setupLocalABTestSwitches
- _objc_msgSend$setupLocalOnOffSwitches
CStrings:
+ " [%s] %s:%d %@(%p) Public client does not own stream. streamToken=%ld clientPID=%d"
+ " [%s] %s:%d Public client does not own stream. streamToken=%ld clientPID=%d"
+ " [%s] %s:%d SwitchManager: Non-seed build - using master local switch: %08X"
+ "-[VCRemoteVideoManager isClientAuthorizedToInitializeWithArguments:auditToken:entitlementStatus:]"
- " [%s] %s:%d SwitchManager: A/B testing turned off - using master local switch: %08X"
```
