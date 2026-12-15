## exclave_sharedcache

> `Firmware/image4/exclavecore_bundle.t8152.RELEASE.restore.im4p/exclave_sharedcache`

### Sections with Same Size but Changed Content

- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_types2`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_capture`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_entry`
- `__TEXT.__chain_fixups`
- `__DATA.__mod_init_func`
- `__DATA.__auth_ptr`
- `__DATA.__shared_cache`
- `__DATA.__got`
- `__PDATA.__auth_ptr`
- `__PDATA.__const`
- `__PDATA.__mod_init_func`
- `__PDATA.__data`
- `__PDATA.__shared_cache`

```diff

-1777.60.18.0.1
-  __TEXT.__text: 0x5e3724
+1777.80.5.0.0
+  __TEXT.__text: 0x5e8564
   __TEXT.__lcxx_override: 0xd0
-  __TEXT.__cstring: 0x50811
-  __TEXT.__const: 0x121c24
-  __TEXT.__swift5_typeref: 0x1354c
-  __TEXT.__swift5_reflstr: 0x125f8
+  __TEXT.__cstring: 0x50961
+  __TEXT.__const: 0x121c54
+  __TEXT.__swift5_typeref: 0x1355a
+  __TEXT.__swift5_reflstr: 0x133f8
   __TEXT.__swift5_assocty: 0x7fb0
-  __TEXT.__swift5_fieldmd: 0x1b68c
-  __TEXT.__constg_swiftt: 0x267e8
+  __TEXT.__swift5_fieldmd: 0x1ba38
+  __TEXT.__constg_swiftt: 0x268a4
   __TEXT.__swift5_protos: 0x8c8
   __TEXT.__swift5_proto: 0x3c10
-  __TEXT.__swift5_types: 0x22e8
+  __TEXT.__swift5_types: 0x22ec
   __TEXT.__swift5_types2: 0x78
   __TEXT.__swift5_builtin: 0x15f4
   __TEXT.__swift5_capture: 0xfec

   __TEXT.__term_offsets: 0x0
   __TEXT.__thread_starts: 0x0
   __TEXT.__chain_fixups: 0xb0
-  __TEXT.__eh_frame: 0x33df4
-  __DATA.__TIGHTBEAM_VT: 0x720
-  __DATA.__TIGHTBEAM: 0x1d8
-  __DATA.__const: 0x3c988
-  __DATA.__data: 0x16f90
+  __TEXT.__eh_frame: 0x33cbc
+  __DATA.__TIGHTBEAM_VT: 0x750
+  __DATA.__TIGHTBEAM: 0x1e0
+  __DATA.__const: 0x3cb20
+  __DATA.__data: 0x17050
   __DATA.__mod_init_func: 0x40
   __DATA.__ENDPOINTS: 0x1aa59
   __DATA.__auth_ptr: 0x2150

   __DATA_CONST.__mod_term_func: 0x0
   Functions: 653
   Symbols:   1
-  CStrings:  7329
+  CStrings:  7338
 
Functions:
~ sub_8020c20 : 14632 -> 14636
~ sub_8024548 -> sub_802454c : 432788 -> 433024
~ sub_808dfdc -> sub_808e0cc : 173372 -> 173700
~ sub_80b8690 -> sub_80b88c8 : 240 -> 184
~ sub_812f4cc -> sub_812f6cc : 309488 -> 309740
~ sub_8283b90 -> sub_8283e8c : 602472 -> 618464
~ sub_8581888 -> sub_85859fc : 386232 -> 389508
CStrings:
+ " denial notification: "
+ "$JgExclaveIndicatorControllerComponent.ExclaveIndicatorController.init(allowInternalEICSecurityPolicies:isRestore:exAudioArbiter:osLog:exHealthCheck:scAOP:buttonDetection:crashDetection:sepVariables:voiceTriggerEvent:prox:exBrightPIL:bufferArbiter:accessoryIndicatorTimestampGetter:ttrDaemonNotification:requestForwarding:medinaState:cameraControl:altDaemonNotification:exHealthCheckB:altDaemonNotificationB:micViolationNotification:camViolationNotification:)"
+ "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/ExclaveCore.MacOSX.platform/Developer/SDKs/ExclaveCore.MacOSX27.4.Internal.sdk/System/ExclaveCore/System/Library/Frameworks/xrt.framework/Headers/thread.h"
+ "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/ExclavePlatform_exclavecore/xrt/xrt/include/thread.h"
+ "/^sdk/System/ExclaveCore/System/Library/Frameworks/xrt.framework/Headers/thread.h"
+ "/^sdk/System/ExclaveCore/usr/local/standalone/RTKit/usr/include/protocols/mbi_tightbeam_protocol.h"
+ "Failed to notify corerepaird of strobe start for display "
+ "Force Alt Indicator = "
+ "Force Alt Indicator B = "
+ "Force TCON Threshold Exceeded B = "
+ "Notified corerepaird of strobe start for display "
+ "VIOLATION: Denying sensor access until reboot due to MOT violation"
+ "]\n  siriActivatedMic: lookback="
+ "__span_destroy"
+ "ms latencyBuckets=["
+ "ms usedBuckets=["
+ "octopus_force_alt_indicator_b"
+ "octopus_force_tcon_threshold_exceeded_b"
+ "xrt__thread_assign_ecid"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/ExclaveCore.MacOSX.platform/Developer/SDKs/ExclaveCore.MacOSX27.3.Internal.sdk/System/ExclaveCore/System/Library/Frameworks/xrt.framework/Headers/thread.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/ExclaveCore.MacOSX.platform/Developer/SDKs/ExclaveCore.MacOSX27.3.Internal.sdk/System/ExclaveCore/usr/local/standalone/RTKit/usr/include/protocols/mbi_tightbeam_protocol.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/ExclaveStackshot_exclavecore/StackshotDelegateComponent/stackshot_delegate.c"
- "Failed to notify corerepaird of strobe start"
- "Notified corerepaird of strobe start"
- "Unexpected L4_Error: %s(%zu) err='L4_Ec_SetId(new_thread->ec, new_thread->thread_info.ecid)'"
- "_span_destroy"
- "_thread_configure"
- "get_thread_info"
- "xrt__thread_context_create"
```
