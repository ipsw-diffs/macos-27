## AppleCameraISPExclaveKitServices

> `/System/Library/PrivateFrameworks/AppleCameraISPExclaveKitServices.framework/Versions/A/AppleCameraISPExclaveKitServices`

```diff

-20.203.1.0.0
-  __TEXT.__text: 0x35ef8
+20.306.0.0.0
+  __TEXT.__text: 0x3630c
   __TEXT.__const: 0x362
-  __TEXT.__gcc_except_tab: 0x974
-  __TEXT.__oslogstring: 0x48fe
-  __TEXT.__cstring: 0x9ed7
+  __TEXT.__gcc_except_tab: 0x97c
+  __TEXT.__oslogstring: 0x49a6
+  __TEXT.__cstring: 0xa08b
   __TEXT.__constg_swiftt: 0x48
   __TEXT.__swift5_typeref: 0x6
   __TEXT.__swift5_fieldmd: 0x10
   __TEXT.__swift5_types: 0x4
-  __TEXT.__unwind_info: 0x1458
+  __TEXT.__unwind_info: 0x1470
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __DATA_CONST.__const: 0x6f0

   __DATA_CONST.__weak_got: 0x8
   __DATA_CONST.__got: 0x0
   __AUTH_CONST.__const: 0xf20
-  __AUTH_CONST.__cfstring: 0x740
+  __AUTH_CONST.__cfstring: 0x760
   __AUTH_CONST.__objc_const: 0x90
   __AUTH_CONST.__weak_auth_got: 0x28
-  __AUTH_CONST.__auth_got: 0x448
+  __AUTH_CONST.__auth_got: 0x468
   __AUTH.__data: 0x98
-  __DATA.__data: 0x118cbc
+  __DATA.__data: 0x118dc4
   __DATA.__common: 0x98
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 1294
-  Symbols:   813
-  CStrings:  898
+  Functions: 1300
+  Symbols:   820
+  CStrings:  903
 
Symbols:
+ GCC_except_table19
+ __Z13isPerFrameCmdj
+ __Z20isPerFrameLogEnabledP21ISPExclaveKitDefaults
+ __ZN28ISPExclaveKitFileDumpService19waitForPendingDumpsEm
+ _dispatch_group_create
+ _dispatch_group_enter
+ _dispatch_group_leave
+ _dispatch_group_wait
- _applecamera_ispexclavekitshared_ekstrobetype__raw_decode
Functions:
~ __ZN28ISPExclaveKitFileDumpServiceC2Ebb : 912 -> 872
~ __ZN28ISPExclaveKitFileDumpService18dumpOneBufferAsyncEP21FileServiceBufferInfo : 228 -> 244
+ __ZN28ISPExclaveKitFileDumpService19waitForPendingDumpsEm
~ ____ZN28ISPExclaveKitFileDumpService16_spawnDumpThreadEv_block_invoke : 688 -> 716
~ _OUTLINED_FUNCTION_4 : 12 -> 28
~ _OUTLINED_FUNCTION_5 : 20 -> 12
~ _OUTLINED_FUNCTION_7 : 12 -> 20
~ _OUTLINED_FUNCTION_8 : 20 -> 12
- _OUTLINED_FUNCTION_2
+ __Z13isPerFrameCmdj
~ __Z20ispExclaveKitCommandP20sExclaveKitIspCmdHdr : 6544 -> 6856
~ ____Z37ispExclaveKitCommandChGetGmcAnalyticsP20sExclaveKitIspCmdHdr_block_invoke : 928 -> 940
~ ____Z28ispExclaveKitCommandChRunFidP20sExclaveKitIspCmdHdr_block_invoke : 824 -> 836
~ __ZN18ISPExclaveKitTimerC2Ev : 392 -> 384
- __ZN18ISPExclaveKitTimer11updateStateEb
+ __ZN18ISPExclaveKitTimer11updateStateEb
~ ____Z29ispExclaveKitCommandChRunAdv2P20sExclaveKitIspCmdHdr_block_invoke : 764 -> 776
~ __Z23exclaveKitDefaultsResetP21ISPExclaveKitDefaults : 32 -> 36
~ __Z22exclaveKitDefaultsInitP21ISPExclaveKitDefaults : 480 -> 552
+ __Z20isPerFrameLogEnabledP21ISPExclaveKitDefaults
~ __Z32ispExclavePrivatePropertiesResetv : 1204 -> 1224
~ __Z28ispExclaveKitCommandChRunIspP20sExclaveKitIspCmdHdr : 816 -> 744
~ _applecamera_attentionawarenessmodule_ekgmcanalyticsoutput__decode : 1024 -> 1036
~ _applecamera_fidflowmodule_ekfidflow_channelrunattentiondetectv2 : 1292 -> 1020
~ _applecamera_fidflowmodule_ekfidflow_channelrunfidflow : 872 -> 880
- _applecamera_ispexclavekitshared_ekstrobetype__raw_decode
~ _applecamera_fidflowmodule_frameinfo__raw_decode : 184 -> 332
~ __ZN28ISPExclaveKitFileDumpServiceC2Ebb.cold.1 : 108 -> 124
+ __ZN28ISPExclaveKitFileDumpServiceC2Ebb.cold.2
~ __ZN28ISPExclaveKitFileDumpService14_copyoutBufferEP21FileServiceBufferInfo.cold.7 : 84 -> 80
~ __ZN28ISPExclaveKitFileDumpService11_dumpBufferEP21FileServiceBufferInfo.cold.1 : 88 -> 100
~ __ZN28ISPExclaveKitFileDumpService11_dumpBufferEP21FileServiceBufferInfo.cold.5 : 72 -> 68
+ __ZN28ISPExclaveKitFileDumpService19waitForPendingDumpsEm.cold.1
~ __Z20ispExclaveKitCommandP20sExclaveKitIspCmdHdr.cold.4 : 96 -> 64
~ __Z20ispExclaveKitCommandP20sExclaveKitIspCmdHdr.cold.5 : 64 -> 96
~ __Z20ispExclaveKitCommandP20sExclaveKitIspCmdHdr.cold.7 : 96 -> 64
~ __Z20ispExclaveKitCommandP20sExclaveKitIspCmdHdr.cold.8 : 64 -> 96
~ __Z20ispExclaveKitCommandP20sExclaveKitIspCmdHdr.cold.54 : 88 -> 64
~ __Z20ispExclaveKitCommandP20sExclaveKitIspCmdHdr.cold.55 : 64 -> 88
~ __Z20ispExclaveKitCommandP20sExclaveKitIspCmdHdr.cold.56 : 88 -> 64
~ __Z20ispExclaveKitCommandP20sExclaveKitIspCmdHdr.cold.57 : 64 -> 88
~ __Z20ispExclaveKitCommandP20sExclaveKitIspCmdHdr.cold.68 : 84 -> 64
+ __Z20ispExclaveKitCommandP20sExclaveKitIspCmdHdr.cold.69
+ __ZN18ISPExclaveKitTimerD2Ev.cold.1
- __ZN18ISPExclaveKitTimerD2Ev.cold.1
+ __Z22exclaveKitDefaultsInitP21ISPExclaveKitDefaults.cold.7
~ __Z28ispExclaveKitCommandChRunIspP20sExclaveKitIspCmdHdr.cold.2 : 88 -> 84
~ __Z28ispExclaveKitCommandChRunIspP20sExclaveKitIspCmdHdr.cold.3 : 84 -> 88
+ __Z28ispExclaveKitCommandChRunIspP20sExclaveKitIspCmdHdr.cold.4
CStrings:
+ "%s:%d - Dump pending host metadata buffer before ChStop, chIdx=%u\n"
+ "%s:%d - Timed out after 5000 ms waiting for pending dumps, chIdx=%zu\n"
+ "%s:%d - perFrameLogEnabled=%d\n"
+ "perFrameLogEnabled"
+ "v264@?0{applecamera_attentionawarenessmodule_ekattentionawareness_getgmcanalytics__result_s=C(?={applecamera_exclavesispshared_exclavesisperror_s=Q}{applecamera_attentionawarenessmodule_ekgmcanalyticsoutput_s=IBQ{applecamera_attentionawarenessmodule_gmccontrollerstatus_s=Q}QdQdddddBddddQBddddBddddddBIQ})}8"
+ "v344@?0{applecamera_fidflowmodule_ekfidflow_channelrunfidflow__result_s=C(?={applecamera_exclavesispshared_exclavesisperror_s=Q}{applecamera_fidflowmodule_fidresult_s={applecamera_fidflowmodule_frameinfo_s=Q{applecamera_fidflowmodule_fidframetype_s=Q}II{applecamera_fidflowmodule_bufferdescriptor_s=QQQ{applecamera_fidflowmodule_bufferformatdescriptor_s=IIII{applecamera_fidflowmodule_elementformat_s=Q}{applecamera_fidflowmodule_channellayout_s=Q}I}}{applecamera_fidflowmodule_bufferdescriptor_s=QQQ{applecamera_fidflowmodule_bufferformatdescriptor_s=IIII{applecamera_fidflowmodule_elementformat_s=Q}{applecamera_fidflowmodule_channellayout_s=Q}I}}{applecamera_fidflowmodule_bufferdescriptor_s=QQQ{applecamera_fidflowmodule_bufferformatdescriptor_s=IIII{applecamera_fidflowmodule_elementformat_s=Q}{applecamera_fidflowmodule_channellayout_s=Q}I}}{applecamera_fidflowmodule_bufferdescriptor_s=QQQ{applecamera_fidflowmodule_bufferformatdescriptor_s=IIII{applecamera_fidflowmodule_elementformat_s=Q}{applecamera_fidflowmodule_channellayout_s=Q}I}}}{applecamera_fidflowmodule_fidstate_s=BI}{applecamera_fidflowmodule_fidattentioninfo_s={applecamera_fidflowmodule_facerectf_s=ffff}{applecamera_fidflowmodule_headpose_s=fffIf}BB}})}8"
+ "v384@?0{applecamera_fidflowmodule_ekfidflow_channelrunattentiondetectv2__result_s=C(?={applecamera_exclavesispshared_exclavesisperror_s=Q}{applecamera_fidflowmodule_attentiondetectresultv2_s={applecamera_exclavesispshared_exclavesispresultcommon_s=QB}{applecamera_fidflowmodule_frameinfo_s=Q{applecamera_fidflowmodule_fidframetype_s=Q}II{applecamera_fidflowmodule_bufferdescriptor_s=QQQ{applecamera_fidflowmodule_bufferformatdescriptor_s=IIII{applecamera_fidflowmodule_elementformat_s=Q}{applecamera_fidflowmodule_channellayout_s=Q}I}}{applecamera_fidflowmodule_bufferdescriptor_s=QQQ{applecamera_fidflowmodule_bufferformatdescriptor_s=IIII{applecamera_fidflowmodule_elementformat_s=Q}{applecamera_fidflowmodule_channellayout_s=Q}I}}{applecamera_fidflowmodule_bufferdescriptor_s=QQQ{applecamera_fidflowmodule_bufferformatdescriptor_s=IIII{applecamera_fidflowmodule_elementformat_s=Q}{applecamera_fidflowmodule_channellayout_s=Q}I}}{applecamera_fidflowmodule_bufferdescriptor_s=QQQ{applecamera_fidflowmodule_bufferformatdescriptor_s=IIII{applecamera_fidflowmodule_elementformat_s=Q}{applecamera_fidflowmodule_channellayout_s=Q}I}}}{applecamera_attentionawarenessmodule_attentioninfo2_s=BB{applecamera_attentionawarenessmodule_facerect2_s=ffff{applecamera_attentionawarenessmodule_faceconfidence_s=Q}}{applecamera_attentionawarenessmodule_faceangle2_s=fff{applecamera_attentionawarenessmodule_facedistance_s=Q}}{applecamera_attentionawarenessmodule_faceorientation2_s=Q}}II})}8"
+ "waitForPendingDumps"
- "v264@?0{applecamera_attentionawarenessmodule_ekattentionawareness_getgmcanalytics__result_s=C(?={applecamera_exclavesispshared_exclavesisperror_s=Q}{applecamera_attentionawarenessmodule_ekgmcanalyticsoutput_s=BQ{applecamera_attentionawarenessmodule_gmccontrollerstatus_s=Q}QdQdddddBddddQBddddBddddddBIQ})}8"
- "v280@?0{applecamera_fidflowmodule_ekfidflow_channelrunfidflow__result_s=C(?={applecamera_exclavesispshared_exclavesisperror_s=Q}{applecamera_fidflowmodule_fidresult_s={applecamera_fidflowmodule_frameinfo_s=Q{applecamera_fidflowmodule_fidframetype_s=Q}II{applecamera_fidflowmodule_bufferdescriptor_s=QQQ{applecamera_fidflowmodule_bufferformatdescriptor_s=IIII{applecamera_fidflowmodule_elementformat_s=Q}{applecamera_fidflowmodule_channellayout_s=Q}I}}{applecamera_fidflowmodule_bufferdescriptor_s=QQQ{applecamera_fidflowmodule_bufferformatdescriptor_s=IIII{applecamera_fidflowmodule_elementformat_s=Q}{applecamera_fidflowmodule_channellayout_s=Q}I}}{applecamera_fidflowmodule_bufferdescriptor_s=QQQ{applecamera_fidflowmodule_bufferformatdescriptor_s=IIII{applecamera_fidflowmodule_elementformat_s=Q}{applecamera_fidflowmodule_channellayout_s=Q}I}}}{applecamera_fidflowmodule_fidstate_s=BI}{applecamera_fidflowmodule_fidattentioninfo_s={applecamera_fidflowmodule_facerectf_s=ffff}{applecamera_fidflowmodule_headpose_s=fffIf}BB}})}8"
- "v320@?0{applecamera_fidflowmodule_ekfidflow_channelrunattentiondetectv2__result_s=C(?={applecamera_exclavesispshared_exclavesisperror_s=Q}{applecamera_fidflowmodule_attentiondetectresultv2_s={applecamera_exclavesispshared_exclavesispresultcommon_s=QB}{applecamera_fidflowmodule_frameinfo_s=Q{applecamera_fidflowmodule_fidframetype_s=Q}II{applecamera_fidflowmodule_bufferdescriptor_s=QQQ{applecamera_fidflowmodule_bufferformatdescriptor_s=IIII{applecamera_fidflowmodule_elementformat_s=Q}{applecamera_fidflowmodule_channellayout_s=Q}I}}{applecamera_fidflowmodule_bufferdescriptor_s=QQQ{applecamera_fidflowmodule_bufferformatdescriptor_s=IIII{applecamera_fidflowmodule_elementformat_s=Q}{applecamera_fidflowmodule_channellayout_s=Q}I}}{applecamera_fidflowmodule_bufferdescriptor_s=QQQ{applecamera_fidflowmodule_bufferformatdescriptor_s=IIII{applecamera_fidflowmodule_elementformat_s=Q}{applecamera_fidflowmodule_channellayout_s=Q}I}}}{applecamera_attentionawarenessmodule_attentioninfo2_s=BB{applecamera_attentionawarenessmodule_facerect2_s=ffff{applecamera_attentionawarenessmodule_faceconfidence_s=Q}}{applecamera_attentionawarenessmodule_faceangle2_s=fff{applecamera_attentionawarenessmodule_facedistance_s=Q}}{applecamera_attentionawarenessmodule_faceorientation2_s=Q}}II})}8"
```
