## ValidUpdater

> `/usr/libexec/ValidUpdater`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__swift5_entry`
- `__TEXT.__swift5_builtin`
- `__DATA.__objc_selrefs`

```diff

-134.61.1.0.0
-  __TEXT.__text: 0x6b5c
-  __TEXT.__auth_stubs: 0x720
+134.80.3.0.0
+  __TEXT.__text: 0xcaf8
+  __TEXT.__auth_stubs: 0xaa0
   __TEXT.__objc_stubs: 0x180
   __TEXT.__objc_methlist: 0x104
-  __TEXT.__const: 0x1d4
-  __TEXT.__swift5_typeref: 0x10f
-  __TEXT.__swift5_capture: 0x214
+  __TEXT.__const: 0x354
   __TEXT.__swift5_entry: 0x8
-  __TEXT.__objc_classname: 0x3c
-  __TEXT.__constg_swiftt: 0x74
-  __TEXT.__swift5_fieldmd: 0x2c
-  __TEXT.__objc_methtype: 0xdd
-  __TEXT.__oslogstring: 0x218
-  __TEXT.__cstring: 0x107
+  __TEXT.__objc_classname: 0x13a
+  __TEXT.__objc_methname: 0x27e
+  __TEXT.__objc_methtype: 0xfd
+  __TEXT.__constg_swiftt: 0x14c
+  __TEXT.__swift5_typeref: 0x1f5
+  __TEXT.__swift5_reflstr: 0x33
+  __TEXT.__swift5_fieldmd: 0x8c
+  __TEXT.__cstring: 0x165
+  __TEXT.__swift5_capture: 0x2fc
+  __TEXT.__oslogstring: 0x3c8
   __TEXT.__swift5_builtin: 0x14
-  __TEXT.__swift5_reflstr: 0x9
-  __TEXT.__swift5_types: 0x8
-  __TEXT.__objc_methname: 0x254
-  __TEXT.__swift_as_entry: 0x2c
-  __TEXT.__swift_as_ret: 0x20
-  __TEXT.__swift_as_cont: 0x40
-  __TEXT.__unwind_info: 0x280
-  __TEXT.__eh_frame: 0x5b8
-  __DATA_CONST.__const: 0x520
-  __DATA_CONST.__objc_classlist: 0x8
-  __DATA_CONST.__objc_protolist: 0x20
+  __TEXT.__swift5_types: 0x14
+  __TEXT.__swift_as_entry: 0x5c
+  __TEXT.__swift_as_ret: 0x4c
+  __TEXT.__swift_as_cont: 0x84
+  __TEXT.__unwind_info: 0x430
+  __TEXT.__eh_frame: 0xae8
+  __DATA_CONST.__const: 0x778
+  __DATA_CONST.__objc_classlist: 0x20
+  __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_protorefs: 0x10
-  __DATA_CONST.__auth_got: 0x398
-  __DATA_CONST.__got: 0x100
-  __DATA_CONST.__auth_ptr: 0x48
-  __DATA.__objc_const: 0x190
+  __DATA_CONST.__objc_protorefs: 0x18
+  __DATA_CONST.__auth_got: 0x558
+  __DATA_CONST.__got: 0x1a0
+  __DATA_CONST.__auth_ptr: 0xa0
+  __DATA.__objc_const: 0x3a8
   __DATA.__objc_selrefs: 0x100
-  __DATA.__data: 0x1e0
-  __DATA.__bss: 0x28
+  __DATA.__objc_data: 0x50
+  __DATA.__data: 0x480
+  __DATA.__bss: 0x60
   __DATA.__common: 0x18
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
+  - /System/Library/Frameworks/Network.framework/Versions/A/Network
   - /System/Library/PrivateFrameworks/BackgroundSystemTasks.framework/Versions/A/BackgroundSystemTasks
   - /System/Library/PrivateFrameworks/SwiftCRLite.framework/Versions/A/SwiftCRLite
   - /usr/lib/libSystem.B.dylib

   - /usr/lib/swift/libswiftIOKit.dylib
   - /usr/lib/swift/libswiftOSLog.dylib
   - /usr/lib/swift/libswiftObjectiveC.dylib
+  - /usr/lib/swift/libswiftSynchronization.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 133
-  Symbols:   166
-  CStrings:  75
+  Functions: 232
+  Symbols:   252
+  CStrings:  94
 
