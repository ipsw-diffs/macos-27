## CoreBrightness

> `/System/Library/PrivateFrameworks/CoreBrightness.framework/Versions/A/CoreBrightness`

```diff

-2300.60.34.0.2
-  __TEXT.__text: 0x179320
-  __TEXT.__objc_methlist: 0xe2c8
-  __TEXT.__cstring: 0xda6a
-  __TEXT.__const: 0x13138
-  __TEXT.__gcc_except_tab: 0x219c
-  __TEXT.__oslogstring: 0x1adfd
+2300.80.9.0.0
+  __TEXT.__text: 0x17b3b4
+  __TEXT.__objc_methlist: 0xe3a8
+  __TEXT.__cstring: 0xdaba
+  __TEXT.__const: 0x13158
+  __TEXT.__gcc_except_tab: 0x21a8
+  __TEXT.__oslogstring: 0x1b1cd
   __TEXT.__dlopen_cstrs: 0x10d
   __TEXT.__swift5_typeref: 0xf36
   __TEXT.__constg_swiftt: 0xd80

   __TEXT.__swift5_proto: 0x308
   __TEXT.__swift5_types: 0x144
   __TEXT.__swift5_mpenum: 0x28
-  __TEXT.__unwind_info: 0x7c38
+  __TEXT.__unwind_info: 0x7cb0
   __TEXT.__eh_frame: 0xbd0
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x13d8
+  __DATA_CONST.__const: 0x13c8
   __DATA_CONST.__objc_classlist: 0x770
   __DATA_CONST.__objc_catlist: 0x20
   __DATA_CONST.__objc_protolist: 0x368
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x10
-  __DATA_CONST.__objc_selrefs: 0x5d40
+  __DATA_CONST.__objc_selrefs: 0x5dd0
   __DATA_CONST.__objc_protorefs: 0x138
   __DATA_CONST.__objc_superrefs: 0x610
   __DATA_CONST.__objc_arraydata: 0xf10
-  __DATA_CONST.__got: 0x7c8
-  __AUTH_CONST.__const: 0x6130
-  __AUTH_CONST.__cfstring: 0xf360
-  __AUTH_CONST.__objc_const: 0x3a398
+  __DATA_CONST.__got: 0x7d0
+  __AUTH_CONST.__const: 0x61f0
+  __AUTH_CONST.__cfstring: 0xf3a0
+  __AUTH_CONST.__objc_const: 0x3a5b8
   __AUTH_CONST.__weak_auth_got: 0x20
   __AUTH_CONST.__objc_intobj: 0xd08
   __AUTH_CONST.__objc_floatobj: 0x390

   __AUTH_CONST.__auth_got: 0x1350
   __AUTH.__objc_data: 0x2cb0
   __AUTH.__data: 0x6b0
-  __DATA.__objc_ivar: 0x1a04
+  __DATA.__objc_ivar: 0x1a48
   __DATA.__data: 0x671f8
-  __DATA.__bss: 0x6450
+  __DATA.__bss: 0x6440
   __DATA.__common: 0x10
   __DATA_DIRTY.__objc_data: 0x2198
   __DATA_DIRTY.__data: 0x510

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 8758
-  Symbols:   13553
-  CStrings:  5029
+  Functions: 8791
+  Symbols:   13622
+  CStrings:  5053
 
Symbols:
+ +[CBDisplayModuleExtGeneric newTransferQueueForDisplayId:]
+ -[CBDisplayContainerSKL handleExtGenericServiceTerminated]
+ -[CBDisplayModuleExtGeneric .cxx_construct]
+ -[CBDisplayModuleExtGeneric beginFirstReadAfter:]
+ -[CBDisplayModuleExtGeneric dropTransfers]
+ -[CBDisplayModuleExtGeneric extendReplyWait]
+ -[CBDisplayModuleExtGeneric flushPendingWrite]
+ -[CBDisplayModuleExtGeneric handleLateProbe:attempt:]
+ -[CBDisplayModuleExtGeneric handleWriteResult:level:]
+ -[CBDisplayModuleExtGeneric initWithService:andQueue:andTransferQueue:andDisplayId:]
+ -[CBDisplayModuleExtGeneric rampBrightness:]
+ -[CBDisplayModuleExtGeneric replyWait]
+ -[CBDisplayModuleExtGeneric restartFirstReadWithReason:after:]
+ -[CBDisplayModuleExtGeneric sendBrightnessUpdate]
+ -[CBDisplayModuleExtGeneric setWriteGap:]
+ -[CBDisplayModuleExtGeneric sloperRampLevelAt:]
+ -[CBDisplayModuleExtGeneric stepSloperRamp]
+ -[CBDisplayModuleExtGeneric widenWriteGapAfter:ret:]
+ -[CBIOAVServiceLookup handleServiceTerminated]
+ -[CBIOAVServiceLookup initWithVendorId:productId:serialNumber:displayId:queue:]
+ -[CBIOAVServiceLookup registerTerminationBlock:]
+ GCC_except_table71
+ GCC_except_table81
+ _OBJC_IVAR_$_CBDisplayContainerSKL._extGenericTransferQueue
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._brightnessSetByUser
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._busyPauseUsed
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._generation
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._linkWaitStart
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._pendingLevel
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._refusedAttempts
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._relayReplyWait
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._reprobing
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._sloperRamp
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._sloperRampCount
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._transferQueue
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._writeFailures
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._writeGap
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._writeInFlight
+ _OBJC_IVAR_$_CBDisplayModuleExtGeneric._writesPaused
+ _OBJC_IVAR_$_CBIOAVServiceLookup._terminationBlock
+ _OBJC_IVAR_$_CBIOAVServiceLookup._terminationNotification
+ __OBJC_$_CLASS_METHODS_CBDisplayModuleExtGeneric
+ __ZL11kCommandGap
+ __ZL11readControlP13__IOAVServicehNSt3__16chrono8durationIdNS1_5ratioILl1ELl1000EEEEEPU19objcproto9OS_os_log8NSObject
+ __ZL15kRefusedBackoff
+ __ZL16failureForReturni
+ __ZL18readResultToString10ReadResult
+ ___43-[CBDisplayModuleExtGeneric stepSloperRamp]_block_invoke
+ ___46-[CBDisplayModuleExtGeneric flushPendingWrite]_block_invoke
+ ___46-[CBDisplayModuleExtGeneric flushPendingWrite]_block_invoke_2
+ ___52-[CBDisplayModuleExtGeneric probeBrightnessAttempt:]_block_invoke_2
+ ___52-[CBDisplayModuleExtGeneric probeBrightnessAttempt:]_block_invoke_3
+ ___53-[CBDisplayModuleExtGeneric handleWriteResult:level:]_block_invoke
+ ___block_descriptor_52_e8_32o_e5_v8?0l
+ ___block_descriptor_54_e8_32o_e5_v8?0l
+ ___block_descriptor_64_e8_32o_e5_v8?0l
+ ___block_descriptor_74_e8_32o40o_e5_v8?0l
+ ___block_descriptor_76_e8_32o40o_e5_v8?0l
+ _objc_msgSend$beginFirstReadAfter:
+ _objc_msgSend$dropTransfers
+ _objc_msgSend$extendReplyWait
+ _objc_msgSend$flushPendingWrite
+ _objc_msgSend$handleExtGenericServiceTerminated
+ _objc_msgSend$handleLateProbe:attempt:
+ _objc_msgSend$handleServiceTerminated
+ _objc_msgSend$handleWriteResult:level:
+ _objc_msgSend$initWithService:andQueue:andTransferQueue:andDisplayId:
+ _objc_msgSend$initWithVendorId:productId:serialNumber:displayId:queue:
+ _objc_msgSend$newTransferQueueForDisplayId:
+ _objc_msgSend$numberWithLong:
+ _objc_msgSend$rampBrightness:
+ _objc_msgSend$registerTerminationBlock:
+ _objc_msgSend$replyWait
+ _objc_msgSend$restartFirstReadWithReason:after:
+ _objc_msgSend$sendBrightnessUpdate
+ _objc_msgSend$setWriteGap:
+ _objc_msgSend$sloperRampLevelAt:
+ _objc_msgSend$stepSloperRamp
+ _objc_msgSend$widenWriteGapAfter:ret:
- -[CBDisplayModuleExtGeneric initWithService:andQueue:andDisplayId:]
- -[CBDisplayModuleExtGeneric writeControl:value:]
- -[CBIOAVServiceLookup initWithVendorId:productId:serialNumber:queue:]
- GCC_except_table70
- _OBJC_IVAR_$_CBDisplayModuleExtGeneric._firstReadGeneration
- __ZL11readControlP13__IOAVServicehPU19objcproto9OS_os_log8NSObject
- ___block_descriptor_65_e8_32o40o_e5_v8?0l
- _objc_msgSend$initWithService:andQueue:andDisplayId:
- _objc_msgSend$initWithVendorId:productId:serialNumber:queue:
- _objc_msgSend$writeControl:value:
CStrings:
+ "AUX NACK"
+ "AUX defer"
+ "CBDisplayModuleExtGeneric"
+ "CBIOAVServiceLookup"
+ "ExtGeneric service terminated (module active %d)"
+ "ExtGenericWriteGap"
+ "I2C NACK"
+ "I2C defer"
+ "WriteGapMs"
+ "already tracking a matched IOAVService, skipping"
+ "bad checksum"
+ "content protection"
+ "display %u: %.0f ms since the first read, reading without checking %{public}s"
+ "display %u: %{public}s capped at %.0f ms"
+ "display %u: %{public}s must be a number of ms >= 0"
+ "display %u: %{public}s, probing brightness control again in %.0f ms"
+ "display %u: null message, reads now wait %.0f ms for the reply"
+ "display %u: read control attempt %u: %{public}s (%{public}s 0x%08x), display busy, retrying in %.0f ms"
+ "display %u: write control 0x%02x failed: %{public}s 0x%08x, level %u, brightness control off until reconnect"
+ "display %u: write control 0x%02x failed: %{public}s 0x%08x, level %u, failure %u/%u"
+ "display %u: write failed (%{public}s), writes now %.0f ms apart, were %.0f ms"
+ "display %u: writes %.0f ms apart, were %.0f ms"
+ "display busy"
+ "failed to watch the matched IOAVService for termination (0x%x), skipping"
+ "late probe gave up after %u attempts: %{public}s (%{public}s 0x%08x)"
+ "late probe: attempt %u cur=%u -> %.3f"
+ "matched IOAVService terminated for display ven=0x%04llx prod=0x%04llx"
+ "null message"
+ "rampBrightness: rejecting non-finite value"
+ "rampBrightness: slider=%.3f -> %.3f, level %.1f -> %.1f over %.0f ms"
+ "read control 0x%02x: bad checksum %{public}.*P"
+ "restarted"
+ "the link"
+ "write failures"
- "NACK"
- "com.apple.CoreBrightness.CBDisplayModuleExtGeneric"
- "com.apple.CoreBrightness.CBIOAVServiceLookup"
- "com.apple.CoreBrightness.ExtGeneric"
- "defer"
- "display %u: %.0f ms since start, reading without checking the link"
- "display %u: write control 0x%02x failed: %{public}s 0x%08x, level %u"
- "late probe gave up after %d attempts"
- "late probe: attempt %d cur=%u -> %.3f"
- "writeControl: opcode=0x%02x value=%u (avService=%p)"
```
