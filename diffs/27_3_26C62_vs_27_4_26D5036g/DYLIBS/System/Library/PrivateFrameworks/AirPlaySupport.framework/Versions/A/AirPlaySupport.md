## AirPlaySupport

> `/System/Library/PrivateFrameworks/AirPlaySupport.framework/Versions/A/AirPlaySupport`

```diff

-1015.8.1.5.3
-  __TEXT.__text: 0xc3cf0
+1025.2.1.0.0
+  __TEXT.__text: 0xc4178
   __TEXT.__objc_methlist: 0x374
   __TEXT.__const: 0x1cf0
   __TEXT.__dlopen_cstrs: 0x158
   __TEXT.__gcc_except_tab: 0x368
-  __TEXT.__cstring: 0x324cc
+  __TEXT.__cstring: 0x326f1
   __TEXT.__oslogstring: 0x1cc
   __TEXT.__unwind_info: 0x29b8
   __TEXT.__objc_stubs: 0x0

   - /usr/lib/libobjc.A.dylib
   Functions: 2631
   Symbols:   5057
-  CStrings:  4318
+  CStrings:  4340
 
Symbols:
+ _FigSignalErrorAt3
- _FigSignalErrorAtGM
Functions:
~ _APSSharedRingBuffer_CreateWithBufferAndState : 652 -> 820
~ _APSSharedRingBuffer_Create : 980 -> 1032
~ _hoseControllerTCP_NotifyFlushCompleteForHose : 296 -> 464
~ _hoseControllerMulticastAPAT_Flush : 412 -> 464
~ _hoseControllerMulticastAPAT_NotifyFlushCompleteForHose : 236 -> 460
~ _APSDataPacerBitRateReset : 240 -> 320
~ _APSAPAPExtensionConvertLoudnessInfoDictLoudnessParametersToBBuf : 536 -> 692
~ _hoseControllerAPAT_NotifyFlushCompleteForHose : 196 -> 380
~ _APSAudioFormatDescriptionCreateWithAudioFormatIndex : 776 -> 816
~ _APSAudioFormatDescriptionListCreate : 420 -> 456
CStrings:
+ "%s%s%s signalled err=%d (%s) (%s) at %s:%d"
+ "-108"
+ "-6705"
+ "-877"
+ "-878"
+ "-879"
+ "-880"
+ "APSAPAPExtensionLoudnessInfoUtils.c"
+ "APSAudioFormatDescription.c"
+ "APSAudioFormatDescriptionList.c"
+ "APSSharedRingBuffer.c"
+ "Could not allocate APSAudioFormatDescription"
+ "Could not allocate APSAudioFormatDescriptionList"
+ "Failed to create bufferMemObject"
+ "Failed to create stateMemObject"
+ "bufferMemory region maps to NULL"
+ "bufferMemorySize is zero"
+ "kCMBaseObjectError_AllocationFailed"
+ "loudness key missing"
+ "sample peak key missing"
+ "stateMemObject maps to NULL"
+ "stateMemoryLength < sizeof(RingState)"
+ "true peak key missing"
- "%s signalled err=%d at <>:%d"
```