Symbols:
+ _$s11SwiftCRLite15ValidDaemonCoreC13daemonRunLoop17afterInitialSetupyyyYbXE_tYaFTjTu
+ _$s11SwiftCRLite15ValidDaemonCoreC3set13updateTriggeryAA0C14UpdateScheduleO4ModeO_tFTj
+ _$s11SwiftCRLite19ValidUpdateScheduleO20downloadActivityNameSSvgZ
+ _$s11SwiftCRLite19ValidUpdateScheduleO4ModeO11xpcActivityyA2EmFWC
+ _$s11SwiftCRLite19ValidUpdateScheduleO4ModeO8rawValueSSvg
+ _$s11SwiftCRLite19ValidUpdateScheduleO4ModeOMa
+ _$s11SwiftCRLite19ValidUpdateScheduleO4ModeOMn
+ _$s11SwiftCRLite19ValidUpdateScheduleO4ModeOSQAAMc
+ _$s11SwiftCRLite19ValidUpdateScheduleO4mode10isDarwinOS30backgroundSystemTasksAvailableAC4ModeOSb_SbtFZ
+ _$s11SwiftCRLite19variant_is_darwinosySbSSF
+ _$s11SwiftCRLite20ValidActivityUpdaterC03runD0AC7OutcomeOyYaFTjTu
+ _$s11SwiftCRLite20ValidActivityUpdaterC12DependenciesV25backgroundUpdatesDisabled6update5sleep14waitForNetwork16beginTransaction10retryDelay0Q8AttemptsAESbyYbc_S2bYaYbcys8DurationVYaYbKcyyYaYbcs8Sendable_XlSgSSYbcANSitcfC
+ _$s11SwiftCRLite20ValidActivityUpdaterC12DependenciesVMa
+ _$s11SwiftCRLite20ValidActivityUpdaterC12dependenciesA2C12DependenciesV_tcfC
+ _$s11SwiftCRLite20ValidActivityUpdaterC18runInitialDownloadAC7OutcomeOyYaFTjTu
+ _$s11SwiftCRLite20ValidActivityUpdaterC7OutcomeOMa
+ _$s11SwiftCRLite20ValidActivityUpdaterC7OutcomeOMn
+ _$s11SwiftCRLite20ValidActivityUpdaterCMa
+ _$s11SwiftCRLite20ValidActivityUpdaterCMn
+ _$s11SwiftCRLite25ValidMetricCloudTelemetryC8isDaemon13configurationACSb_AA0C13ConfigurationVtcfC
+ _$s11SwiftCRLite30ValidInitialNetworkWaitTimeoutSivg
+ _$s15Synchronization5MutexVMn
+ _$s7Network13NWPathMonitorC17pathUpdateHandleryAA0B0VcSgvs
+ _$s7Network13NWPathMonitorC5start5queueySo012OS_dispatch_E0C_tF
+ _$s7Network13NWPathMonitorC6cancelyyF
+ _$s7Network13NWPathMonitorCACycfc
+ _$s7Network13NWPathMonitorCMa
+ _$s7Network6NWPathV6StatusO2eeoiySbAE_AEtFZ
+ _$s7Network6NWPathV6StatusO9satisfiedyA2EmFWC
+ _$s7Network6NWPathV6StatusOMa
+ _$s7Network6NWPathV6statusAC6StatusOvg
+ _$s8Dispatch0A12TimeIntervalO7secondsyACSicACmFWC
+ _$s8Dispatch0A12TimeIntervalOMa
+ _$s8Dispatch0A3QoSV0B6SClassO7utilityyA2EmFWC
+ _$s8Dispatch0A8WorkItemC5flags5blockAcA0abC5FlagsV_yyXBtcfc
+ _$s8Dispatch0A8WorkItemC6cancelyyFTj
+ _$s8Dispatch0A8WorkItemCMa
+ _$s8Dispatch1poiyAA0A4TimeVAD_AA0aB8IntervalOtF
+ _$sSQ2eeoiySbx_xtFZTj
+ _$sSS8UTF8ViewV13_foreignCountSiyF
+ _$sSbN
+ _$sScC12continuation8functionScCyxq_GSccyxq_G_SStcfC
+ _$sScC6resume9returningyxn_tF
+ _$sScCMa
+ _$sScS10makeStream2of15bufferingPolicyScSyxG6stream_ScS12ContinuationVyx_G12continuationtxm_AG09BufferingE0Oyx__GtFZ
+ _$sScS12ContinuationV11YieldResultOMn
+ _$sScS12ContinuationV15BufferingPolicyO9unboundedyADyx__GAFmlFWC
+ _$sScS12ContinuationV15BufferingPolicyOMn
+ _$sScS12ContinuationV5yieldyAB11YieldResultOyx__GxnF
+ _$sScS12ContinuationVMn
+ _$sScS17makeAsyncIteratorScS0C0Vyx_GyF
+ _$sScS8IteratorV4next9isolationxSgScA_pSgYi_tYaF
+ _$sScS8IteratorV4next9isolationxSgScA_pSgYi_tYaFTu
+ _$sScS8IteratorVMn
+ _$sSo13os_log_type_ta0A0E4infoABvgZ
+ _$sSo17OS_dispatch_queueC8DispatchE10asyncAfter8deadline7executeyAC0D4TimeV_AC0D8WorkItemCtF
+ _$ss11_StringGutsV16_foreignCopyUTF84intoSiSgSrys5UInt8VG_tF
+ _$ss11_StringGutsVN
+ _$ss13_StringObjectV10sharedUTF8SRys5UInt8VGvg
+ _$ss15ContinuousClockV7InstantVMa
+ _$ss15ContinuousClockV7InstantVs0C8ProtocolsMc
+ _$ss15ContinuousClockVMa
+ _$ss15ContinuousClockVs0B0sMc
+ _$ss15InstantProtocolP8advanced2byx8DurationQz_tFTj
+ _$ss20__StaticArrayStorageCN
+ _$ss23_ContiguousArrayStorageCMn
+ _$ss5ClockP3now7InstantQzvgTj
+ _$ss5ClockP5sleep5until9tolerancey7InstantQz_8DurationQzSgtYaKFTj
+ _$ss5ClockP5sleep5until9tolerancey7InstantQz_8DurationQzSgtYaKFTjTu
+ _$ss5ClockPss010ContinuousA0VRszrlE10continuousADvgZ
+ _$ss5NeverOMn
+ _$ss5NeverON
+ _$ss5NeverOs5ErrorsWP
+ _$ss5UInt8VMn
+ _NSClassFromString
+ _XPC_ACTIVITY_CHECK_IN
+ __swiftImmortalRefCount
+ _malloc_size
+ _memcpy
+ _memmove
+ _swift_continuation_await
+ _swift_continuation_init
+ _swift_getSingletonMetadata
+ _swift_isUniquelyReferenced_nonNull_native
+ _swift_updateClassMetadata2
+ _xpc_activity_get_state
+ _xpc_activity_register
+ _xpc_activity_set_state
- _$s11SwiftCRLite15ValidDaemonCoreC13daemonRunLoopyyYaFTjTu
- _$s11SwiftCRLite25ValidMetricCloudTelemetryC8isDaemon13configurationACSb_AA0C13ConfigurationVtcfc
CStrings:
+ "BGSystemTaskScheduler"
+ "BackgroundSystemTasks is missing on an image that is not darwinOS; the launchd plist declares no XPC activity here, so periodic updates do not run"
+ "OS_xpc_object"
+ "XPC activity %{public}s runs"
+ "XPC activity state %{public}ld"
+ "_TtC12ValidUpdaterP33_657067D2383DD7294DEE45AC6FB0C41415ValidResumeOnce"
+ "_TtC12ValidUpdaterP33_657067D2383DD7294DEE45AC6FB0C41418ValidOSTransaction"
+ "_TtC12ValidUpdaterP33_657067D2383DD7294DEE45AC6FB0C41419ValidXPCActivityRun"
+ "activity"
+ "continuation"
+ "could not mark the XPC activity as continuing"
+ "could not mark the XPC activity done"
+ "no network after %{public}lds, trying the download anyway"
+ "periodic update trigger: %{public}s"
+ "resumed"
+ "startXPCActivityUpdates(database:daemon:)"
+ "transaction"
+ "v16@?0@\"<OS_xpc_object>\"8"
+ "waitForNetwork(timeoutSeconds:)"
```
