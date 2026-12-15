## SystemStatus

> `/System/Library/PrivateFrameworks/SystemStatus.framework/Versions/A/SystemStatus`

```diff

-288.2.8.0.0
-  __TEXT.__text: 0x3de6c
-  __TEXT.__objc_methlist: 0x5358
+288.3.1.0.0
+  __TEXT.__text: 0x3e5ec
+  __TEXT.__objc_methlist: 0x5398
   __TEXT.__const: 0x108
-  __TEXT.__cstring: 0x2fff
+  __TEXT.__cstring: 0x3051
   __TEXT.__gcc_except_tab: 0x3d4
   __TEXT.__oslogstring: 0x1444
-  __TEXT.__unwind_info: 0x1d20
+  __TEXT.__unwind_info: 0x1d28
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x110
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x15a8
+  __DATA_CONST.__objc_selrefs: 0x15d0
   __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0x260
   __DATA_CONST.__objc_arraydata: 0x18
   __DATA_CONST.__got: 0x3e8
-  __AUTH_CONST.__const: 0x1780
-  __AUTH_CONST.__cfstring: 0x2de0
-  __AUTH_CONST.__objc_const: 0x9c20
+  __AUTH_CONST.__const: 0x17b0
+  __AUTH_CONST.__cfstring: 0x2e20
+  __AUTH_CONST.__objc_const: 0x9cc0
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__auth_got: 0x0
-  __DATA.__objc_ivar: 0x350
+  __DATA.__objc_ivar: 0x35c
   __DATA.__common: 0x10
   __DATA_DIRTY.__objc_ivar: 0x8
   __DATA_DIRTY.__objc_data: 0x23a0

   - /System/Library/PrivateFrameworks/BaseBoard.framework/Versions/A/BaseBoard
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 2063
-  Symbols:   4184
-  CStrings:  543
+  Functions: 2072
+  Symbols:   4201
+  CStrings:  546
 
Symbols:
+ -[STMediaStatusDomainData isCameraSensorDeniedUntilReboot]
+ -[STMediaStatusDomainData isMicrophoneSensorDeniedUntilReboot]
+ -[STMediaStatusDomainDataDiff initWithChanges:microphoneAttributionListDataDiff:mutedMicrophoneRecordingAttributionListDataDiff:systemAudioRecordingAttributionListDataDiff:cameraAttributionListDataDiff:screenCaptureAttributionListDataDiff:]
+ -[STMutableMediaStatusDomainData setCameraSensorDeniedUntilReboot:]
+ -[STMutableMediaStatusDomainData setMicrophoneSensorDeniedUntilReboot:]
+ GCC_except_table45
+ _OBJC_IVAR_$_STMediaStatusDomainData._cameraSensorDeniedUntilReboot
+ _OBJC_IVAR_$_STMediaStatusDomainData._microphoneSensorDeniedUntilReboot
+ _OBJC_IVAR_$_STMediaStatusDomainDataDiff._changes
+ ___35-[STMediaStatusDomainData isEqual:]_block_invoke_3
+ ___39-[STMediaStatusDomainDataDiff isEqual:]_block_invoke_5
+ ___50-[STMediaStatusDomainDataDiff applyToMutableData:]_block_invoke
+ ___block_descriptor_40_e8_32s_e17_"BSSettings"8?0l
+ _objc_msgSend$initWithChanges:microphoneAttributionListDataDiff:mutedMicrophoneRecordingAttributionListDataDiff:systemAudioRecordingAttributionListDataDiff:cameraAttributionListDataDiff:screenCaptureAttributionListDataDiff:
+ _objc_msgSend$isCameraSensorDeniedUntilReboot
+ _objc_msgSend$isMicrophoneSensorDeniedUntilReboot
+ _objc_msgSend$setCameraSensorDeniedUntilReboot:
+ _objc_msgSend$setMicrophoneSensorDeniedUntilReboot:
- GCC_except_table43
CStrings:
+ "@\"BSSettings\"8@?0"
+ "cameraSensorDeniedUntilReboot"
+ "microphoneSensorDeniedUntilReboot"
```
